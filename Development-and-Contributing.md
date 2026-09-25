# Development and contributing

ShardLure is a single Go module (`github.com/networkshard/shardlure`, Go 1.27) with one binary dispatched from `cmd/shardlure/main.go`, plus Python and shell tooling for installation and Cowrie patching.

- Architecture and the rationale behind sensitive invariants: [CLAUDE.md](https://github.com/hett-patell/ShardLure/blob/v2.8.0/CLAUDE.md) (`AGENTS.md` points to it). Summary in [Architecture](Architecture).
- Contribution policy: [CONTRIBUTING.md](https://github.com/hett-patell/ShardLure/blob/main/CONTRIBUTING.md).
- Security issues: [SECURITY.md](https://github.com/hett-patell/ShardLure/blob/main/SECURITY.md), never a public issue.

## Build and test

```bash
make build          # go mod tidy && go build -o shardlure ./cmd/shardlure
make test           # go test ./...
go vet ./...        # CI runs this; keep it clean
go test ./internal/store/ -run TestName    # one package / one test
```

`make build` runs `go mod tidy`, which can rewrite `go.mod`/`go.sum`; use `go build -o shardlure ./cmd/shardlure` if you do not want that.

If the default Go build cache is not writable (sandboxes, read-only homes), point it elsewhere:

```bash
GOCACHE=/tmp/go-cache go test ./...
```

Run the same checks CI runs before opening a PR:

```bash
bash scripts/check-utf8.sh
python3 -m unittest scripts/test_release_contracts.py scripts/test_shardlure.py \
  scripts/test_installer_safety.py scripts/test_ssh_transition.py
bash scripts/check-cowrie-patches.sh
gofmt -l $(git ls-files '*.go')          # must print nothing
go mod verify && go vet ./... && go test ./...
go build -o shardlure ./cmd/shardlure && ./shardlure version
bash scripts/ci-web-smoke.sh             # BIN=./shardlure PORT=18080 by default
```

`check-cowrie-patches.sh` fetches the pinned Cowrie commit into a temporary directory; it never touches an installed honeypot. `ci-web-smoke.sh` boots its own temporary server; it is not a production health check. There is no lint step beyond `go vet` and `gofmt`.

Try it against sample data:

```bash
make run-sample     # ingests testdata/sample.journal and lists actors
```

## Fuzzing

Three fuzz targets cover the parsers that consume attacker-controlled bytes:

| Target | Package |
| --- | --- |
| `FuzzParseLine` | `internal/ingest/journal` (sshd journal lines) |
| `FuzzParseReader` | `internal/ingest/cowrie` (Cowrie JSON log) |
| `FuzzDecodeTTYReader` | `internal/capture` (packed Cowrie TTY records) |

```bash
make fuzz                 # 60s per target
make fuzz FUZZTIME=5m
```

CI does not fuzz, but `go test ./...` runs each target's seed corpus. Failing inputs land in `testdata/fuzz/` as binary files: do not commit them (the UTF-8 check rejects them). Pin the finding as a readable unit test instead.

## CI pipeline

`.github/workflows/ci.yml` runs on pushes to `main`, on `v*` tags and on every pull request. The workflow token defaults to read-only (`contents: read`); only the release job gets `contents: write`.

1. **test** (ubuntu-latest), in order:
   - `scripts/check-utf8.sh` (fails on UTF-16 BOMs or NUL bytes in tracked files)
   - Python unit tests: release contracts, Cowrie pin/checkout contracts, installer filesystem and SSH transactions
   - `scripts/check-cowrie-patches.sh`
   - `gofmt -l` over tracked Go files must be empty
   - `go mod download`, `go mod verify`, `go vet ./...`
   - `go test -coverprofile=coverage.out ./...` plus a coverage summary
   - native build, `./shardlure version` smoke, `scripts/ci-web-smoke.sh`
2. **cross-build** (after test): `linux-amd64`, `linux-arm64`, `linux-armv7` with `CGO_ENABLED=0 -trimpath` and version/commit ldflags; foreign architectures run `version` under QEMU. Binaries are uploaded as workflow artifacts.
3. **installer-integration** (after cross-build): calls `.github/workflows/installer-integration.yml` with the native amd64 artifact.
4. **release** (tags only, after cross-build and installer integration): see [Releasing](#releasing).

## Installer integration test

`installer-integration.yml` is a reusable workflow that runs on a fresh GitHub-hosted `ubuntu-24.04` VM (45 minute timeout):

- A provisioning step creates a root-owned disposable-guest marker recording the run, repository and commit.
- `scripts/integration/ubuntu-guest.sh` refuses to run unless it is inside a GitHub-hosted Linux runner with that marker, as root. It then checks the marker identity, Ubuntu version, architecture and real systemd before doing anything invasive.
- The guest exercises the installers with real systemd, real sshd, throwaway accounts and keys, a retained control connection and independent SSH clients. Cowrie is restricted to loopback, collection events are inert, nothing is submitted to public intelligence services and no payload is executed.
- Only a redacted JSON receipt is uploaded, never keys, databases, raw configuration or collected files.

**Never run `ubuntu-guest.sh` or create the marker on a workstation, a collection VPS or a self-hosted runner**, even for troubleshooting. Local Python tests cover installer quoting, descriptor races, provenance, activation failure and rollback, but they do not replace the guest run.

## Deploying source to a VPS

Never `scp` Go or Python sources to the VPS: the transfer has silently corrupted them to UTF-16 before. Use the tar-over-SSH script:

```bash
make deploy                                  # scripts/push-sources.sh arm
bash scripts/push-sources.sh HOST [REMOTE_DIR]
```

If sources do arrive mangled, `scripts/fix-go-sources.sh` and `scripts/repair-text.sh` repair them, and `check-utf8.sh` in CI stops them from being committed. For binary upgrades of an installed host, follow [Upgrading](Upgrading).

## Changes that need extra care

- **Store and queries:** check `EXPLAIN QUERY PLAN` at realistic cardinality; many migrations exist only to fix plans. New schema is the next migration step (after v24).
- **Timestamps and dedup:** cover mixed legacy/nanosecond timestamps and backfill running concurrently with ingest.
- **Capture:** preserve provenance, lease ownership, retry budgets and the no-execute boundary.
- **Sharing:** keep policy inside the single `Vet` gate; never pre-filter candidates tighter than the gate. Test with local fake providers, never real submissions.
- **Installer and Cowrie patches:** update the patch set and `check-cowrie-patches.sh` together; never test SSH migration on your live management connection.
- **Frontend:** `frontend_a11y_test.go` pins accessibility, polling and responsive rules; themes are exactly `signal`, `meridian` and `sprite`.

## Releasing

Releases are cut by pushing an **annotated** version tag. Merge the release changes and push `main` first:

```bash
git switch main
git pull --ff-only origin main
git push origin main
git tag -a vX.Y.Z -m 'ShardLure vX.Y.Z'
git push origin refs/tags/vX.Y.Z
```

CI then owns the release:

- The tag run must pass the test job, all cross-builds **and** the disposable Ubuntu installer integration; the release job depends on both, so an installer regression blocks publication.
- The release job restores the annotated tag object (checkout rewrites it to a commit ref) because `scripts/publish-release.sh` refuses lightweight tags.
- It stages the three `shardlure-linux-*` binaries and `scripts/installer_safety.py`, generates `SHA256SUMS` over all of them, creates or reuses a draft release, uploads every asset and **publishes only after the upload succeeds**. If a build or upload fails, nothing is published.

`scripts/install.sh` verifies both the binary and `installer_safety.py` against `SHA256SUMS` before running them.

## Editing this Wiki

The Wiki is its own Git repository:

```bash
git clone https://github.com/hett-patell/ShardLure.wiki.git
```

Update related pages together, keep `_Sidebar.md` in sync, and check commands against the code. Never publish credentials, deployment addresses, collected telemetry or incident details in examples.
