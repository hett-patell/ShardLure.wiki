# Troubleshooting

Start with observation. Do not delete the database, reset ingestion cursors, erase submission ledgers, run `--replace`, or rerun a full installer just to make an error disappear.

## First checks

```bash
shardlure version
sudo systemctl status shardlure-live.service cowrie.service --no-pager
sudo systemctl show shardlure-live.service -p MainPID -p NRestarts
sudo systemctl cat shardlure-live.service
sudo journalctl -u shardlure-live.service -n 100 --no-pager
sudo ss -ltnp
df -h /var/lib/shardlure
```

Unit output and logs can contain sensitive information. Redact before sharing.

## The service is active but the dashboard is unavailable

Initial history ingestion and capture happen before the HTTP server binds. Watch the journal, restart count, and actual listening sockets. A connection refusal during this initialization is different from repeated process failures.

Confirm the listener address. A service using `--tailscale` listens on its Tailscale IPv4 address; `curl localhost:8080` can fail even when it is healthy. Forward an SSH tunnel to the actual bound address. The flag intentionally fails rather than falling back to public exposure when Tailscale is unavailable.

## An unauthenticated bind is refused

Use an explicit loopback address such as `127.0.0.1:8080` or correctly configured `--tailscale`. A bare `:8080` is a wildcard, not shorthand for private access. Configure authentication and network controls; do not weaken the bind guard.

## CLI shows zero data while the dashboard has history

Check that the CLI and daemon use the same config file and data directory. The invoking user's config can override the system fallback. A nonexistent explicit file falls back to defaults in this snapshot.

```bash
sudo test -r /var/lib/shardlure/shardlure.yaml
sudo shardlure -config /var/lib/shardlure/shardlure.yaml status
```

Verify the file first. Remember that a new binary can apply migrations when it opens the store; back up before using it against production data.

## URLhaus says “some submissions failed — see server logs”

That message is a batch-level summary, not a diagnosis. Check these separately:

1. **Local authentication:** a dashboard token/session authenticates you to ShardLure. It is not the abuse.ch Auth-Key.
2. **HTTP method:** `/api/intel/urlhaus/submit` requires POST. Pasting it into an address bar issues GET. Read the accompanying status/body rather than assuming all failures have the same cause.
3. **Effective provider key:** the shared MalwareBazaar/abuse.ch key must be available to the running process. A saved database value can override a corrected environment key.
4. **Eligibility:** inspect `GET /api/intel/urlhaus` or the Blue Team panel. The URL needs a qualifying, recent successful quarantine fetch. An attack-command URL alone does not meet that bar.
5. **Deduplication:** an already-recorded successful submission is skipped. Do not remove its ledger entry to force a repeat.
6. **Upstream endpoint:** the client's default submission endpoint is `https://urlhaus.abuse.ch/api/`. A lookup endpoint is not interchangeable. Review any custom override.
7. **Provider/network response:** inspect the journal around the attempt for authentication rejection, non-2xx status, timeout, malformed response, or partial failure. Do not print the key or an unredacted provider body in a public issue.
8. **Version:** compare `shardlure version` with [Reliability notes](Reliability-Notes). Current response handling is tested against local provider fixtures; a passing test is not a guarantee that an external account has submission access.

Preview and inspect local history without submitting again:

```bash
sudo shardlure -config /var/lib/shardlure/shardlure.yaml share urlhaus --dry-run --limit 10
sudo shardlure -config /var/lib/shardlure/shardlure.yaml share urlhaus --status
sudo journalctl -u shardlure-live.service --since '10 minutes ago' --no-pager
```

For CLI/API clients, use an authorization header. A browser cookie from an obsolete dashboard version is not a substitute for the current authentication mechanism. Cookie-authenticated writes require the correct origin; a copied cookie without its legitimate browser context can be rejected.

## Captures are missing or stuck

Check `capture.enabled`, `capture.quarantine_fetch`, configured paths, file ownership, directory traversal permissions, free space, and the API's capture status. A daemon under a dedicated account needs access to Cowrie logs/downloads/TTY files and write access to its own evidence directory.

Permanent destination/policy failures and transient transport failures are not equivalent. The retry worker uses bounded attempts and leases; do not manually clear a live lease or turn failed rows into `fetched`. Do not use `chmod 777`. The SFTP finalized-file fix requires compatible Cowrie source and a restart of the Cowrie process that loads it.

## Geography is sparse or absent

Check the configured MMDB path and startup message. A missing/corrupt database cannot provide local results; external fallback works only when enabled. A sample dataset may have no relevant geography. HTTP-tier budgets, unavailable provider data, and cached results can affect coverage—do not interpret an unresolved location as an ingestion failure.

## Old records disappear after restart

Check `retention_days` first. Live mode runs a purge at startup, not just after 24 hours of uptime. Restoring a saved retention policy can remove records that aged past the cutoff while retention was paused. See [Operations and backups](Operations-and-Backups).

## NUL bytes or UTF-16 source errors

The project requires tar-over-SSH for Go/Python source transfer. Use `scripts/push-sources.sh` after reviewing its target; do not use direct `scp` for those sources. Run `bash scripts/check-utf8.sh` on the checkout.

## What to include in a bug report

Provide the version/commit, OS/architecture, installation method, relevant redacted configuration keys, exact operation, HTTP status and sanitized error, expected behavior, and a minimal inert reproduction. Keep credentials, raw databases, captured payloads, and private deployment details out of public issues.

Sources: [URLhaus handler](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/web/api_urlhaus.go), [URLhaus client](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/internal/intel/urlhaus/client.go), [live lifecycle](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/cmd/shardlure/main.go).
