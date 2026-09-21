# Configuration

ShardLure separates startup configuration in YAML from settings stored in SQLite and read live by the web process.

## Which configuration file is used?

For the Go CLI, selection is:

1. `-config PATH`, placed **before** the subcommand.
2. `SHARDLURE_CONFIG` in the process environment.
3. The invoking user's `~/.local/share/shardlure/shardlure.yaml`, when readable.
4. `/etc/shardlure/shardlure.yaml`, then `/var/lib/shardlure/shardlure.yaml`, when readable.
5. Built-in defaults when no file is available.

An absent explicit file also falls back to defaults in this snapshot. Verify the intended file exists and is readable: a typo must not make an empty database look like missing collection data.

```bash
sudo test -r /var/lib/shardlure/shardlure.yaml
sudo shardlure -config /var/lib/shardlure/shardlure.yaml status
sudo systemctl cat shardlure-live.service
```

The database path is `data_dir/shardlure.db`. A user configuration can take precedence over a system install, so pass the path explicitly during maintenance.

## A starting configuration

This example deliberately disables attacker-URL fetching and outbound HTTP geolocation. Adjust it for your deployment; it is not a complete list of supported options.

```yaml
data_dir: /var/lib/shardlure
admin_ips:
  - 127.0.0.1
  - "::1"
  # Add your actual management IPs or CIDRs.
ssh:
  admin_port: 2222
  honeypot_port: 22
dashboard:
  port: 8080
  home_lat: 0
  home_lon: 0
  home_city: "Set your preferred map origin"
  home_country: ""
  home_cc: ""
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
  enabled: false
  insecure_http: false
  # mmdb: /var/lib/shardlure/GeoLite2-City.mmdb
```

Changing `ssh.*` in YAML alone does not move an existing sshd or Cowrie listener. The systemd `ExecStart` address can override the YAML dashboard port. Inspect running services rather than inferring network behavior from YAML alone.

Set both Cowrie paths explicitly when changing `data_dir`; do not assume every built-in path is recomputed from the new directory.

## Important defaults and effects

| Setting | Code default | Effect |
| --- | --- | --- |
| `retention_days` | 90 | Live mode purges at startup and every 24 hours; `0` disables purging |
| `capture.enabled` | `true` | Enables the capture runner |
| `capture.quarantine_fetch` | `true` | Allows fetching attacker-supplied URLs; review isolation and egress first |
| `capture.max_bytes` | 52,428,800 | Default per-capture cap, 50 MiB |
| `capture.timeout_sec` | 45 | Default fetch timeout |
| `geoip.enabled` | `false` | Controls external HTTP geolocation, not local MMDB lookups |
| `geoip.insecure_http` | `false` | Separate permission for plaintext HTTP geolocation |
| `intel.abuseipdb.report_enabled` | `false` | Reporting is opt-in; enrichment is separate |

The checked-in example YAML can differ from code defaults—for example, it enables HTTP geolocation. Read an example before copying it.

## Live settings and secrets

For supported settings, resolution is **SQLite setting → environment fallback → configuration/default**. A saved dashboard key takes precedence over a changed environment variable. Clearing a saved key can expose its environment fallback again.

The Settings panel stores provider credentials and supported appearance/sharing controls in `app_settings`. Edits through the running dashboard update that process without restarting. YAML, environment-file changes, and the MMDB path generally require a restart. Do not edit the database directly to change settings: other processes may retain already-loaded values.

| Environment setting | Purpose |
| --- | --- |
| `SHARDLURE_CONFIG` | Explicit YAML path |
| `SHARDLURE_DASH_TOKEN` | Dashboard/API authentication |
| `SHARDLURE_BAZAAR_KEY` | Shared abuse.ch key for MalwareBazaar, URLhaus, and ThreatFox |
| `SHARDLURE_ABUSEIPDB_KEY` | AbuseIPDB enrichment/reporting |
| `SHARDLURE_VT_KEY` | VirusTotal IP and on-demand payload-hash lookup |
| `SHARDLURE_GREYNOISE_KEY` | Optional GreyNoise key |
| `SHARDLURE_OTX_KEY` | AlienVault OTX |
| `SHARDLURE_IPQS_KEY` | IPQualityScore |
| `SHARDLURE_IPINFO_KEY` | IPinfo |
| `SHARDLURE_GEO_MMDB` | Startup override for the local MMDB path |
| `SHARDLURE_GEO_HTTP` | External geolocation opt-in |
| `SHARDLURE_GEO_INSECURE_HTTP` | Plaintext geolocation opt-in |
| `SHARDLURE_IPAPI_KEY` | HTTPS ip-api provider key |

Use the shared abuse.ch key rather than inventing separate URLhaus or ThreatFox settings. A legacy `intel.urlhaus.api_key` field exists in the config structure, but the documented shared key should be set through `SHARDLURE_BAZAAR_KEY`, the MalwareBazaar Settings entry, or `intel.bazaar.api_key`.

Never put secrets in public issues, Wiki pages, screenshots, or shell transcripts. Protect config/environment files and database backups. See [Security](Security).

Sources: [config parsing/defaults](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/config/config.go), [keystore](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/settings/keystore.go), [example YAML](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/shardlure.yaml.example).
