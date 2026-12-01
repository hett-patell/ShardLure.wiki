# Research and measurement

These features require a research-enabled build. Open **Intel → Research**. Panels load on demand; windowed studies use at most seven days. They do not block traffic, change campaigns, or submit reports.

| View | What it measures | What it does not prove |
| --- | --- | --- |
| Collection coverage | Five-minute collection observations retained for 21 days by `live`. Cowrie log reads and journal follower progress are separate. | A reachable SSH listener or a complete historical record. Missing intervals stay unknown; backfill does not establish coverage. |
| Same-session outcomes | Sessions selected by first retained connection. An observed close or 15 minutes of observed inactivity settles a session. Open it to see transfers, archive job outcomes and distinct archived hashes. | A disconnect when only grace elapsed, or execution when bytes were archived. |
| Script changes | Settled script or family activity across complete UTC hours. Returning and rising labels need comparable coverage. | Global novelty or shared ownership. |
| Authentication waves | Spread, time and target-category overlap of failed-authentication records. Host SSH and Cowrie counts are separate. | Unique attempts, attribution or a reason to block. |
| SSH key roles | Exact SHA-256 fingerprint overlap between decoy mentions, retained host SSH acceptances and the current operator inventory. | Compromise or an acceptance for a key merely mentioned in Cowrie. |
| Synthetic decoy files | Explicit observations of emulated reads, denied reads and SFTP reads returning bytes for declared synthetic assets. | Successful access from a command reference, complete file transfer or exfiltration. |
| Sensor comparison | Shared, fully covered UTC hours and coarse behavior overlap across two owned installations. | Shared source identities or a causal explanation for traffic differences. |

**Payload verdict evidence** is in the payload inspector. It separates VirusTotal analysis time from retrieval time, retains changed findings, and keeps operator-confirmed aliases and operator-entered report references separate. Opening the panel reads the cache only. **Not found in VirusTotal** is not a novelty claim. ShardLure does not fetch operator-entered report URLs.

## Operator setup

- Configure a dashboard token for SSH key roles, writing verdict notes, and sensor snapshot export/comparison. Set `SHARDLURE_KEY_INVENTORY` to a local JSON array of public fingerprints (`SHA256:…`) or objects with `fingerprint` and optional `label`. Do not put keys in this file. Host acceptances excluded at ingestion by `admin_ips` are not recovered.
- For sensor comparisons, set distinct pseudonymous `SHARDLURE_RESEARCH_SENSOR_ID` values, matching `SHARDLURE_RESEARCH_EPOCH` and `SHARDLURE_RESEARCH_PROFILE` values, and the actual matching `SHARDLURE_RESEARCH_COWRIE_VERSION` on both sensors. Change the epoch when collection-relevant configuration changes. Export a snapshot on one sensor and select it on the other. Imports are not retained, contain only deployment tags and hour-level counts, and never include addresses, credentials, commands, individual hashes, or files.
- Synthetic decoy-file observations are opt-in. On the supported pinned Cowrie checkout, after the standard persona patches, run `python3 install/persona/optional/decoy-file-evidence.py COWRIE_HOME --check` from the ShardLure source tree. Omit `--check` to apply, then restart Cowrie. Use `--revert` before a Cowrie upgrade. No observations does not distinguish an inactive asset from missing instrumentation; unsupported channels are not counted as transfers.

See [Dashboard and investigations](Dashboard-and-Investigations) and [Configuration](Configuration).
