# ShardLure Wiki

ShardLure turns SSH honeypot telemetry into attacker profiles, searchable evidence, and an operator-controlled threat-intelligence workflow. It ingests Cowrie JSON logs and OpenSSH journal data, stores them in SQLite, and serves a web dashboard and a forensic terminal UI.

This Wiki describes release **[v2.8.0](https://github.com/hett-patell/ShardLure/releases/tag/v2.8.0)**.

## Start here

| Your task | Guide |
| --- | --- |
| Try ShardLure locally without changing SSH | [Getting started](Getting-Started) |
| Install a dedicated honeypot | [Installation](Installation) |
| Upgrade an existing v2.7.x host | [Upgrading](Upgrading) |
| Configure paths, capture, retention, and API keys | [Configuration](Configuration) |
| Investigate actors, sessions, payloads, and IOCs | [Dashboard and investigations](Dashboard-and-Investigations) |
| Work from the terminal | [Command-line reference](Command-Line-Reference) |
| Enrich IPs or share vetted intelligence | [Threat intelligence](Threat-Intelligence) |
| Back up, restore, and monitor a host | [Operations and backups](Operations-and-Backups) |
| Understand authentication and evidence risks | [Security](Security) |
| Diagnose ingestion, capture, or submission failures | [Troubleshooting](Troubleshooting) |
| Understand the implementation | [Architecture](Architecture) |
| Build, test, or contribute | [Development and contributing](Development-and-Contributing) |
| Check version-specific behavior | [Reliability notes](Reliability-Notes) |

## What an actor means

An actor is a clustering result, not a verified person or organization. Cowrie sessions are grouped by the client's HASSH fingerprint when one is available, with an IP fallback. Journal actors are grouped by source IP. One fingerprint can span many addresses, and unrelated tools can share a fingerprint. Playbooks and confidence tiers describe observed behavior, not proof of attribution.

## Before deploying

- Use a dedicated host or VM. Cowrie attracts hostile traffic and captured files may be malicious.
- Keep the dashboard private (loopback, SSH tunnel, or Tailscale) and set a dashboard token.
- Keep a working administrative SSH session open during any SSH port migration.
- Upgrade existing hosts by binary swap, not by re-running an installer. See [Upgrading](Upgrading).
- Take a verified backup before upgrades. Retention runs at startup in live mode.
- Review outbound sharing. A captured URL or unknown binary is not automatically suitable for a public threat feed.

Project links: [repository](https://github.com/hett-patell/ShardLure), [releases](https://github.com/hett-patell/ShardLure/releases), [issues](https://github.com/hett-patell/ShardLure/issues), [security policy](https://github.com/hett-patell/ShardLure/blob/main/SECURITY.md).
