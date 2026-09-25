# Operations and backups

The collection is the database, the evidence store and Cowrie's own logs, downloads and TTY files. Replacing the binary never requires rebuilding, purging or overwriting any of them.

## Know the deployment

```bash
shardlure version
sudo systemctl cat shardlure-live.service cowrie.service
sudo systemctl show shardlure-live.service cowrie.service -p User -p ActiveState -p NRestarts
sudo ss -ltnp
df -h /var/lib/shardlure
```

Typical installer layout:

| Item | Location |
| --- | --- |
| Binary | `/usr/local/bin/shardlure` |
| Config | `/var/lib/shardlure/shardlure.yaml` (`root:shardlure 0640`) |
| Database | `/var/lib/shardlure/shardlure.db` (owned by `shardlure`, `0600`) |
| Evidence | `/var/lib/shardlure/evidence/` |
| Cowrie | `/var/lib/shardlure/cowrie/` (logs in `var/log/cowrie/`, downloads and TTY in `var/lib/cowrie/`) |

On hosts installed by v2.8.0, `shardlure-live` runs as `shardlure` and Cowrie runs as `cowrie`. Hosts upgraded from v2.7.x keep running the service as root. Run maintenance CLI commands as the account that owns the database; any other account, root included, is refused with `database ownership mismatch`. The examples below detect it:

```bash
SVC=$(systemctl show -p User --value shardlure-live); SVC=${SVC:-root}
```

The data directory must be on ext4, XFS, Btrfs, tmpfs or overlayfs. On other filesystems, capture, backups and readiness report an unsupported-filesystem error.

## Backups

Use `shardlure backup`. It takes a consistent snapshot while collection keeps running, and it never migrates the live database.

```bash
# One-time: a destination the service account owns, under root-owned parents.
sudo install -d -o "$SVC" -g "$SVC" -m 0700 /var/backups/shardlure

sudo -u "$SVC" shardlure -config /var/lib/shardlure/shardlure.yaml \
  backup create --output /var/backups/shardlure/$(date -u +%Y%m%dT%H%M%SZ)
sudo -u "$SVC" shardlure backup verify --input /var/backups/shardlure/<bundle>
```

**What a bundle holds:**

- A SQLite snapshot taken through the online backup API (safe on a live WAL database).
- The config exactly as it was parsed.
- Referenced evidence files, and Cowrie logs, downloads and TTY files.
- A `manifest.json` with every file's SHA-256 and size.
- Any files you add with `--include-file`.

Bundles contain attacker passwords, payloads and possibly API keys. Treat them like the database.

**Guarantees:**

- Directories are `0700` and files `0600`.
- The manifest is format v1, capped at 64 MiB and 1,000,000 entries.
- Every operation has a 30-minute default timeout (`--timeout`).
- A bundle is staged under an `.incomplete` name and published only after every write and `fsync` succeeds. On failure, the command prints where the incomplete material was kept and doesn't report success.
- No backup command ever deletes old bundles, evidence or incomplete output.

**The destination is refused unless:**

- it does not exist yet;
- its parent is owned by the running account and not group- or world-writable, or is a root- or self-owned sticky directory;
- **every ancestor** is owned by root or by the running account, and none is group- or world-writable without the sticky bit;
- it is outside the evidence directory, the Cowrie downloads and TTY directories, and the Cowrie log directory;
- it is on a supported filesystem with room for the database, its WAL and 16 MiB.

Example: an output under `/srv` fails if `/srv` is owned by another non-root user such as `ubuntu`. A root-owned mount point (a bind mount, for instance) with a service-owned `0700` subdirectory works. These refusals surface as `backup: filesystem or database operation failed`.

## Restore

```bash
# The restored directory must end up owned by the service account, so restore
# as that account into a parent it owns.
sudo install -d -o "$SVC" -g "$SVC" -m 0700 /var/lib/shardlure-restore
sudo -u "$SVC" shardlure backup restore --input <bundle> --to /var/lib/shardlure-restore/data --dry-run
sudo -u "$SVC" shardlure backup restore --input <bundle> --to /var/lib/shardlure-restore/data
```

