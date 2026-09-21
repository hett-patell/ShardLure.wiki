# Security

Run the honeypot only on infrastructure you administer and are authorized to operate. Treat hostile input, collected credentials, URLs, terminal recordings, and file uploads as untrusted evidence.

## Separate the three access surfaces

- **Honeypot SSH:** the deliberately exposed Cowrie listener.
- **Administrative SSH:** your real management access; preserve key-based access and verify port changes from a second terminal.
- **Dashboard/API:** sensitive operational access; keep it on loopback or a controlled private network.

A dashboard token is not transport encryption, and a different SSH port is not a security boundary. Apply appropriate network controls and protect the administrative account. Do not assume a honeypot can safely share a host with production secrets.

## Dashboard authentication

Configure `SHARDLURE_DASH_TOKEN` through the supported settings/environment mechanism. Saved database values take precedence over environment fallbacks.

The documented snapshot supports:

- API credentials in `Authorization: Bearer …` or `X-ShardLure-Token` headers.
- A page-only `?token=…` bootstrap on `/` or `/intel`, which sets a `shardlure_session` cookie and redirects to a URL without the token.
- The valid session cookie on API requests, with same-origin protection for cookie-authenticated writes. Cross-site cookie requests are rejected.
- No query-token authentication for `/api/*`.

The session cookie is HttpOnly and SameSite=Strict. Its Secure flag depends on whether the server receives TLS. The bootstrap redirect removes the token from the destination URL, but the initial request may still be captured by proxies or tooling: do not claim token-in-URL use is inherently secret.

Without a configured token, anyone who can reach an allowed private listener can access the ordinary dashboard/API. The reliability snapshot rejects unauthenticated public, wildcard, or unresolved-address binds. Use an explicit loopback/private IP or `--tailscale`, and restrict access even when a token is configured.

## Debugging endpoints

`/debug/runtime` and `/debug/pprof/*` are more sensitive than ordinary status endpoints. In tokenless mode, they require a loopback TCP peer; a tailnet connection alone is insufficient. With authentication enabled, use explicit credentials. Do not expose profiles or command-line dumps publicly.

## Evidence and secret handling

- ShardLure restricts its SQLite database to mode `0600`. Settings and captured credentials may still be plaintext inside it; file permissions are not encryption.
- Protect evidence directories, database snapshots, config files, environment files, and archives. Backups need protection too.
- Never execute captured payloads or pipe attacker commands into a shell.
- Keep persona credentials and bait tokens fictitious. Do not put usable cloud keys or production configuration in bait files.
- Preserve provenance and timestamps. Do not change capture times or delete ledgers to force a sharing decision.
- Before exporting logs or posting an issue, remove dashboard/provider credentials, sensitive URLs, victim data, and internal deployment details.

The SFTP permissions fix normalizes finalized Cowrie captures to `0640`, including retained duplicate destinations. Access is intended through the Cowrie group, not world-readable permissions. See [Reliability notes](Reliability-Notes).

## Outbound traffic and isolation

The capture fetcher rejects unsafe destinations, validates resolved IPs at connection time, caps downloads, and does not execute their contents. These controls reduce risk; they are not a substitute for host isolation and egress policy.

The code defaults enable quarantine fetching. Disable `capture.quarantine_fetch` if you do not want the service to contact attacker-supplied URLs. Review enrichment providers and sharing separately: disabling capture is not a global network-off switch.

For geolocation, a local MMDB avoids external geo lookups. Disable both HTTP geo flags for that use case. Allowing plaintext ip-api lookups exposes queried IPs on the network path. Embedded dashboard assets do not require a CDN, but that does not make all application activity offline.

## Report a vulnerability privately

Follow the repository's [Security Policy](https://github.com/hett-patell/ShardLure/blob/main/SECURITY.md). Do not open a public issue containing a security exploit, credentials, or captured private data before coordinated disclosure.

Sources: [authentication and bind checks](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/web/server.go), [same-origin check](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/web/same_origin.go), [capture fetcher](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/capture/fetch.go).
