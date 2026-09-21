# Reliability notes

## Version boundary

As checked on September 21, 2026:

| Reference | Meaning |
| --- | --- |
| `v2.7.0`, published September 7, 2026 | Latest published release checked for this Wiki |
| `fix/reliability` at `e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d` | Unreleased source baseline documented here |
| SQLite schema v21 | Database schema reached by that source baseline; not an application release number |

Do not describe the reliability branch as a published v2.7.1 release or assume downloading v2.7.0 includes later fixes. Check both the binary's `version` output and the Git commit/build provenance.

## Review-remediation changes at e0bbe7b

| Area | Corrected behavior | Operator significance |
| --- | --- | --- |
| Event deduplication | Historical trimmed and fixed-width timestamp forms are matched together, including chunk boundaries | Reduces duplicate ingestion during mixed-format migration/backfill |
| Artifact backfill transactions | Repairs and cursor advancement commit together in bounded batches | Interrupted repair cannot silently skip its uncommitted work |
| Artifact leases/outcomes | Modern leases and completed capture state survive legacy repair | Backfill must not invalidate an active worker or overwrite a valid result |
| Retention | Artifact expiry follows observation recency rather than immutable initial provenance | Recently observed evidence is not removed merely because its first observation is old |
| Cowrie SFTP permissions | Finalized captures, including retained duplicate destinations, normalize to `0640` | The capture reader can use Cowrie group access without execute/world access |
| Legacy repair coverage | A fresh repair cursor revisits rows previously passed by the old cursor | Previously touched legacy rows can receive the missing provenance repair |
| Mixed timestamp ordering | Exact timestamp handling replaces coarse legacy ordering | Boundary/window/latest-event reads preserve subsecond ordering |
| Query bounds and indexes | Schema v21 adds a partial legacy-timestamp index; capped and scoped reads retain appropriate index paths | Avoids unnecessary large scans/materialization while old timestamps are converted |
| ThreatFox partial success | Durable earlier successes remain counted when later work fails or is cancelled | A partial batch failure does not erase successful IOC submissions |
| Tailscale service preflight | Generated preflight uses the resolved executable path with systemd-safe quoting | Startup does not depend on an assumed binary location or unsafe shell interpolation |

These entries summarize related changes; they are not independent guarantees that every historical inconsistency has been repaired.

## What the update does not do

- It does not infer missing evidence or reconstruct already-deleted provenance.
- It does not automatically remove historical duplicate events as a speculative cleanup.
- It does not bypass provider eligibility, authentication, or external account restrictions.
- It does not stop configured retention from deleting expired data on a subsequent live startup.
- It does not make a cross-build, passing mock-provider suite, or service `active` state equivalent to a complete production verification.

## Validation and rollout expectations

The source remediation was checked with ordinary/race Go tests, vet, installer/release tests, Cowrie patch checks, builds, and dashboard smoke tests. The ARM rollout also exercised isolated ARM-native store/web/URLhaus/ThreatFox suites, a disposable migration, inert deployed-code SFTP cases, live read-only APIs, database integrity, and baseline-data/evidence preservation.

Those are observations about this tested snapshot and rollout, not a promise of future provider availability or all deployment configurations. No actual public intelligence submission was used as a deployment test.

Use a fresh backup and repeat the checks relevant to your environment. A binary upgrade does not automatically patch or restart a separately installed Cowrie process. See [Operations and backups](Operations-and-Backups).

Sources: [remediation commit](https://github.com/hett-patell/ShardLure/commit/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d), [implementation/verification notes](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/docs/superpowers/plans/2026-09-21-review-remediation.md), [release v2.7.0](https://github.com/hett-patell/ShardLure/releases/tag/v2.7.0).
