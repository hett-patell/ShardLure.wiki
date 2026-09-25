# Configuration

ShardLure reads startup configuration from one YAML file. Provider keys and a few policy and appearance knobs can also be saved from the dashboard **Settings** panel. Those saved values are stored in SQLite and read live.

## Which configuration file is used?

1. `-config PATH`, placed **before** the subcommand (`shardlure -config /x.yaml status`).
2. `SHARDLURE_CONFIG` in the environment. The systemd units set this.
3. The invoking user's `~/.local/share/shardlure/shardlure.yaml`, if it is a readable regular file.
4. `/etc/shardlure/shardlure.yaml`, then `/var/lib/shardlure/shardlure.yaml`, if readable. An unreadable candidate is skipped, not fatal.
5. Built-in defaults.

Two things to watch for:

- **A missing file is not an error.** A mistyped `-config` path, or a path the account can't see, silently runs with the defaults. `data_dir` then becomes `~/.local/share/shardlure`, and the command opens (and creates) an empty database there. If the CLI shows zero events while the dashboard has history, check this first.
- **`backup create` is the exception.** It requires the resolved file to exist, and fails with `backup: invalid or missing configuration` otherwise.

On a host installed by v2.8.0, run the CLI as the service account with an explicit path. Hosts upgraded from v2.7.x run the service as root, so there plain `sudo shardlure ...` is correct (`systemctl show -p User --value shardlure-live` prints nothing for root).

For example:

```bash
sudo -u shardlure shardlure -config /var/lib/shardlure/shardlure.yaml status
sudo systemctl cat shardlure-live.service     # confirm SHARDLURE_CONFIG and ExecStart
```

