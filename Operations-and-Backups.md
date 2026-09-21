# Operations and backups

The database, evidence files, and original source logs together form the collection. Replacing a binary is not permission to rebuild, purge, or overwrite that collection.

## Know the actual deployment

```bash
shardlure version
sudo systemctl cat shardlure-live.service cowrie.service
sudo systemctl show shardlure-live.service cowrie.service \
  -p User -p Group -p MainPID -p ActiveState -p NRestarts
sudo ss -ltnp
df -h /var/lib/shardlure
```

Typical locations are listed below. Custom installs may differ; use the configuration and unit definitions as evidence.

| Item | Typical location |
| --- | --- |
| Application executable | `/usr/local/bin/shardlure` |
| Configuration | `/var/lib/shardlure/shardlure.yaml` |
| Database | `/var/lib/shardlure/shardlure.db` |
| Captured evidence | `/var/lib/shardlure/evidence/` |
| Cowrie checkout | `/var/lib/shardlure/cowrie/` |
| Cowrie JSON/text logs | `cowrie/var/log/cowrie/` under the data directory |
| Cowrie downloads and TTY originals | `cowrie/var/lib/cowrie/downloads/` and `cowrie/var/lib/cowrie/tty/` |

Fresh installers can run ShardLure as a dedicated service account, while older deployments may still run it as root. Preserve the actual user/group and permissions during a scoped upgrade; do not make evidence world-readable to resolve a permission problem.

## Take a consistent database backup

SQLite's backup facility creates a consistent snapshot while respecting database locking. Do not copy only the main `.db` file from a live WAL-mode database or delete its `-wal`/`-shm` files to “unlock” it.

This example requires the `sqlite3` command and the default database path. It creates a new, protected destination:

```bash
SHARDLURE_BACKUP_DIR="/var/lib/shardlure/backups/$(date -u +%Y%m%dT%H%M%SZ)"
sudo test ! -e "$SHARDLURE_BACKUP_DIR" && \
  sudo install -d -m 0700 "$SHARDLURE_BACKUP_DIR" && \
  sudo sqlite3 -readonly /var/lib/shardlure/shardlure.db \
    ".backup '$SHARDLURE_BACKUP_DIR/shardlure.db'" && \
  sudo chmod 0600 "$SHARDLURE_BACKUP_DIR/shardlure.db" && \
  sudo sqlite3 -readonly "$SHARDLURE_BACKUP_DIR/shardlure.db" 'PRAGMA quick_check;'
```

Expect `ok`. On any error, stop and investigate rather than treating the backup as verified.

Also save the executable, configuration, environment files, systemd units/drop-ins, and customized Cowrie files. Back up evidence and original logs/downloads/TTY files separately. A database snapshot alone cannot restore missing payload bytes.

For a mutually consistent database-and-files recovery point, coordinate filesystem snapshots or quiesce relevant writers. Cowrie can keep logging while ShardLure is stopped, but an archive of changing logs is not an atomic point-in-time snapshot. Stopping Cowrie interrupts sessions: plan that explicitly. Protect archives as sensitive and potentially malicious content.

## Data-preserving upgrade checklist

1. Record the old version/commit, service configuration, disk space, row counts, latest event, and evidence inventory. Inventory customized Cowrie changes as its owning user.
2. Make and verify the backup set. Keep it outside any temporary directory scheduled for cleanup.
3. Check retention **before restarting**. Live mode runs maintenance immediately, so old events/files can disappear even when the schema migration is correct.
4. Rehearse the new binary's migration on a disposable database copy, using a separate data directory. Disable capture and external providers; never point a rehearsal at live evidence paths.
5. Verify architecture and checksums. Stop the live application, take a final consistent snapshot if needed, and replace the executable atomically while retaining the previous one.
6. Apply only reviewed, compatible Cowrie patches. Preserve unrelated local changes and back up targets first. Restart Cowrie only if a loaded-code change requires it.
7. Start ShardLure and wait for an actual HTTP response, not just `systemctl is-active`.
8. Verify database integrity, preserved baseline records, evidence checksums, saved settings and submission ledgers, advancing ingestion, bounded API behavior, and service restart counts.
9. Remove only explicitly identified obsolete backups after the checks pass. Keep at least one verified rollback set.

Use [Development and contributing](Development-and-Contributing) for build/test commands. Transfer Go/Python sources through the project's tar-over-SSH workflow, not direct `scp`.

## Retention is an explicit deletion policy

The default is 90 days. The live daemon runs retention once at startup and every 24 hours thereafter. The sweep can remove expired telemetry, cache rows, artifact records, unreferenced evidence files, and aged Cowrie source captures. Submission ledgers are retained independently.

If preserving every current record during a maintenance window is required, use a deliberate configuration with `retention_days: 0` before launching that process. Record how and when the normal policy will be restored. Removing a temporary systemd override or reloading systemd does **not** change configuration already loaded by a running Go process; a later restart can reactivate the saved retention policy.

Do not leave retention disabled indefinitely without disk monitoring and an agreed preservation policy.

## Rollback without losing new telemetry

An executable rollback and a database restore are different actions. Check schema compatibility before using an older executable. Do not restore a pre-upgrade database over a running service or discard post-snapshot records.

Before any data restore, stop affected writers, preserve a new consistent copy of the current state, account for records collected since the backup, and retain source logs/evidence needed for recovery. Do not use `ingest --replace` as a shortcut.

## Old-backup cleanup

Inventory exact paths, sizes, timestamps, and types. Confirm none is the active executable/database, current config, MMDB, evidence, source logs, or administrative SSH rollback material. Verify the new rollback first. Delete only those confirmed backup paths, and record what was removed. Deletion of old snapshots is permanent unless another copy exists.

Sources: [SQLite backup documentation](https://www.sqlite.org/backup.html), [retention implementation](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/store/sqlite.go), [source-file retention](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/capture/runner.go), [live lifecycle](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/cmd/shardlure/main.go).
