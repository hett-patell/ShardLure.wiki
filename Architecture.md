# Architecture

ShardLure is one Go binary (module `github.com/networkshard/shardlure`, Go 1.27) plus a separate Cowrie SSH honeypot process and Python/shell installer tooling. ShardLure and Cowrie run as separate systemd units with no IPC: the only contract between them is Cowrie's JSON log on disk (`$DATA_DIR/cowrie/var/log/cowrie/cowrie.json`). `shardlure-live.service` has `Wants=cowrie.service`.

```text
Cowrie SSH -> cowrie.json ---+
                             +-> ingest -> []Event -> cluster -> Actor -> SQLite -> web dashboard / TUI
journald sshd lines ---------+                                              +-> enrichment (inbound IP reputation)
                                                                            +-> share / report (outbound, manual)
Cowrie downloads + TTY logs -> capture -> evidence/ (quarantine, cowrie, cowrie-tty, meta)
```

## Main components

| Package | Responsibility |
| --- | --- |
| `cmd/shardlure` | Subcommand dispatch, config, live-mode runtime and lifecycle |
| `pkg/models` | Shared vocabulary (`Event`, `Actor`, `AggregatedActor`, `IPStat`, kind/source constants) so `store` and `actor` avoid an import cycle |
| `internal/ingest/cowrie`, `internal/ingest/journal` | Parsing, full-replace and incremental append ingest, live follow |
| `internal/actor` | Clustering, playbook labels, `ProbeScore`, confidence tiers |
| `internal/store` | SQLite schema, migrations, serialized writes, bounded reads, ledgers, retention, backfills |
| `internal/capture` | URL extraction, SSRF-hardened quarantine fetch, Cowrie download/TTY archiving, retries |
| `internal/intel/*` | Enrichment providers, VirusTotal hash lookup, sharing/reporting clients and their `Vet` gates, STIX export |
| `internal/settings` | Keystore: DB value, then `SHARDLURE_*` env var, read live |
| `internal/web` | HTTP routes, auth, query caches, embedded dashboards |
| `internal/observability` | Process health `Monitor` behind `/healthz`, `/readyz`, `/metrics` |
| `internal/safefile`, `internal/backup` | Descriptor-pinned file I/O; backup create/verify/restore |
| `tui` | Forensic terminal UI (`shardlure dashboard`) |

## Ingest

Both sources parse text into events, assign actor IDs and persist. Each supports full replace (`--replace`) and incremental, deduplicated append (used by the live daemon).

- **Incremental Cowrie ingest is O(new bytes).** It stores inode, consumed byte offset and a SHA-256 of the file's first 512 bytes. Rotation is detected by inode change, truncation (size below offset) and head-signature change (copytruncate). The offset advances only by bytes actually consumed. A bounded line reader skips (but consumes) oversized attacker lines instead of wedging.
- **HASSH stamping.** Cowrie emits HASSH only on `cowrie.client.kex`, which is not persisted. Ingest records session-to-HASSH bindings as a side channel and back-fills them onto the session's events, so Cowrie actors cluster by fingerprint rather than IP.
- On startup the live daemon seeds history: the last 30 days of journald sshd lines (unless `--no-journal`), rotated Cowrie logs, the current Cowrie log, then one capture pass.

## Actors

An actor is a clustered attacker identity, not one row per IP:

- `journal:<src_ip>`: journald actors cluster by IP; their attempted-username mix is their profile.
- `cowrie:<hassh>`: Cowrie actors cluster by HASSH, so one fingerprint across several IPs is one actor. Falls back to `cowrie:<src_ip>` without a HASSH.
- **Admin IPs and CIDRs** (for example Tailscale `100.64.0.0/10`) are excluded from all clustering.
- Playbooks (`fast_dictionary_spray`, `crypto_target`, `handshake_scan`, `scanner_tool`, ...) come from username taste and attempt rate. `ProbeScore` (0-100) and `Confidence` tiers drive sorting and report vetting.
- A persisted event-mix bitmask (`actors.flags`) lets ingest fold new events into the stored aggregate instead of rescanning each actor's history. `shardlure reclassify cowrie` re-derives playbooks from stored aggregates.

## Live daemon

`shardlure live` (see `cmd/shardlure/runtime.go`) opens one store and one keystore, starts the web listener, seeds history once the listener is bound, then runs these workers until a signal cancels the root context:

