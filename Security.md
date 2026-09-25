# Security

Run the honeypot only on infrastructure you administer and are authorized to operate. Treat everything attackers send (credentials, commands, URLs, TTY recordings, uploaded files) as hostile, untrusted evidence.

## Three access surfaces

- **Honeypot SSH:** the deliberately exposed Cowrie listener.
- **Administrative SSH:** your real management access. Keep it key-only and verify port changes from a second terminal. See [Installation](Installation).
- **Dashboard/API:** sensitive operational access. Keep it on loopback or Tailscale.

A dashboard token is not transport encryption, and a different SSH port is not a security boundary. Do not run the honeypot on a host that holds production secrets.

## Dashboard exposure

- Set `SHARDLURE_DASH_TOKEN` (Settings or environment; the database value wins). Comparison is constant-time.
- Without a token, **startup refuses to bind** a public routable address, and also refuses a wildcard or unresolved address (`:8080`, `0.0.0.0`). Bind an explicit loopback or private address, or use `--tailscale`, which binds the host's `tailscale0` IPv4 address (100.64.0.0/10) and fails if there is none.
- Without a token, anyone who can reach the listener can use the dashboard and API, including the credential wordlist export. Treat token-less mode as "local or tailnet only".
- `/api/*` takes the token only in a header (`Authorization: Bearer ...` or `X-ShardLure-Token`), or the browser session cookie. Query tokens are never accepted on API or operational routes.
- The page routes `/` and `/intel` accept `?token=` once: it sets an HttpOnly, `SameSite=Strict` session cookie (Secure when the request arrived over TLS) and redirects to the same path without the token. The redirect keeps only path and query and never leaves the origin, so an absolute-form request target or a `//` or `/\` path cannot send the browser off-site. The first request can still be logged by proxies or tooling, so prefer typing the token into Settings over sharing tokenized links.
- Cookie-authenticated writes must be same-origin; cross-site cookie requests are refused.
- Responses carry `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer` and a `'self'`-only CSP.

## Debug and operational endpoints

- `/debug/pprof/*` and `/debug/runtime`, and the ops endpoints `/healthz`, `/readyz`, `/metrics`, require either the dashboard token or, in token-less mode, a **loopback TCP peer**. A tailnet or LAN connection alone is not enough.
- A trusted reverse proxy never counts as loopback for these routes.

## Reverse proxies

- Proxy trust requires both `dashboard.public_origin` and `dashboard.trusted_proxies`; setting only one is a configuration error.
- For a request from a trusted proxy, the `Host` must match `public_origin`. Forwarded headers (`X-Forwarded-*`, `Forwarded`) are never consulted and never grant trust.
- **A trusted proxy never gets token-less access.** Open mode means "the caller is on this host", and a proxy connects on behalf of remote clients, so pages, APIs and ops endpoints answer `403` through a proxy until a token is set.

## Capture and outbound fetches

- The quarantine fetcher (`SafeFetcher`) re-resolves DNS and validates the actual IP **at dial time**, closing the resolve-then-connect (DNS rebinding) gap. Private, reserved and admin addresses are refused.
- Downloads are size-capped and time-limited. Content is **never executed**: it is hashed and stored under `evidence/` (directories `0700`, files `0600`).
- Quarantine fetching is on by default. Set `capture.quarantine_fetch: false` if the service should never contact attacker-supplied URLs. Enrichment, VirusTotal, geolocation and sharing are separate outbound paths; disabling capture does not make the host offline.
- Enrichment rejects private and reserved IPs before lookup. Outbound sharing is manual and gated; see [Threat Intelligence](Threat-Intelligence).
- For geolocation, a local MaxMind MMDB avoids external lookups. The ip-api.com fallback is plain HTTP and discloses each queried IP; disable it for a zero-egress setup (see [Configuration](Configuration)).

## Secrets and data at rest

- Secrets are never logged or returned raw. The settings API masks values and reports only a db/env/unset source.
- The SQLite database is `chmod 0600`. It holds attacker passwords and plaintext API keys: file permissions are not encryption, so protect backups, snapshots, config and environment files the same way.
- `safefile` opens files through pinned descriptors (`openat2`, falling back to `openat` under systemd seccomp), rejects symlinks, hardlinks, mount crossings and writable-by-others ancestors, and publishes with no-replace renames and `fsync`.
- Retention deletes evidence only under an explicitly configured evidence root; a path read from the database alone never grants delete authority.
- Backup restore only targets a directory that does not exist yet and writes a capture/retention-disabled recovery config. See [Operations and Backups](Operations-and-Backups).
- Keep persona credentials and bait files fictitious. Never place usable cloud keys or real configuration in bait.

## Cowrie stealth patches

- Cowrie is installed from a pinned upstream commit (`install/cowrie.commit`). The installer applies ShardLure's patch set from `install/persona/patches` via `install/persona/apply-patches.py`, plus the persona (honeyfs, command outputs, user database, generated time-dependent files).
- The patches make Cowrie harder to fingerprint and fix capture behaviour, including SFTP uploads finalised as `0640` so evidence is readable through the Cowrie group rather than world-readable.
- CI's `scripts/check-cowrie-patches.sh` checks out the pinned commit and verifies the exact patch set applies cleanly, refuses drifted or partially patched sources, and is idempotent. Patch changes to a running box must be applied individually; a full installer rerun is not the upgrade path (see [Upgrading](Upgrading)).

## Before sharing logs or opening issues

Remove dashboard and provider tokens, sensitive URLs, victim data, internal addresses and deployment details.

## Reporting a vulnerability

Follow the [Security Policy](https://github.com/hett-patell/ShardLure/blob/main/SECURITY.md). Do not open a public issue containing an exploit, credentials or captured private data.