The database is always `data_dir/shardlure.db`. It must be owned by the account that opens it (see [Troubleshooting](Troubleshooting#unsafe-database-path-or-database-ownership-mismatch)).

## Example

This is a conservative starting point: no HTTP geolocation, local MMDB, attacker-URL fetching off. See `shardlure.yaml.example` in the repository for the fully commented version.

```yaml
data_dir: /var/lib/shardlure
admin_ips:              # IPs or CIDRs excluded from clustering (your own)
  - 127.0.0.1
  - 100.64.0.0/10       # e.g. your tailnet
ssh:
  admin_port: 2222
  honeypot_port: 22
dashboard:
  port: 8080
  home_lat: 0
  home_lon: 0
  home_city: ""
  home_country: ""
  home_cc: ""
  # public_origin: https://shardlure.example.internal
  # trusted_proxies: [127.0.0.1]
journal:
  unit: ssh
cowrie:
  home: /var/lib/shardlure/cowrie
  json_log: /var/lib/shardlure/cowrie/var/log/cowrie/cowrie.json
  unit: cowrie
retention_days: 90
capture:
  enabled: true
  evidence_dir: /var/lib/shardlure/evidence
  quarantine_fetch: false
  max_bytes: 52428800
  timeout_sec: 45
geoip:
  mmdb: /var/lib/shardlure/GeoLite2-City.mmdb
  enabled: false
  insecure_http: false
observability:
  min_free_bytes: 268435456
```

Invalid values fail at load time: negative ports or ports above 65535, a negative `retention_days`, a negative `capture.*` size or timeout, `freshness_days` outside 0–10, `min_probe_score` outside 0–100, a negative `rewindow_hours`, a negative `min_free_bytes`, or a malformed proxy pair. Unknown keys are silently ignored, so check spelling. An `admin_ips` entry that is neither an IP nor a CIDR is ignored with a warning.

## Keys and defaults

The defaults below are the code defaults, from `config.Default()`. The installers write their own file, and it differs in places. For example, both installers enable `quarantine_fetch` and HTTP geolocation.

| Key | Default | Meaning |
| --- | --- | --- |
| `data_dir` | `~/.local/share/shardlure` (`/var/lib/shardlure` without a HOME) | Database, evidence and Cowrie tree. Installers use `/var/lib/shardlure`. |
| `admin_ips` | `[]` | Your own IPs/CIDRs. Excluded from actor clustering. |
| `ssh.admin_port` / `ssh.honeypot_port` | 2222 / 22 | Informational only. Changing them does not move sshd or Cowrie. |
| `dashboard.port` | 8080 | Default listen port for `live` when no address is given (it binds `:PORT`). `web` ignores it and defaults to `127.0.0.1:8080`. |
| `dashboard.home_lat/lon/city/country/cc` | Mumbai, IN | Globe origin. YAML only. |
| `dashboard.public_origin` + `dashboard.trusted_proxies` | unset | Reverse-proxy support (see below). |
| `journal.unit` | `ssh` | sshd unit whose journal is tailed. |
| `cowrie.home` | `<default data_dir>/cowrie` | Cowrie checkout. Downloads and TTY logs are read from `var/lib/cowrie/` under it. |
| `cowrie.json_log` | `<default data_dir>/cowrie/var/log/cowrie/cowrie.json` | The only data contract with Cowrie. |
| `cowrie.unit` | `cowrie` | Read only, for the uptime readout. `""` disables the readout. |
| `retention_days` | 90 | `0` keeps everything forever. See [Operations and backups](Operations-and-Backups#retention). |
| `capture.enabled` | `true` | Archive Cowrie downloads and TTY logs into the evidence store. |
| `capture.evidence_dir` | `data_dir/evidence` | Evidence root. It is also the only place retention may delete evidence files. |
| `capture.quarantine_fetch` | `true` | Fetch URLs seen in attacker commands (SSRF-hardened, never executed). Review egress first. |
| `capture.max_bytes` | 52428800 (50 MiB) | Per-fetch size cap. |
| `capture.timeout_sec` | 45 | Per-fetch timeout. |
| `geoip.mmdb` | unset | Local GeoLite2/GeoIP2 City database. Tier 1, zero egress. `SHARDLURE_GEO_MMDB` overrides it. Read once at startup. |
| `geoip.enabled` | `false` | Allows the ip-api.com HTTP tier. |
| `geoip.insecure_http` | `false` | Allows that tier over plaintext HTTP. Without it, HTTP geo needs `SHARDLURE_IPAPI_KEY` (HTTPS). |
| `observability.min_free_bytes` | 268435456 (256 MiB) | `/readyz` reports `low_space` below this free space on the data volume. `0` disables only this check. |
| `intel.bazaar.api_key` | `""` | Shared abuse.ch Auth-Key (lowest precedence, see below). |
| `intel.bazaar.endpoint` / `tags` / `max_bytes` / `freshness_days` | abuse.ch API / `[shardlure, honeypot]` / 32 MiB / 10 | `freshness_days` is 0–10, and it can only tighten the 10-day policy. |
| `intel.urlhaus.endpoint` / `tags` / `active_days` / `anonymous` | abuse.ch API / `[shardlure, honeypot]` / 3 / `false` | `active_days` can only tighten (1–3). ThreatFox uses the same `active_days` default. |
| `intel.urlhaus.api_key` | `""` | Legacy. Leave it empty. Only the CLI `share urlhaus` reads it; the dashboard always uses the shared key. The same goes for the CLI-only `SHARDLURE_URLHAUS_KEY` and `SHARDLURE_THREATFOX_KEY` variables. |
| `intel.abuseipdb.report_enabled` | `false` | Opt-in for outbound reports. Enrichment lookups are unaffected. |
| `intel.abuseipdb.categories` / `min_probe_score` / `rewindow_hours` / `comment` | `[18, 22]` / 60 / 24 / `""` | Reporting policy defaults. The API key is never a YAML field. |

There is no ThreatFox section. It uses the shared abuse.ch key and the URLhaus `active_days`.

Set both Cowrie paths explicitly whenever `data_dir` is not the default. The Cowrie defaults are computed from the *default* data directory, not from the `data_dir` you set. `capture.evidence_dir` is the only path that follows your `data_dir`.

## Reverse proxy

```yaml
dashboard:
  public_origin: https://shardlure.example.internal
  trusted_proxies:
    - 127.0.0.1
```

- Set both keys or neither.
- `public_origin` is an `http(s)://host[:port]` origin with no path.
- `trusted_proxies` takes up to 256 addresses or CIDR prefixes. `/0` is rejected.
- A request counts as proxied only when its direct TCP peer is listed and its `Host` matches the origin. `X-Forwarded-*` never grants trust.
- A proxy also needs `SHARDLURE_DASH_TOKEN`. Without a token, requests forwarded by the proxy are refused with 403, including `/healthz`, `/readyz` and `/metrics`.

## Live settings (Settings panel)

Precedence for keystore settings:

- `SHARDLURE_*` keys: **database value, then environment variable, then the YAML value where one exists**.
- Other knobs (`abuseipdb.*`, `bazaar.*`, `urlhaus.*`, `ui.*`): **database value, then the YAML value or default**.

A value saved in the dashboard takes effect without a restart, and it wins over a changed environment variable. Clearing it in Settings uncovers the fallback again. The CLI (`share`, `report`) resolves settings the same way. That way, a key saved only in the dashboard still works from the shell.

| In the Settings panel (stored in `app_settings`) | YAML / environment only (restart to change) |
| --- | --- |
| Provider keys: AbuseIPDB, VirusTotal, GreyNoise, OTX, IPQualityScore, IPinfo, MalwareBazaar (shared abuse.ch key), ip-api | `data_dir`, `admin_ips`, `ssh.*`, `journal.*`, `cowrie.*` |
| AbuseIPDB reporting: enabled, min probe, re-report window, categories, comment | `capture.*`, `retention_days`, `observability.*` |
| MalwareBazaar: endpoint, tags, max size, freshness | `dashboard.port`, `home_*`, `public_origin`, `trusted_proxies` |
| URLhaus: endpoint, tags, active days, anonymous | `geoip.mmdb` / `SHARDLURE_GEO_MMDB` |
| Geo HTTP enabled, allow insecure geo HTTP | |
| UI theme and light/dark mode; dashboard auth token | |

Don't edit `app_settings` by hand. A running process keeps the values it has already loaded.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `SHARDLURE_CONFIG` | YAML path |
| `SHARDLURE_DASH_TOKEN` | Dashboard/API token (a value saved in Settings wins) |
| `SHARDLURE_BAZAAR_KEY` (alias `SHARDLURE_BAZAAR_API_KEY`) | Shared abuse.ch key: MalwareBazaar, URLhaus, ThreatFox |
| `SHARDLURE_ABUSEIPDB_KEY` | AbuseIPDB enrichment and reporting |
| `SHARDLURE_VT_KEY` | VirusTotal IP enrichment and on-demand payload-hash lookup |
| `SHARDLURE_GREYNOISE_KEY` | Optional. GreyNoise also works keyless. |
| `SHARDLURE_OTX_KEY`, `SHARDLURE_IPQS_KEY`, `SHARDLURE_IPINFO_KEY` | Other enrichment providers |
| `SHARDLURE_IPAPI_KEY` | ip-api Pro over HTTPS |
| `SHARDLURE_GEO_HTTP` | `1` enables the HTTP geo tier, `0` disables it. Enabling still needs an ip-api key or insecure permission. |
| `SHARDLURE_GEO_INSECURE_HTTP` | `1` allows plaintext ip-api |
| `SHARDLURE_GEO_MMDB` | Overrides `geoip.mmdb` (startup only) |

Put secrets in a systemd drop-in (`sudo systemctl edit shardlure-live`) or in Settings. Don't edit the installer-written unit: installers refuse to touch a unit that was changed by hand. Never paste keys into issues, Wiki pages or screenshots. See [Security](Security).