| Worker | Runs in | What it does |
| --- | --- | --- |
| Backfills | `web` and `live` | Bounded, cursor-driven repairs: artifact provenance/timestamps, legacy event timestamps into `events.ts_unix_ns`, then submission-ledger time keys |
| Journal summaries | `web` and `live` | Advances pending journal-actor summary derivation in small batches |
| Cowrie ingest | `live` | Every `--interval` (default 5s): append-ingest `cowrie.json`, then a capture pass (command URL extraction and quarantine fetch, Cowrie source discovery) |
| File capture | `live`, capture enabled | Works the durable file-capture job queue (fenced leases) so every Cowrie download and TTY log is archived into evidence |
| Artifact retry | `live`, capture + `quarantine_fetch` enabled | Retries failed quarantine fetches with lease-based claiming and a 5-attempt budget |
| Journal tail | `live`, unless `--no-journal` | `journalctl -f` follow with restart and a 5-minute catch-up after each stop |
| Retention | `live` | At startup and every 24h: `MaintenancePurge` plus old source-file purge |

The HTTP server additionally runs two samplers that refresh the health monitor. `shardlure web` serves a static database: it runs only the backfill and journal-summary workers, with no ingest, capture or retention.

## Lifecycle and health

- One `observability.Monitor` per process holds fixed, mutex-protected phase (`starting`, `serving`, `draining`) and per-worker state. Samplers refresh it every 5s with a 1s budget; readiness goes stale after 15s; expensive gauges refresh once a minute.
- `/healthz`, `/readyz` and `/metrics` read only monitor snapshots. They follow the `/debug/*` access rule (see [Security](Security)).
- Startup is cancellable: the signal context exists before config and store open, seeding waits for the listener, and application APIs return `503` with `Retry-After` while starting or draining. Every worker is joined before the store closes.

## Store

- SQLite via `modernc.org/sqlite`, WAL mode, a pool of 8 connections so reads run in parallel.
- **Writes are serialized by one application mutex (`writeMu`)**, not by a single-connection pool. Every writer (ingest, capture, retention, web) goes through it.
- The database file is `chmod 0600`; it holds attacker passwords and settings.
- **Migrations are a linear ladder v1 to v24**, each guarded and recorded in `schema_migrations`. Most steps are index tuning. The recent feature steps: v16 session side channels, v17 artifact retry state, v18 actor flags, v19 capture evidence timestamps and leases, v20 `events.ts_unix_ns`, v21 a partial index of unconverted timestamps, v22 canonical time keys for submission ledgers, v23 durable journal-summary state, v24 durable file-capture jobs. The schema version is not the release version.
- v20 is schema-only during `Open`; legacy rows are converted afterwards by the backfill worker in bounded transactions, so startup never rewrites the events table.
- Retention deletes events in 5000-row transactions, releasing the write lock between chunks, unlinks matching evidence (only under an explicitly configured evidence root), runs `PRAGMA optimize`, then removes orphan actors that have no surviving events, are past the cutoff and carry no operator annotations.
- Windowed UI reads are capped (`EventsSinceCapped`, 200,000 newest events) and report the true total.

## Web layer and caching

- Assets are embedded with `go:embed`: `index.html`, `intel.html`, `themes.css`, the vendored Cobe globe engine, vis-network (loaded on first use), brand assets and self-hosted fonts. The CSP allows only `'self'`.
- Query caching lives in the web layer, tiered by how fast values change:
  - live stats: 10s (event/actor counts, intent/playbook counts, 72h hourly by kind, Cowrie liveness)
  - distributions: 1 minute (kind/source)
  - lifetime aggregates: 5 minutes (unique IPs, countries, top IPs/users/commands, session count)
  - HASSH coverage: 5 minutes (an all-history scan)
  - dashboard extras: 10s (72h hourly counts, recent shell sessions)
  - windowed events: 15s, single-flight, at most 4 cached windows
- A tier that fails to refresh serves its last good value; only a tier that has never succeeded is an error. Degenerate lifetime values (such as an empty country list while geolocation fills in) expire on the 10s TTL instead of 5 minutes.
- Geolocation is two-tier: a local MaxMind MMDB first, then optional ip-api.com HTTP for IPs the database cannot answer.

## Outbound boundary

Every outbound integration keeps its policy in a single `Vet` function that both the CLI and the dashboard call; hard rejects always beat accept signals, and candidate structs carry no host or session identifiers. Submission ledgers dedupe repeat uploads and are never purged. Nothing is shared on a timer. See [Threat Intelligence](Threat-Intelligence).

For the rationale behind sensitive invariants, read [CLAUDE.md](https://github.com/hett-patell/ShardLure/blob/v2.8.0/CLAUDE.md) and the code comments; several guards that look removable are load-bearing.
