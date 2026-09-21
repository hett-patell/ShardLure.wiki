# Dashboard and investigations

ShardLure has two web views of the same database:

| View | Address | Main use |
| --- | --- | --- |
| Globe | `/` | Ambient monitoring: recent activity, summary counts, geography, fingerprint coverage, and Cowrie status |
| Analyst console | `/intel` | Investigating actors, sessions, commands, payloads, forwarding attempts, and intelligence |

Use the actual private listener address established during [Installation](Installation). A token-authenticated browser session is described in [Security](Security).

## A practical investigation workflow

1. Check the last-event time and Cowrie status before interpreting a quiet chart as an absence of attacks.
2. Select a time window in the analyst console. Distinguish lifetime counts from windowed rates and activity.
3. Search for an IP, actor ID, session ID, command fragment, or payload hash with the command palette.
4. Open an actor and inspect its associated IPs, usernames, playbook, and recent sessions.
5. Examine commands and captured session evidence. Forwarding attempts indicate requested destinations, not proof that a target was successfully reached.
6. Inspect payload provenance, hash, capture status, and available classification. Treat file content as hostile.
7. Use enrichment or hash lookups deliberately; they may contact external services.
8. Review the relevant sharing panel's eligibility decision before submitting anything.

## Interpret the numbers correctly

- **Actors are clusters**, not a count of unique people. Cowrie's HASSH-based grouping and journal's IP-based grouping are different identity models.
- **Fingerprint coverage is event-weighted Cowrie coverage.** Journal events cannot contain a Cowrie HASSH fingerprint; incomplete handshakes may fall back to an IP identity.
- **Confidence is an evidence tier**, not a calibrated probability. A `ProbeScore` is also not proof of ownership or malicious intent by a named individual.
- **Cowrie uptime and ingestion freshness are different signals.** A process can be running while its logs are unreadable or ingestion is stalled.
- **A capture and an eligible submission are different objects.** TTY recordings, SSH keys, stale fetches, empty files, and unresolved malware families may be intentionally excluded from sharing.
- **Large-window analytics are capped.** The implementation limits certain event-backed views to the newest 200,000 events and reports the true total through `X-ShardLure-Window-Truncated: returned/total`. A truncated view is not exhaustive.

## Appearance and accessibility

The documented snapshot includes Signal, Meridian, and Sprite themes. Signal supports light/dark mode. Theme settings persist through the application's settings store; the comfortable/compact density preference is local to the browser.

The dashboards poll their APIs and pause periodic polling while the tab is hidden. They do not use a WebSocket event feed. Assets and fonts are bundled with the application; provider lookups and optional geolocation are separate outbound activity.

## Useful read-only endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /api/settings/status` | Uptime, last event, counts, and provider armed-state |
| `GET /api/dashboard` | Globe dashboard data |
| `GET /api/intel?window=24h` | Analyst overview |
| `GET /api/intel/sessions?window=24h` | Recent sessions |
| `GET /api/intel/payloads?window=24h` | Aggregated payload inventory |
| `GET /api/capture` | Capture information |
| `GET /api/intel/urlhaus` | URLhaus candidates, eligibility, and submission history |
| `GET /api/intel/threatfox` | ThreatFox eligibility and history |
| `GET /api/intel/payloads/vt/cached` | Cached VirusTotal verdicts without a live lookup |

Example for a loopback listener, with a token already loaded securely into the environment:

```bash
curl --fail-with-body -sS \
  -H "Authorization: Bearer $SHARDLURE_DASH_TOKEN" \
  'http://127.0.0.1:8080/api/settings/status'
```

Do not put API tokens in query strings. Inspect exports before sharing them; usernames, commands, sessions, and payloads can contain sensitive data.

Sources: [routes and dashboard](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/web/server.go), [analyst API](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/web/api_intel.go), [bounded event reads](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/store/events_window.go).
