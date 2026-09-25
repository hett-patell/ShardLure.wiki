# Troubleshooting

Start by looking. Don't delete the database, reset ingest cursors, clear submission ledgers, run `ingest --replace` or re-run an installer just to make an error go away.

## First checks

```bash
shardlure version
sudo systemctl status shardlure-live cowrie --no-pager
sudo systemctl show shardlure-live -p User -p MainPID -p NRestarts
sudo systemctl cat shardlure-live
sudo journalctl -u shardlure-live -n 100 --no-pager
sudo ss -ltnp
df -h /var/lib/shardlure
curl -s http://127.0.0.1:8080/readyz      # loopback only without a token
```

Unit files and logs can contain secrets. Redact them before sharing.

## Dashboard answers `503` / `/readyz` says `starting`

The listener binds first, then `live` seeds 30 days of journal history and runs a first Cowrie and capture pass. Until that finishes, pages and APIs return `503 application is not ready` and `/readyz` returns `{"status":"unavailable","reason":"starting"}`. This takes about a minute on a 1.75M-event database. Follow progress with `journalctl -u shardlure-live -f`.

Other `/readyz` reasons point at the cause:

- `low_space`: free space is below `observability.min_free_bytes`.
- `database_unavailable`, `data_unavailable` or `evidence_unavailable`: storage or permission problem.
- `worker_stalled` or `worker_unavailable`: a background worker stopped reporting.
- `sample_unavailable`: no fresh health sample.

**The first dashboard load after a restart is slow** on very large databases, even once ready. This is a known limitation. Later loads are cached.

## Dashboard unreachable

- With `--tailscale`, the server listens only on the `tailscale0` IPv4 address, so `curl localhost:8080` fails even when it is healthy. For readiness, use `curl --interface 127.0.0.1 http://<tailscale-ip>:8080/readyz`.
- `--tailscale` fails at startup if `tailscale0` has no address. It never falls back to a public bind.
- `/healthz`, `/readyz` and `/metrics` answer only loopback peers when no token is set. From another host they return `403`, which does not mean the service is down.

## `refusing to start: dashboard would bind a PUBLIC address` / `WILDCARD address`

Without `SHARDLURE_DASH_TOKEN`, a public IP, `0.0.0.0`, `::` or a bare `:8080` is refused. `live` with no address defaults to `:<dashboard.port>`, which is a wildcard. Bind `127.0.0.1:8080`, a private or Tailscale address, use `--tailscale`, or set a token in a drop-in (`sudo systemctl edit shardlure-live`). Don't weaken the guard.

## `unsafe database path` or `database ownership mismatch`

v2.8.0 checks the database before opening it:

- `database ownership mismatch: run as the owning service account`: the database file (or its `-wal`/`-shm`) is owned by a different account than the one running the command. Often this is `sudo shardlure ...` run as root against a database owned by `shardlure`. Use `sudo -u shardlure shardlure -config ... <command>`. Hosts upgraded from v2.7.x run the service as root, so use plain `sudo` there; `systemctl show -p User --value shardlure-live` tells you which (empty means root).
- `unsafe database path: use a private directory owned by the service account`: one of these:
  - the database's directory isn't owned by the running account, or is group- or world-writable;
  - an ancestor directory is owned by another non-root account, or is writable by others without the sticky bit;
  - the database file is group- or world-writable, a symlink, or hard-linked.
- `database filesystem access could not be verified`: a path component could not be inspected.

Installer-built hosts already comply. For a hand-built layout, fix ownership and mode, then restart:

```bash
sudo chown shardlure: /var/lib/shardlure/shardlure.db*
sudo chmod 0600 /var/lib/shardlure/shardlure.db
sudo chmod go-w /var/lib/shardlure        # e.g. 0755 or 0710
sudo systemctl restart shardlure-live
```

## Unsupported filesystem

`safefile: unsupported platform or filesystem` (or readiness, capture or backup failures on a fresh host) means the data directory is on something other than ext4, XFS, Btrfs, tmpfs or overlayfs. ZFS, F2FS, NFS and FUSE are all refused, and retention stops at the first evidence file it cannot delete safely. Move the data directory to a supported volume.

## Installer refuses to run

The installers never overwrite a host they didn't create or files you have changed:

