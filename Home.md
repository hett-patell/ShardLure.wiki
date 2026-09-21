# ShardLure Wiki

ShardLure turns SSH honeypot telemetry into attacker profiles, searchable evidence, and an operator-controlled threat-intelligence workflow. It ingests Cowrie JSON logs and OpenSSH journal data, stores them in SQLite, and provides a web dashboard and forensic terminal UI.

## Start here

| Your task | Guide |
| --- | --- |
| Try ShardLure without changing SSH or exposing a honeypot | [Getting started](Getting-Started) |
| Install a dedicated honeypot | [Installation](Installation) |
| Configure paths, capture, retention, and API keys | [Configuration](Configuration) |
| Investigate actors, sessions, payloads, and IOCs | [Dashboard and investigations](Dashboard-and-Investigations) |
| Work from the terminal | [Command-line reference](Command-Line-Reference) |
| Enrich IPs or share vetted intelligence | [Threat intelligence](Threat-Intelligence) |
| Upgrade safely and protect collected data | [Operations and backups](Operations-and-Backups) |
| Understand authentication and evidence risks | [Security](Security) |
| Diagnose ingestion, capture, or submission failures | [Troubleshooting](Troubleshooting) |
| Understand the implementation | [Architecture](Architecture) |
| Build, test, or contribute | [Development and contributing](Development-and-Contributing) |
| Check version-specific changes | [Reliability notes](Reliability-Notes) |

## What an actor means

An actor is a clustering result, not a verified person or organization. Cowrie sessions use the client's HASSH fingerprint when available, with an IP-based fallback. Journal actors use the source IP. One fingerprint can span multiple addresses, and unrelated tools can share a fingerprint. Playbooks and confidence tiers describe observed behavior, not proof of attribution.

## Version scope

This Wiki was checked on **September 21, 2026** against [`fix/reliability` at `e0bbe7b`](https://github.com/hett-patell/ShardLure/tree/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d). Unless stated otherwise, implementation details refer to that snapshot.

The latest published release checked on that date was **[`v2.7.0`](https://github.com/hett-patell/ShardLure/releases/tag/v2.7.0)**, published September 7, 2026. The reliability branch is not a new tagged release; do not assume its fixes are included in the v2.7.0 binaries. See [Reliability notes](Reliability-Notes) before mixing versions, installers, or documentation.

## Before deploying

- Use a dedicated host or VM. Cowrie attracts hostile traffic and captured files may be malicious.
- Keep the dashboard private, and configure authentication for defense in depth.
- Keep a working administrative SSH session open during any port migration.
- Back up the database **and** evidence/source files before upgrades. Retention runs at startup in live mode.
- Review outbound sharing. A captured URL or unknown binary is not automatically suitable for a public threat feed.

Project links: [repository](https://github.com/hett-patell/ShardLure), [releases](https://github.com/hett-patell/ShardLure/releases), [issues](https://github.com/hett-patell/ShardLure/issues), [security policy](https://github.com/hett-patell/ShardLure/blob/main/SECURITY.md).
