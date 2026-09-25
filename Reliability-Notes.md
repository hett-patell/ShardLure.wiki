# Reliability notes

What v2.8.0 changes about correctness and durability, and what it deliberately does not do. For the upgrade procedure itself, see [Upgrading](Upgrading).

## Schema ladder

Migrations are one linear ladder, **v1 → v24**. Each step is guarded and recorded in `schema_migrations`, and runs automatically when any command except `version` or `backup` opens the database. v2.7.x databases are at **v18**, and v2.8.0 brings them to **v24** on first start. Schema numbers are not release numbers.

Most early steps are index tuning. The later feature steps:

| Version | Change |
| --- | --- |
| v16 | Session side channels (HASSH, duration, arch, TTY bindings) |
| v17 | Artifact retry state: lease-based claiming, 5-attempt budget |
| v18 | `actors.flags` event-mix bitmask, so ingest folds new events instead of re-scanning history |
| v19 | Capture evidence timestamps and leases (artifact provenance repaired in the background) |
| v20 | `events.ts_unix_ns`: exact nanosecond event time |
| v21 | Partial index over events not yet converted to v20 time |
| v22 | Canonical time keys for the MalwareBazaar, URLhaus and ThreatFox submission ledgers. Triggers invalidate a key if an older writer changes the raw time. |
| v23 | Durable journal-summary derivation state |
| v24 | Durable file-capture jobs with fenced leases |

Running an older binary against a migrated database is unsupported. The old binary does not refuse, but it ignores the newer columns and jobs. Roll back by restoring a pre-upgrade backup into a new directory (see [Operations and backups](Operations-and-Backups#restore)).

## What v2.8.0 adds

**Exact event time (v20–v21).**

- New events store an exact nanosecond timestamp.
- The migration itself is schema-only, so startup never rewrites the events table.
- Legacy rows are converted after startup by a background worker. It works in bounded transactions with a durable ID cursor, and the v21 partial index shrinks as it goes.
- Until conversion finishes, readers merge converted and legacy rows with an exact parser. Windows, "latest event" and ordering stay subsecond-correct during the transition.
- Malformed legacy rows are skipped and logged without blocking later rows.

**Ledger time keys (v22).**

- Submission ledgers keep their original records.
- Ordering keys are repaired in bounded background batches.
- Deduplication and "already submitted" checks compare exact instants.

**Durable journal summaries (v23).**

- Journal actor profiles are derived incrementally with durable state, so one failing actor no longer blocks the rest.
- Profiles written before v23 show as `unknown_history`. They are never certified from partial retained data.

**Durable file capture (v24).**

- Every Cowrie download is archived through a persistent job with a fenced lease, not only the newest 200.
- Interrupted or failed jobs resume after a restart.
- Quarantine-fetch retries keep their 5-attempt budget.

**Cancellable lifecycle.**

- The signal context exists before the config and store open, so Ctrl+C or SIGTERM during startup is honoured.
- The listener binds before seeding. App APIs return `503` while starting or draining, and `/readyz` says why.
- Every worker is joined before the store closes.
- The journal tail restarts after a failure and catches up the last 5 minutes, instead of dying silently.

**Health endpoints.** `/healthz`, `/readyz` and `/metrics` read fixed monitor snapshots (see [Operations and backups](Operations-and-Backups#health-and-metrics)).

**Safe file access (`safefile`).**

- Evidence and backups are opened through pinned descriptors (`openat2`, falling back to `openat` under a systemd seccomp filter).
- Symlinks, hardlinks, mount crossings and ancestors writable by other accounts are rejected.
- Publication uses no-replace renames plus `fsync`.
- Only ext4, XFS, Btrfs, tmpfs and overlayfs are accepted. Anything else fails with an unsupported-filesystem error instead of risking an overwrite.

**Database ownership.** The store refuses a database that is not owned by the opening account, or whose directory is group- or world-writable (`unsafe database path` / `database ownership mismatch`).

**Backup and restore.** Verified, owner-only bundles. Restore targets only a new directory, and nothing is ever activated or deleted.

**Installers.**

- SSH changes are transactional with rollback.
- Installers record what they create and refuse customized or unrecognized resources.
- They refuse active services, so an existing host is upgraded by replacing the binary.

## What it does not do

- It does not recreate evidence, events or provenance that retention or earlier bugs already removed.
- It does not deduplicate historical events speculatively.
- It does not stop retention from deleting expired data on the next `live` start.
- It does not patch or restart Cowrie. A binary upgrade leaves Cowrie, `cowrie.cfg`, sshd, the firewall and your drop-ins as they were.
- It does not relax any outbound vetting gate or provider requirement.
- An `active` unit is not proof of health. Check `/readyz`, restart counts and ingest progress.

## Known limitations

- Data must live on ext4, XFS, Btrfs, tmpfs or overlayfs.
- The first dashboard load after a restart is slow on very large databases.