| Message | Meaning and fix |
| --- | --- |
| `stop services and back up data before installer maintenance` | `shardlure-live` or `cowrie` is running. Stop them deliberately, or upgrade by replacing the binary. |
| `unrecognized installed resources; use binary-only upgrade or explicit ownership review` | A unit or binary exists that no v2.8.0 installer recorded, which covers any install from before v2.8.0. Follow [Upgrading](Upgrading). |
| `managed resource was replaced or customized; preserving it` | A unit or binary the installer wrote was edited by hand. Move local changes into a drop-in (`systemctl edit`) and restore the original, or upgrade the binary only. |
| `legacy nonempty data lacks installation provenance` | The data directory has content but no installer record. Don't reinstall over it. Use the binary upgrade. |

## CLI shows zero data while the dashboard has history

The CLI is using a different config or data directory:

- A missing `-config` file silently falls back to defaults (`~/.local/share/shardlure`), so check the path.
- The invoking user's own `~/.local/share/shardlure/shardlure.yaml` wins over the system config.

```bash
sudo -u shardlure test -r /var/lib/shardlure/shardlure.yaml && echo readable
sudo -u shardlure shardlure -config /var/lib/shardlure/shardlure.yaml status
```

## Backup errors

| Error | Check |
| --- | --- |
| `backup: invalid or missing configuration` | The config path exists and parses. `-config` goes before `backup`. |
| `backup: filesystem or database operation failed` | Did the output already exist? Is an ancestor owned by another non-root user (e.g. `/srv` owned by `ubuntu`) or writable by others? Is the output inside evidence or Cowrie directories? Is the filesystem unsupported? |
| `backup: incomplete operation` | Did the restore `--to` directory already exist? Any retained staging path is printed. |
| `backup: insufficient free space` | Free space on the destination volume. |
| `... database ownership mismatch` | Run as the database owner (`sudo -u shardlure`). |

See [Operations and backups](Operations-and-Backups#backups) for the destination rules.

## `some submissions failed — see server logs` (URLhaus / ThreatFox)

This is a batch summary. Check each of these in turn:

1. **Key.** The shared abuse.ch key must be effective for the running process: Settings (MalwareBazaar) overrides `SHARDLURE_BAZAAR_KEY`, which overrides YAML. A rejected key shows as `abuse.ch rejected the Auth-Key`.
2. **Method.** Submit endpoints are POST-only. An address-bar GET gets `405`.
3. **Eligibility.** The URL needs a successful quarantine fetch inside the active window (default 3 days). The Blue Team panel shows each candidate's vetting reason.
4. **Dedup.** Already-submitted items are skipped. Don't delete ledger rows to force a resubmit.
5. **Upstream.** Look at the journal around the attempt for auth rejections, non-2xx responses, timeouts or partial failures.

```bash
sudo -u shardlure shardlure -config /var/lib/shardlure/shardlure.yaml share urlhaus --dry-run
sudo -u shardlure shardlure -config /var/lib/shardlure/shardlure.yaml share urlhaus --status
sudo journalctl -u shardlure-live --since '10 minutes ago' --no-pager
```

## Captures missing or stuck

- Check `capture.enabled`, `capture.quarantine_fetch`, the configured paths, free space and `/metrics` queue depths.
- The service account needs read access to Cowrie's logs, downloads and TTY files, and write access to its own evidence directory.
- File-capture jobs and URL retries use leases and bounded attempts. Don't clear leases by hand or mark failed rows as fetched.
- Never use `chmod 777`.

## Geography sparse or absent

- Check the `geoip.mmdb` path and the startup log line. A missing or corrupt MMDB fails open, falling back to HTTP only if that tier is enabled.
- The HTTP tier needs `geoip.enabled` (or Settings) plus an ip-api key or explicit insecure-HTTP permission, and it is budgeted per request.
- An unresolved location is not an ingest failure.

## Old records disappeared after a restart

Check `retention_days`. `live` purges at startup, not only after 24 h of uptime. Orphan actors (no events left, no notes or campaigns, last seen before the cutoff) are removed too. See [Operations and backups](Operations-and-Backups#retention).

## NUL bytes or UTF-16 in sources

`SyntaxError: null bytes`, `unexpected NUL in input` or `cannot execute binary file` after copying sources to a VPS means they were re-encoded in transit. Direct `scp` of Go or Python sources is known to do this.

- Transfer with `make deploy` or `scripts/push-sources.sh`, which use tar over SSH.
- Check the checkout with `bash scripts/check-utf8.sh`.
- `scripts/fix-go-sources.sh` and `scripts/repair-text.sh` repair damaged files.

## Filing a bug

Include:

- the version and commit;
- OS and architecture;
- the install method;
- the filesystem type;
- relevant config keys (redacted);
- the exact command or request;
- the HTTP status and error text;
- the `/readyz` reason.

Keep keys, databases, payloads and private addresses out of public issues.
