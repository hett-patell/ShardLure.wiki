# Command-line reference

One binary, `shardlure`, with subcommands. Running it with no subcommand prints usage. The global `-config PATH` flag goes **before** the subcommand. See [Configuration](Configuration) for how the file is resolved when you omit it.

On a host installed by v2.8.0, run commands as the service account. The database must be owned by the account that opens it. Hosts upgraded from v2.7.x run the service as root, so there plain `sudo shardlure ...` is correct (`systemctl show -p User --value shardlure-live` prints nothing for root).

For example:

```bash
sudo -u shardlure shardlure -config /var/lib/shardlure/shardlure.yaml status
```

Every command except `version` and `backup` opens the database, and opening it applies pending schema migrations. Take a backup before pointing a new binary at production data (see [Upgrading](Upgrading)).

Unknown flags are fatal. They are never ignored. `ingest` rejects anything but `--replace`, `live` rejects unknown `--` options, and flag-parsed commands (`actors`, `reclassify`, `share`, `report`, `backup`) exit with an error. One exception: `web` treats any argument other than `--tailscale` as the listen address.

## Inspect

| Command | Behavior |
| --- | --- |
| `version` | Prints `shardlure <version> (commit <sha>)`. Opens nothing. |
| `status` | Prints event and actor counts. |
| `actors [--limit=25]` | Lists actors by last seen. `CONF` is an evidence tier (`LOW`/`MEDIUM`/`HIGH`/`CONFIRMED`), not a percentage. |
| `actor show <ip\|actor-id>` | Prints the actor as JSON plus top usernames. A bare IP matches the actor whose primary IP it is. Otherwise it tries `journal:<ip>`. |
| `ioc` | Plain-text slice of the 50 most recent actors (IP, playbook, events, rate, probe). The STIX export is in the dashboard. |
| `dashboard` (`dash`, `tui`) | Forensic terminal UI. |

## Ingest and reclassify

| Command | Behavior |
| --- | --- |
| `ingest journal <file> [--replace]` | Parses sshd journal lines. Deduplicates against stored events. |
| `ingest cowrie <file> [--replace]` | Incremental, deduplicated Cowrie JSON ingest. Safe for rotated logs. |
| `reclassify cowrie [--dry-run]` | Re-derives Cowrie actor playbooks from stored aggregates. Operator notes and campaigns are kept. Prints changed, unchanged, without-state and unrebuildable counts. |

- `--replace` is destructive. It rebuilds that source's data from the given file only. Don't use it to fix ingestion on a live collection.
- `reclassify journal` is rejected. Journal actors have nothing to re-derive.
- Actors whose events retention already purged are reported as unrebuildable. They are not recreated.

## Serve

```bash
# Dashboard over an existing database. Default address 127.0.0.1:8080.
shardlure -config /path/shardlure.yaml web [ADDR] [--tailscale]

# The daemon: ingest, capture, retention, backfills and dashboard.
shardlure -config /path/shardlure.yaml live [ADDR] \
  [--cowrie=PATH] [--interval=5s] [--no-journal] [--tailscale]
```

- `live` defaults to `:<dashboard.port>` (a wildcard) and to `cowrie.json_log`. `--interval` must be a positive Go duration.
- `--no-journal` skips the journald seed and tail.
- `--tailscale` binds the `tailscale0` IPv4 address with the given port. It fails if there is none, rather than falling back to a public bind.
- Without `SHARDLURE_DASH_TOKEN`, a public IP **or a wildcard** address (`:8080`, `0.0.0.0`) is refused at startup. Use `127.0.0.1:8080`, a private or Tailscale address, `--tailscale`, or set a token.
- `web` still writes the database: migrations and the bounded timestamp backfills run there too.
- While starting, the API answers `503` and `/readyz` reports `starting`. Stop with Ctrl+C or SIGTERM: workers are joined before the database closes.

## Backup and restore

`backup` does not open or migrate the live database, and it doesn't touch services.

```bash
shardlure -config CONFIG backup create --output NEW_BUNDLE [--include-file FILE ...] [--timeout 30m]
shardlure backup verify  --input BUNDLE [--timeout 30m]
shardlure backup restore --input BUNDLE --to NEW_DATA_DIR [--dry-run] [--timeout 30m]
```

- `create` needs a real config file. `--output` and `--to` must not exist yet.
- `--include-file` may be repeated.
- `restore --dry-run` verifies the bundle without writing anything.
- Success lines look like `created verified backup: files=N schema=24`, `verified backup: files=N bytes=N schema=24`, or `restored: files=N schema=24; no services started`.

Errors are fixed categories that never contain paths:

| Error | Usual cause |
| --- | --- |
| `backup: invalid arguments; use create, verify, or restore with documented flags` | Missing or unknown flag |
| `backup: invalid or missing configuration` | Config file not found or invalid |
| `backup: filesystem or database operation failed` | Destination exists, unsafe destination ancestry, or an I/O failure |
| `backup: incomplete operation` | For example, restoring into an existing directory |
| `backup: insufficient free space` | Not enough room for the snapshot |

Semantics and the destination rules are in [Operations and backups](Operations-and-Backups#backups).

## Outbound sharing (dry-run first)

```bash
shardlure -config /path/shardlure.yaml share bazaar    --dry-run
shardlure -config /path/shardlure.yaml share urlhaus   --dry-run
shardlure -config /path/shardlure.yaml share threatfox --dry-run
shardlure -config /path/shardlure.yaml report abuseipdb --dry-run
```

| Command | `--limit` default | Other flags |
| --- | --- | --- |
| `share bazaar` | 10 | `--sha SHA256`, `--since 240h` (local selection window only), `--anonymous`, `--comment TEXT`, `--status`, `--endpoint URL` |
| `share urlhaus` | 25 | `--active-days 3` (tighten only), `--anonymous`, `--status`, `--endpoint URL` |
| `share threatfox` | 25 | `--active-days 3` (tighten only), `--status`, `--endpoint URL` |
| `report abuseipdb` | 25 | `--min-probe 60`, `--rewindow 24` (hours), `--status`, `--endpoint URL` |

- `--limit` counts submissions made after vetting and deduplication, not candidates examined. `--limit 0` is unbounded.
- `--status` lists the local submission ledger and submits nothing.
- `--dry-run` needs no key and contacts no provider. Without it, a missing key is fatal. `report abuseipdb` also refuses unless reporting is enabled in Settings or `intel.abuseipdb.report_enabled`.
- Keys and policy resolve **Settings (database) → environment → YAML**. A key saved only in the dashboard works from the CLI.
- Removing `--dry-run` sends data to third parties. Policy details are in [Threat intelligence](Threat-Intelligence).

## Installer wrapper

`sudo shardlure run` runs `scripts/shardlure.py run` from a source checkout. The wrapper's own commands:

| Command | Behavior |
| --- | --- |
| `run` (`setup`) | Full VPS bootstrap: Go build, Cowrie, and moving the admin SSH port |
| `finish` | Resume an interrupted setup |
| `start`, `stop`, `status` | Manage `cowrie` and `shardlure-live` |
| `plant-bait` (`bait`) | Write bait files into Cowrie's filesystem, then restart Cowrie |
| `uninstall [--purge]` (`remove`) | Restore SSH and remove services and the binary. Data is kept unless `--purge`. |

Both installers refuse to run over an existing or active installation they did not create. To move an existing host to a new release, replace the binary instead. See [Upgrading](Upgrading).
