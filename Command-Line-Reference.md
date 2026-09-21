# Command-line reference

Examples refer to the [documented snapshot](Home). Use an explicit configuration path on a collection host:

```bash
sudo shardlure -config /var/lib/shardlure/shardlure.yaml status
```

The global `-config` flag goes **before** the subcommand. Most commands open the store and can apply schema migrations—even `status`. Only `version` returns before configuration/database initialization. Take an upgrade backup before running a new binary against the real database.

## Inspect and ingest

| Command | Behavior |
| --- | --- |
| `version` | Print build version and commit; does not open the database |
| `status` | Print event/actor counts |
| `actors --limit=25` | List actors |
| `actor show ACTOR_ID_OR_IP` | Show an actor profile and usernames |
| `dashboard`, `dash`, `tui` | Open the forensic terminal UI |
| `ingest journal FILE` | Append/deduplicate a journal export |
| `ingest cowrie FILE` | Incrementally ingest a Cowrie JSON log |
| `reclassify cowrie --dry-run` | Preview reclassification of stored Cowrie aggregates |
| `reclassify cowrie` | Apply reclassification; does not recreate purged events |
| `ioc` | Print a small text IOC slice; this is not the full STIX export |

`--replace` is supported by ingestion but intentionally omitted from routine examples. It is destructive. Use it only when replacing data in a database you deliberately intend to rebuild.

## Serve the application

```bash
# Dashboard over an existing database; no live journal/Cowrie ingestion loop.
shardlure -config /path/to/shardlure.yaml web 127.0.0.1:8080

# Ingestion, capture, maintenance, and dashboard together.
shardlure -config /path/to/shardlure.yaml live 127.0.0.1:8080 \
  --cowrie=/path/to/cowrie.json --interval=5s

# Bind to the available tailscale0 IPv4 address, not a public wildcard.
shardlure -config /path/to/shardlure.yaml live :8080 --tailscale \
  --cowrie=/path/to/cowrie.json
```

`live` also accepts `--no-journal`. The `web` mode is not a promise of a read-only database: store initialization and bounded timestamp/provenance backfills can still write it.

Without a dashboard token, use an explicit private/loopback IP or `--tailscale`. The documented snapshot refuses wildcard/public unauthenticated listeners. Stop foreground processes with Ctrl+C so shutdown can complete normally.

## Preview intelligence sharing

```bash
shardlure -config /path/to/shardlure.yaml share bazaar --dry-run --limit 10
shardlure -config /path/to/shardlure.yaml share urlhaus --dry-run --limit 10
shardlure -config /path/to/shardlure.yaml share threatfox --dry-run --limit 10
shardlure -config /path/to/shardlure.yaml report abuseipdb --dry-run --limit 10
```

These preview outbound decisions; they do not submit intelligence to the providers. They still open the local store. See [Threat intelligence](Threat-Intelligence) for policy and configuration.

| Destination | Default submission limit | Other useful flags |
| --- | --- | --- |
| `share bazaar` | 10 samples | `--sha HASH`, `--since 240h`, `--anonymous`, `--status` |
| `share urlhaus` | 25 URLs | `--active-days 3`, `--anonymous`, `--status` |
| `share threatfox` | 25 candidates | `--active-days 3`, `--status` |
| `report abuseipdb` | 25 reports | `--min-probe 60`, `--rewindow 24`, `--status` |

Explicit `--limit=0` is unbounded. Limits govern accepted work after vetting/deduplication, not merely the first N database candidates. Some dry-run workflows may preview more candidates because no actual submission budget is consumed. Removing `--dry-run` performs external writes; review the output and provider configuration first.

## Installer wrapper

`sudo shardlure run` launches the Python VPS wrapper. From a source checkout, its commands include:

- `sudo python3 scripts/shardlure.py run` — complete setup.
- `sudo python3 scripts/shardlure.py finish` — finish interrupted setup.
- `sudo python3 scripts/shardlure.py status` — inspect service state.
- `sudo python3 scripts/shardlure.py start` / `stop` — control services.
- `sudo python3 scripts/shardlure.py plant-bait` — modify the Cowrie persona/bait filesystem.
- `sudo python3 scripts/shardlure.py uninstall` — remove the installation while retaining collected data by default.

Uninstall changes administrative SSH. Keep a working session and verify the restored port. Its `--purge` option additionally deletes the data directory: do not use it to fix ingestion or perform an upgrade.

Sources: [main CLI](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/cmd/shardlure/main.go), [sharing commands](https://github.com/hett-patell/ShardLure/tree/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/cmd/shardlure), [wrapper](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/scripts/shardlure.py).