- The `--to` directory must not exist. Restore never overwrites.
- It re-checks every hash and remaps evidence paths into the new directory.
- It resets Cowrie file cursors, so a later replay deduplicates instead of duplicating history.
- It writes `shardlure.recovery.yaml` (the original config with paths rebased, `capture.enabled: false`, `quarantine_fetch: false` and `retention_days: 0`) and `recovery-report.json` (table counts and every transformation).
- Settings, annotations and submission ledgers in the database are kept unchanged.
- **Nothing is activated.** Review the report, point a service or a `web` process at the recovery config, then re-enable capture and retention yourself.

Rolling back an upgrade means restoring the pre-upgrade bundle into a new directory and pointing the old binary at it. The schema migrates on first start, so don't run an older binary against an upgraded database. See [Upgrading](Upgrading).

## Health and metrics

| Endpoint | Meaning |
| --- | --- |
| `/healthz` | `200` while the process is up, including during startup (the `reason` field shows the phase); `503` once it is draining for shutdown |
| `/readyz` | `200 {"status":"ok","reason":"ready"}` once startup is finished, samples are fresh and storage has room. Otherwise `503` with a reason: `starting`, `draining`, `sample_unavailable`, `database_unavailable`, `data_unavailable`, `evidence_unavailable`, `low_space`, `worker_unavailable` or `worker_stalled`. |
| `/metrics` | Prometheus text: worker state, queue depths, checkpoints, disk space and outbound counts, with fixed label sets |

- **Access** follows the `/debug/*` rule. With `SHARDLURE_DASH_TOKEN` set, send the token in a header (`?token=` is refused). Without a token, only **loopback** peers are answered.
- **Token-less proxies are refused.** A trusted reverse proxy gets `403` without a token.
- **Sampling.** Health is sampled every 5 s (1 s budget). Readiness fails if the newest sample is older than 15 s. Expensive gauges refresh once a minute.
- **Disk threshold.** `observability.min_free_bytes` (default 256 MiB) sets the free-space floor. `0` disables this check.

For a Tailscale-only bind, check readiness from the host with a loopback source address:

```bash
curl -s http://127.0.0.1:8080/readyz                                   # loopback bind
curl -s --interface 127.0.0.1 http://<tailscale-ip>:8080/readyz        # tailscale bind
curl -s -H "Authorization: Bearer $TOKEN" http://<addr>:8080/metrics   # with a token
```

## Startup on large databases

- The listener binds first. Then `live` seeds 30 days of journal history, backfills rotated Cowrie logs and runs one capture pass.
- Until that finishes, app pages and APIs answer `503` (`Retry-After: 1`) and `/readyz` reports `starting`. This takes about a minute on a 1.75M-event database.
- After an upgrade, legacy timestamps and ledger keys are converted in the background in bounded batches while collection continues.
- The first dashboard load after a restart is slow on very large databases. This is a known limitation, and later loads are served from cache.
- `systemctl is-active` is not proof of health. Wait for `/readyz` to return `200`.

## Retention

`retention_days` (default 90) controls deletion. `0` disables it.

- `live` purges **at startup** (right after the initial seed) and then every 24 h. `web` never purges. A restart with a shorter retention deletes data right away.
- Events are deleted in 5000-row chunks, each in its own transaction, so ingest isn't stalled.
- Expired enrichment and payload-intel cache rows, artifacts, TTY records and aged Cowrie source files are removed as well.
- Evidence files are deleted only inside the configured evidence directory (`capture.evidence_dir`, default `data_dir/evidence`). A path stored in the database never authorizes a delete outside it. On an unsupported filesystem, retention stops at the first file it cannot delete safely.
- **Orphan actors** are then removed: actors with no surviving events. Three conditions must all hold: `last_seen` older than the cutoff, no events left, and no operator campaign or note. Annotated actors are kept.
- Submission ledgers (MalwareBazaar, URLhaus, ThreatFox, AbuseIPDB) are dedup records and are never purged.
- A purge refuses to run if it finds an event with an unparseable timestamp. Nothing is deleted in that case.

To preserve everything during a maintenance window, set `retention_days: 0` **before** starting the process. A running process keeps the value it loaded. Restoring the normal value later deletes whatever aged out in the meantime.

## Upgrades

See [Upgrading](Upgrading) for the binary-only upgrade: checksum, backup with the new binary, swap, restart, verify. Installers refuse existing installs by design.

Never `scp` Go or Python sources to a host: the transfer can corrupt them into UTF-16/NUL bytes. Use `make deploy`, which uses tar over SSH (see [Development and contributing](Development-and-Contributing)).
