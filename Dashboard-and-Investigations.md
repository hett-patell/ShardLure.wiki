# Dashboard and investigations

ShardLure serves two web dashboards and a terminal UI over the same SQLite database. Start the web server with `shardlure live` (ingest + dashboard) or `shardlure web` (dashboard over a static database); see [Command-Line Reference](Command-Line-Reference).

| View | Route | Use |
| --- | --- | --- |
| Globe | `/` (`index.html`) | Ambient monitoring: live feed, summary counts, source IPs, attack arcs, Cowrie status and sensor activity |
| Analyst console | `/intel` (`intel.html`) | Investigation and sharing; the Research tab requires a research-enabled build |
| TUI | `shardlure dashboard` | Forensic terminal view of actors, events and actor detail |

## Analyst console tabs

- **Overview:** sensor activity, attack geography, top credentials, brute-force radar, 72h activity heatmap by event kind, event-kind / playbook / intent / source distributions, threat actors, recent commands, live payload capture, live attack timeline.
- **Blue Team:** MITRE ATT&CK coverage, Cowrie session play-by-play, IOC export (list, CSV, STIX 2.1), suggested AbuseIPDB reports, URLhaus URL sharing, ThreatFox IOC sharing, threat-intel enrichment.
- **Red Team:** TTP harvesting, payload library, credential wordlists, infrastructure pivoting graph, proxy targets (forwarding attempts), attack replay/synthesis, obfuscation analysis, pending uploads, MalwareBazaar sharing.
- **Research** (research-enabled builds): [collector coverage, session outcomes, behavior changes, authentication waves, SSH key roles, decoy files and sensor comparison](Research-and-Measurement).
- **Settings:** appearance, live status, provider API keys, AbuseIPDB reporting, MalwareBazaar sharing, URLhaus sharing, AbuseIPDB report history, geolocation, dashboard token. Saved values go to the database keystore and take effect without a restart.

Every sharing panel shows the server-side `Vet` decision for each candidate, including the rejection reason, and the submit endpoints re-run the gate. See [Threat Intelligence](Threat-Intelligence).

## Investigation workflow

1. Check the last-event time and Cowrie status before reading a quiet chart as "no attacks".
2. Pick a time window. Distinguish lifetime counts from windowed activity.
3. Search for an IP, actor ID, session ID, command fragment or payload hash with the search palette.
4. Open an actor: associated IPs, usernames, playbook, `ProbeScore`, recent sessions.
5. Replay sessions and read commands. Forwarding attempts show requested destinations, not proof a target was reached.
6. Inspect payload provenance, hash, capture status and family attribution. Treat file content as hostile; never execute it.
7. Enrichment and VirusTotal lookups contact external services and may spend quota; use them deliberately.
8. Read the sharing panel's decision before submitting anything, and prefer a CLI `--dry-run` first.

## Reading the numbers

- **Actors are clusters.** Cowrie actors group by HASSH fingerprint (`cowrie:<hassh>`), journald actors by IP (`journal:<ip>`). Admin IPs are excluded.
- **HASSH coverage** is an event-weighted lifetime Cowrie ratio, cached for 5 minutes.
- **Confidence** is a fixed evidence tier, not a probability. `ProbeScore` is not attribution to a person.
- **Cowrie running is not ingest healthy.** Check freshness separately; `/readyz` reports worker state.
- **A capture is not a shareable sample.** TTY recordings, SSH keys, stale or tiny files and unresolved families are intentionally excluded from some destinations.
- **Large windows are capped** at the newest 200,000 events. When the cap applies, the response carries `X-ShardLure-Window-Truncated: returned/total`.
- Summary values refresh on different tiers (10s live counts, 1 minute distributions, 5 minute lifetime aggregates), so panels can briefly disagree.

## Authentication

With `SHARDLURE_DASH_TOKEN` set (Settings or environment; the database value wins):

- `/api/*` accepts the token only in a header: `Authorization: Bearer <token>` or `X-ShardLure-Token`. A `?token=` query is never accepted on API routes.
- The two page routes, `/` and `/intel`, also accept `?token=` once as a bootstrap. A valid token sets an HttpOnly, `SameSite=Strict` session cookie (`shardlure_session`) and redirects (302) to the same path with the token removed. The redirect target is always a same-origin path.
- The session cookie then authenticates page loads and API calls from the browser. Cookie-authenticated writes must pass a same-origin check; cross-site cookie requests are refused.
- Static JS/CSS, fonts and brand assets are served unauthenticated; they carry no telemetry.

Without a token, the dashboard is open to anyone who can reach the listener, which is why startup refuses public or wildcard binds in that mode. Details are in [Security](Security).

```bash
curl --fail-with-body -sS \
  -H "Authorization: Bearer $SHARDLURE_DASH_TOKEN" \
  'http://127.0.0.1:8080/api/settings/status'
```

## Appearance

- Exactly three themes: `signal` (default, with a dark/light mode), `meridian` and `sprite`. Any other value is rejected on save.
- The theme is stored in the keystore (`ui.theme`, plus `ui.mode` for Signal), so it follows the deployment; open tabs sync through `BroadcastChannel`.
- **Density** (comfortable by default, or compact) is a per-browser preference kept in `localStorage` only.
- Both dashboards have a phone layout at 760px and below, and meet keyboard/contrast checks pinned by tests.
- Polling pauses while a tab is hidden. There is no WebSocket feed. All assets, including the globe engine and fonts, are embedded; the CSP allows only `'self'`.

## Useful read-only endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /api/settings/status` | Uptime, last event, counts, provider armed state |
| `GET /api/dashboard` | Globe dashboard data |
| `GET /api/intel?window=24h` | Analyst overview |
| `GET /api/intel/sessions?window=24h` | Recent sessions |
| `GET /api/intel/payloads?window=24h` | Aggregated payload inventory |
| `GET /api/actor` | Actor detail |
| `GET /api/ioc/stix` | STIX 2.1 bundle (also `/api/ioc/list`, `/api/ioc/csv`) |
| `GET /api/intel/urlhaus`, `GET /api/intel/threatfox` | Candidates, gate decisions and submission history |
| `GET /api/intel/payloads/vt/cached` | Cached VirusTotal verdicts, no live lookup |

Read endpoints accept only GET/HEAD and answer anything else with `405` plus an `Allow` header. Inspect exports before sharing: usernames, passwords, commands and payloads can be sensitive.

## Terminal UI

```bash
shardlure dashboard
```

A bubbletea TUI with an actor table, event view and actor detail. Keys: `up`/`down` or `k`/`j` to move, `r` to refresh, `q` or `Ctrl+C` to quit.
