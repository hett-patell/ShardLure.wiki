# Getting started

This local walkthrough uses a throwaway database and the bundled sample journal. It does **not** install Cowrie, change SSH, run an installer, or fetch attacker payloads.

## 1. Build v2.8.0

You need Git and Go 1.27 (the version in `go.mod`). An older Go that supports toolchain downloads will fetch 1.27 automatically unless `GOTOOLCHAIN=local` is set.

```bash
git clone --branch v2.8.0 https://github.com/hett-patell/ShardLure.git
cd ShardLure
go build -o shardlure ./cmd/shardlure
./shardlure version
```

A plain local build reports `dev (commit unknown)`; release binaries report their tag. To run a release binary instead, see [Installation](Installation).

## 2. Create an isolated configuration

```bash
SHARDLURE_DEMO_DIR="$(mktemp -d)"
printf 'data_dir: "%s/data"\nretention_days: 0\ncapture:\n  enabled: false\n  quarantine_fetch: false\ngeoip:\n  enabled: false\n  insecure_http: false\n' \
  "$SHARDLURE_DEMO_DIR" > "$SHARDLURE_DEMO_DIR/shardlure.yaml"
```

Keep this terminal open so the variable stays set. Always pass `-config` explicitly: without it the CLI uses `$SHARDLURE_CONFIG`, then `~/.local/share/shardlure/shardlure.yaml`, then a system configuration (`/etc/shardlure/shardlure.yaml` or `/var/lib/shardlure/shardlure.yaml`), and could open a real collection database.

## 3. Import the sample and inspect it

```bash
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" ingest journal testdata/sample.journal
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" status
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" actors --limit=10
```

The sample yields 7 events and 3 actors. Import appends and deduplicates by default. Do not use `--replace` against a collection database: it replaces the existing data.

## 4. Open the dashboard

```bash
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" web 127.0.0.1:8080
```

- Globe view: `http://127.0.0.1:8080/`
- Analyst console: `http://127.0.0.1:8080/intel`

Use another port (for example `127.0.0.1:18080`) if 8080 is taken. Without `SHARDLURE_DASH_TOKEN` the server logs an unauthenticated-dashboard warning; that is fine on loopback. Stop it with Ctrl+C.

The sample contains journal events only, so empty payload panels, no HASSH coverage, and an inactive Cowrie status are expected. Its timestamps may fall outside the dashboard's recent window, so recent-activity charts can be empty while `status` shows events. Geolocation is disabled in this demo.

## Next steps

- [Installation](Installation) for a real honeypot host
- [Dashboard and investigations](Dashboard-and-Investigations)
- [Configuration](Configuration)
