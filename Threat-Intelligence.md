# Threat intelligence

ShardLure has two separate directions:

- **Inbound enrichment:** looking up attacker IPs and payload hashes against third-party feeds.
- **Outbound sharing:** submitting vetted payloads, URLs, IOCs and IPs to MalwareBazaar, URLhaus, ThreatFox and AbuseIPDB.

Looking something up never shares it. Nothing is shared on a timer: every outbound submission is a manual CLI run or a dashboard button.

## IP enrichment

Seven providers:

| Provider | Key |
| --- | --- |
| AbuseIPDB | required |
| VirusTotal | required |
| GreyNoise | optional (community endpoint works keyless) |
| Shodan | none (uses the keyless InternetDB endpoint) |
| AlienVault OTX | required |
| IPQualityScore | required |
| IPinfo | required |

- Private and reserved addresses are rejected before any lookup (SSRF defense).
- Providers are queried in parallel, 6s timeout each, results in a stable order.
- Successful results are cached for 24 hours. Unconfigured or failed results are not cached, so adding a key takes effect immediately.
- Keys live in Settings (database) or `SHARDLURE_*` environment variables; see [Configuration](Configuration).

## Payload hash lookup (VirusTotal)

Separate from the VirusTotal IP provider, and shaped around the free tier's ~4 requests/minute:

- **On demand only.** There is no background sweep. `/api/intel/payload/vt` spends quota; `/api/intel/payloads/vt/cached` reads the cache only and is safe for list views.
- **Only the SHA-256 is sent.** The file is never uploaded.
- Found verdicts are cached for 30 days, not-found for 7 days. Errors and rate limits are never cached; a stale cached verdict is returned instead.
- "Not found" means VirusTotal has no record, not that the file is safe.

## STIX export

The Blue Team IOC export panel and `GET /api/ioc/stix` emit STIX 2.1 with deterministic UUIDv5 IDs, so repeated exports are byte-stable and diff cleanly. `/api/ioc/list` and `/api/ioc/csv` give the same indicators in other forms. Review exports before passing them on.

## One abuse.ch key for three services

abuse.ch issues one Auth-Key per account, covering MalwareBazaar, URLhaus and ThreatFox. ShardLure resolves it through a single path: the Settings **MalwareBazaar** key, then `SHARDLURE_BAZAAR_KEY`, then `intel.bazaar.api_key` in config. There is deliberately no separate URLhaus or ThreatFox key setting.

CLI commands read the same database keystore as the dashboard, so a key saved in Settings works from the CLI too, as long as the CLI opens the same config and database (see [Configuration](Configuration)).

## The Vet gates

Each destination has a single `Vet` function called by both the CLI and the dashboard; submit endpoints re-run it server-side. Hard rejects always win over accept signals. Freshness options can only tighten the default window, never widen it. Submitted items carry no host or session identifiers. Submission ledgers are never purged, which prevents re-submission; include them in backups.

| Destination | What leaves the host | Key rules |
| --- | --- | --- |
| MalwareBazaar | Payload file and metadata | Confirmed malware, or fetched during an attacker session; at least 64 bytes; at most 10 days since first observation; no TTY transcripts, no SSH keys; upload cap 32 MiB by default |
| URLhaus | Malware-distribution URL | Real `http(s)` URL; our own `quarantine_fetch` succeeded with a payload of at least 64 bytes; public IP or hostname; no shorteners; fetched within `active_days` (default 3) |
| ThreatFox | URL, host (`ip:port` or domain) and SHA-256 IOCs | The URLhaus rules, plus the payload family must map to a real Malpedia label |
| AbuseIPDB | IP, categories, comment | See below |

### MalwareBazaar

Shareability is judged across all rows for a hash, not just the newest. Family attribution is precision-first: if the classifier is not sure, it gives no family rather than a guess.

### ThreatFox

Only these families are submittable:

| ShardLure family | Malpedia label |
| --- | --- |
| `mirai` | `elf.mirai` |
| `gafgyt` | `elf.bashlite` |
| `redtail` | `elf.redtail` |
| `xmrig` | `elf.xmrig` |

Anything else, or an unidentified family, is rejected. Results are recorded per IOC; a partially successful batch keeps its successes and a failed IOC retries on the next run.

### AbuseIPDB reporting

Reporting is enabled separately from the enrichment key (Settings, or `intel.abuseipdb.report_enabled`). All of these must hold:

- Public, non-admin IP.
- Last seen within **7 days** (tightenable to 1-6). An IP with no timestamp is rejected. Recency is the reported IP's own last observation, not its HASSH cluster's.
- Brute-force playbook: the label ends in `_spray` or `_enum`. Scanner labels such as `handshake_scan` and `scanner_tool` are never reported.
- `ProbeScore` at or above the floor (default 60).
- At least 20 events across at least 3 usernames.
- Not reported inside the re-report window (default 24 hours).

## Safe workflow

Always dry-run first.

```bash
shardlure share bazaar    --dry-run --limit 10
shardlure share urlhaus   --dry-run --limit 10
shardlure share threatfox --dry-run --limit 10
shardlure report abuseipdb --dry-run --limit 10
```

1. Configure the key. Confirm the CLI resolves the same config and database as the service (use `-config` if unsure).
2. Run with `--dry-run` and read each candidate's accept or reject reason.
3. Check evidence, family and freshness; review any comment or tags for disclosures.
4. Remove `--dry-run` only when you mean to submit. `--limit N` caps actual submissions after the gate and dedup.
5. Check the result with `--status` and the dashboard ledger.
6. On failure, fix the cause (auth, eligibility, network, provider). Do not blindly retry or delete ledger rows.

The dashboard's sharing panels apply the same gates, refuse overlapping batch runs, and throttle MalwareBazaar uploads server-side. File bytes and URLs can still contain identifying information: review what you share.
