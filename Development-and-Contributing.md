# Development and contributing

The repository is one Go module, with Cowrie integration and Python/shell installation tooling. This page follows the [Wiki baseline](Home); read the selected checkout's `go.mod` and CI workflow when working on another version.

## Read the project guidance first

[CLAUDE.md](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/CLAUDE.md) is the repository's shared agent/contributor architecture guidance. `AGENTS.md` delegates to it. Do not create another copy of those instructions that can drift independently.

For contribution policy, see [CONTRIBUTING.md](https://github.com/hett-patell/ShardLure/blob/main/CONTRIBUTING.md). Report security issues through [SECURITY.md](https://github.com/hett-patell/ShardLure/blob/main/SECURITY.md), not a public issue containing an exploit or secrets.

## Build and test

The baseline requires Go 1.27. Run from the source checkout, not a live data directory:

```bash
go mod verify
go build -o shardlure ./cmd/shardlure
go test ./... -count=1
go test -race ./... -count=1
go vet ./...
python3 -m unittest scripts/test_release_contracts.py scripts/test_shardlure.py
bash scripts/check-utf8.sh
bash scripts/check-cowrie-patches.sh
```

The race build needs the platform's normal race-detector prerequisites. The Cowrie patch check obtains the pinned checkout and validates compatibility, rejected partial states, idempotence, and inert capture behavior. It does not need to modify an installed honeypot.

`make build` additionally runs `go mod tidy`, which can modify module files. Use direct `go build` if that is not intended.

Run a disposable web smoke test after building:

```bash
BIN=./shardlure PORT=18080 bash scripts/ci-web-smoke.sh
```

Choose an unused port. The smoke script manages its own temporary database/server; it is not a production health-check script.

## ARM64 cross-build

```bash
mkdir -p build
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
  go build -trimpath -o build/shardlure-linux-arm64 ./cmd/shardlure
```

Cross-compilation confirms a build, not runtime correctness on the target. Verify the executable on ARM and test a disposable migration before a production rollout. Follow [Operations and backups](Operations-and-Backups).

## Parser fuzzing

```bash
make fuzz FUZZTIME=60s
```

The fuzz targets cover journal lines, Cowrie JSON input, and the Cowrie TTY binary decoder. Ordinary tests execute the seed corpus; the fuzz search is opt-in. Do not commit opaque binary failing inputs that violate the repository's UTF-8 check—turn a finding into a readable regression test.

## Changes that need extra care

- **Timestamp/dedup logic:** include mixed-format timestamps, nanosecond ordering, backfill concurrency, and SQL chunk boundaries.
- **Queries:** inspect query plans and capped behavior with realistic cardinality; tiny fixtures can hide a full-table scan.
- **Capture:** preserve provenance, lease ownership, terminal outcomes, retry budgets, and reference-safe retention.
- **Sharing:** exercise local fake providers for auth failures, rate limits, malformed/oversized responses, cancellation, ledger failures, and partial success. Never use real public submissions as unit tests.
- **Installer/Cowrie changes:** check the pinned source, incompatible/partially patched files, existing customizations, account permissions, and service generation. Never exercise SSH migration on your active management connection as a casual test.
- **Dashboard metrics:** verify the intended quantity independently, not just response shape. The repository includes `scripts/verify-widgets.py`; review its endpoint/path assumptions and sensitive outputs before use.

## Release and documentation workflow

The release workflow builds target binaries, smoke-tests them, creates `SHA256SUMS`, uploads to a draft release, and publishes after successful asset upload. Follow [docs/RELEASING.md](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/docs/RELEASING.md); this Wiki does not authorize creating a tag or release as part of an ordinary documentation edit.

The Wiki has its own Git repository, separate from application branches:

```bash
git clone https://github.com/hett-patell/ShardLure.wiki.git
cd ShardLure.wiki
```

Update related pages together, maintain the sidebar, verify internal/source links, and check shell/YAML examples. Keep the Home version baseline accurate and mark unreleased behavior explicitly. Never publish live credentials, deployment addresses, collected telemetry, or private incident details in examples.

Sources: [CI workflow](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/.github/workflows/ci.yml), [Makefile](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/Makefile), [Cowrie checks](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/scripts/check-cowrie-patches.sh).
