# Getting started

This local walkthrough uses a disposable database and sample journal data. It does **not** install Cowrie, change SSH, run the VPS installer, or fetch attacker payloads.

## 1. Get and build the documented snapshot

Install Git and the Go toolchain required by the snapshot's `go.mod`: Go 1.27 for this baseline.

```bash
git clone --branch fix/reliability https://github.com/hett-patell/ShardLure.git
cd ShardLure
git checkout --detach e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d
go build -o shardlure ./cmd/shardlure
./shardlure version
```

This is an unreleased source snapshot. A plain local build may identify itself as `dev`; record the Git commit as well. For released binaries, see [Installation](Installation).

## 2. Create an isolated configuration

```bash
SHARDLURE_DEMO_DIR="$(mktemp -d)"
printf 'data_dir: "%s/data"\nretention_days: 0\ncapture:\n  enabled: false\n  quarantine_fetch: false\ngeoip:\n  enabled: false\n  insecure_http: false\n' \
  "$SHARDLURE_DEMO_DIR" > "$SHARDLURE_DEMO_DIR/shardlure.yaml"
```

Keep this terminal open so the variable remains available. Always pass this configuration explicitly: otherwise a system-installed configuration can point the CLI at a real collection database.

## 3. Import the sample and inspect it

```bash
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" ingest journal testdata/sample.journal
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" status
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" actors --limit=10
```

Importing appends and deduplicates by default. Do not add `--replace` to commands aimed at a collection database: it is a destructive replacement mode, not an upgrade option.

## 4. Open the dashboard

```bash
./shardlure -config "$SHARDLURE_DEMO_DIR/shardlure.yaml" web 127.0.0.1:8080
```

Visit `http://127.0.0.1:8080/` for the globe view and `http://127.0.0.1:8080/intel` for the analyst console. Use `127.0.0.1:18080` if port 8080 is occupied. Stop with Ctrl+C.

The sample contains journal events, not captured Cowrie sessions. Empty payload panels, missing HASSH coverage, or an inactive Cowrie status are expected. Its timestamps can also fall outside the dashboard's default recent window, so a recent-activity chart may be empty even while `status` shows imported events. Geolocation is deliberately disabled in this demo.

Continue with [Dashboard and investigations](Dashboard-and-Investigations), [Installation](Installation), or [Configuration](Configuration).

Sources: [CLI dispatcher](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/cmd/shardlure/main.go), [configuration](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/config/config.go).
