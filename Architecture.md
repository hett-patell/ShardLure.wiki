# Architecture

ShardLure is a Go application with a separate Python Cowrie honeypot and Python/shell installation tooling. Cowrie and ShardLure are separate systemd services; their collection contract is the JSON log file, not an in-process API.

```text
Cowrie SSH listener -> JSON logs --+
                                  +-> parsing -> actor clustering -> SQLite
OpenSSH journald -----------------+                                 |
                                                                    +-> web dashboard / TUI
Cowrie downloads and TTY -> evidence capture -------------------------+
                                                                    +-> enrichment cache
                                                                    +-> vetted, explicit sharing
```

## Main components

| Component | Responsibility |
| --- | --- |
| `cmd/shardlure` | Command dispatch, configuration, lifecycle, live-mode orchestration |
| `pkg/models` | Shared event/actor vocabulary |
| `internal/ingest/cowrie` | JSON parsing, incremental offsets, rotations, session/HASSH binding |
| `internal/ingest/journal` | Journal parsing, deduplicated ingestion, live follow |
| `internal/actor` | Identity grouping, behavioral playbooks, evidence scoring |
| `internal/store` | SQLite schema, serialized writes, indexed reads, ledgers, backfills, retention |
| `internal/capture` | Capture discovery, safe fetching, retries, evidence archiving |
| `internal/intel` | Provider clients, eligibility gates, sharing/reporting workflows |
| `internal/settings` | Durable settings plus the running process's synchronized view |
| `internal/web` | HTTP routes, authentication, query caches, embedded dashboard assets |
| `tui` | Forensic terminal interface |
| `scripts` and `install/persona` | Installers, deployment/check scripts, Cowrie compatibility patches |

## Identity and ingestion

Journal actors are keyed as `journal:<source-ip>`. Cowrie uses `cowrie:<hassh>`, falling back to an IP when no fingerprint is available. Admin IPs/CIDRs are excluded from clustering.

Incremental Cowrie ingestion records an inode, consumed byte offset, and a short-file-head signature. This detects ordinary rotation, truncation, and copy-truncate replacement without rereading the entire file every tick. Unsupported or oversized lines must not permanently wedge the cursor.

HASSH is collected from key-exchange events and associated with session events separately. Actor aggregates are folded from new evidence; event-mix flags avoid repeatedly rescanning a complete actor history.

Deduplication must handle both historical trimmed timestamps and newer fixed-width UTC representations. The reliability fixes keep paired representations in the same query chunk during concurrent backfill.

## Live lifecycle

After initial history ingestion and capture, live mode runs the HTTP server alongside workers for:

1. Journal follow, when enabled, with restart/backoff on failure.
2. Periodic Cowrie append ingestion and capture, normally every 5 seconds.
3. Retention at startup and every 24 hours.
4. Artifact retries when capture and quarantine fetching are enabled.
5. Bounded artifact-provenance and event-timestamp backfills.

Shutdown cancels work and coordinates handlers/workers before shared resources close. `web` omits live collection but still opens/migrates the store and runs backfills.

## Storage and migrations

SQLite runs in WAL mode. An application write mutex serializes writes while a connection pool allows parallel readers. Database files are restricted to `0600`.

The documented snapshot reaches **schema v21**. Recent steps add session metadata, retry/lease state, actor flags, capture provenance, exact event nanoseconds, and a partial legacy-timestamp index. The migration version is not the application release version.

Long-running backfills use bounded transactions and durable cursors. Provenance repair must preserve modern fetch outcomes and leases, and row repair plus cursor advancement must commit together. Malformed legacy values are not silently treated as valid timestamps.

Read paths merge indexed migrated timestamps with exact parsing over legacy rows. Large-window views cap materialized events and expose the uncapped total. Actor/source-scoped queries retain their selective index paths rather than forcing a global scan.

## Capture and sharing boundaries

Capture evidence distinguishes first observation, latest observation, fetch attempts, successful fetch time, and lease state. Retention follows observation recency; reporting freshness follows successful fetch provenance. These timestamps are not interchangeable.

Every outbound integration keeps its eligibility policy in one `Vet` gate used by both CLI and HTTP handlers. Durable submission ledgers prevent accidental repeat uploads/reports. Partial success remains recorded even if a later provider or ledger operation fails.

## Dashboard performance

Query caching belongs in the web layer. Frequently changing counters, distribution summaries, and lifetime aggregates use different refresh periods. Window-event caching is single-flight and bounded in entry count; failed refreshes can retain last-good results. Assets, fonts, and the globe engine are embedded in the executable.

For contributor guidance and the rationale behind sensitive invariants, read [CLAUDE.md](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/CLAUDE.md), then inspect the implementation and tests. `AGENTS.md` delegates to that document rather than duplicating it.

Sources: [main lifecycle](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/cmd/shardlure/main.go), [store](https://github.com/hett-patell/ShardLure/tree/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/store), [capture](https://github.com/hett-patell/ShardLure/tree/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/capture).
