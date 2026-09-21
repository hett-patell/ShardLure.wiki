# Threat intelligence

Keep inbound enrichment separate from outbound reporting. Looking up an IP does not mean you have reported it, and capturing a file does not mean it has been uploaded anywhere.

## Inbound enrichment

The IP lookup layer supports AbuseIPDB, VirusTotal, GreyNoise, Shodan, AlienVault OTX, IPQualityScore, and IPinfo. The Shodan and GreyNoise integrations can operate keylessly; provider availability and quotas are external dependencies.

Successful IP enrichment is cached for 24 hours. Private/reserved addresses are rejected before lookup. Provider-specific credentials belong in Settings or the supported environment settings; see [Configuration](Configuration).

Payload VirusTotal lookup is a separate workflow:

- It transmits a SHA-256 hash, not the captured file.
- A list of cached verdicts does not trigger live lookups.
- Explicit checks can consume API quota; the integration is designed for deliberate, on-demand use.
- Found results are cached for 30 days, not-found results for 7 days. Errors and throttling are not cached as successful verdicts.
- A missing hash in VirusTotal means it was not found there, not that the file is safe.

## One abuse.ch key, three destinations

The application resolves one shared abuse.ch Auth-Key for MalwareBazaar, URLhaus, and ThreatFox. Configure the MalwareBazaar entry in Settings, `SHARDLURE_BAZAAR_KEY`, or `intel.bazaar.api_key`. Do not create separate competing keys for each panel.

Each destination uses a shared server-side `Vet` function for both CLI and dashboard paths. These are **ShardLure's implemented safeguards**; the provider may apply additional policies, permissions, or availability constraints.

| Destination | What leaves the host | Main ShardLure eligibility checks |
| --- | --- | --- |
| MalwareBazaar | Payload file plus submission metadata | Accepted capture provenance/classification, at least 64 bytes, freshness no older than 10 days, configured size cap; no TTY transcripts or SSH keys |
| URLhaus | Malware-delivery URL and tags | A public HTTP(S) URL, a successful first-hand quarantine fetch, hash and minimum payload size, recent successful fetch within at most 3 days; no shorteners or pseudo-URLs |
| ThreatFox | URL, host indicator, and SHA-256 IOCs | URLhaus-like evidence requirements plus a recognized, explicit Malpedia family mapping |
| AbuseIPDB | Offending IP, categories, and report comment | Public non-admin IP, brute-force playbook, evidence/probe thresholds, recent activity for the reported IP, and re-report deduplication |

Freshness options may tighten hard ceilings, not widen them. Touching an artifact or seeing its URL again must not turn an old successful fetch into fresh proof that the URL is serving malware.

### MalwareBazaar

The default upload cap is 32 MiB, separate from the capture cap. A sample can be stored locally and still be too large, too old, or inappropriate to share. Eligibility is evaluated across applicable evidence for a payload hash rather than just the newest row bearing that hash.

### URLhaus

The bulk submission client uses `https://urlhaus.abuse.ch/api/` with an `Auth-Key` header. That is not the lookup API and not ShardLure's own `/api/intel/urlhaus/submit` route.

A raw URL observed in an attack command is insufficient: the application needs qualifying first-hand fetch evidence. A skipped or ineligible row is a policy decision, not necessarily a submission failure. See [Troubleshooting](Troubleshooting) for the “some submissions failed” message.

### ThreatFox

The baseline explicitly maps `mirai → elf.mirai`, `gafgyt → elf.bashlite`, `redtail → elf.redtail`, and `xmrig → elf.xmrig`. Other or unresolved families are not guessed. A file can qualify for another destination yet remain ineligible for ThreatFox.

Submission progress is recorded per IOC. A partially successful batch can report an error while retaining earlier durable successes; do not erase the ledger to make a counter look clean.

### AbuseIPDB

Reporting must be enabled separately from the enrichment key. The default probe floor is 60, the evidence floor is 20 events across at least 3 usernames, and the default re-report window is 24 hours. The gate requires a brute-force playbook and activity no older than 7 days. Recency belongs to the reported IP, not merely another IP in its HASSH cluster.

## Safe operator workflow

1. Configure the provider, keeping API keys private.
2. Confirm the CLI uses the same configuration/database as the dashboard.
3. Run `--dry-run` and read per-candidate rejection reasons.
4. Inspect evidence, family attribution, and freshness; review any operator-supplied comment/tags for disclosures.
5. Intentionally remove `--dry-run` only when you want an external submission.
6. Check `--status` and the dashboard ledger afterwards.
7. On failure, inspect sanitized errors and fix authentication, eligibility, network, or provider issues. Do not repeatedly retry blindly or delete dedup records.

```bash
shardlure -config /path/to/shardlure.yaml share urlhaus --dry-run --limit 10
shardlure -config /path/to/shardlure.yaml share urlhaus --status
```

The standard live daemon does not automatically publish outbound intelligence on a timer. Capture and retrying quarantine fetches are separate from reporting.

Submission ledgers are intentionally retained independently of telemetry retention to prevent repeat submissions. Include them in backups. Fields intentionally omit internal host/session identifiers, but file bytes and URLs can themselves contain identifying information: review what you share.

Sources: [intel packages and vetting gates](https://github.com/hett-patell/ShardLure/tree/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/intel), [sharing CLI](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/cmd/shardlure/share.go), [URLhaus client](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/intel/urlhaus/client.go).
