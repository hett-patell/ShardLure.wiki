# Installation

Use a dedicated Linux VM with systemd, working administrator access, adequate disk space, and provider-console access for recovery. Capture volume depends on traffic; there is no universal storage requirement. For a non-invasive trial, use [Getting started](Getting-Started).

## Choose the correct installer

ShardLure has two installation workflows with different default ports.

| Workflow | Binary source | Honeypot SSH | Administrative SSH | Purpose |
| --- | --- | --- | --- | --- |
| `scripts/shardlure.py run` | Builds checked-out source | 22 | Moves to 2222 by default | Interactive VPS bootstrap and persona setup |
| `scripts/install.sh` | Downloads a GitHub release | 2222 | Remains on 22 by default | Release-binary installation without a Go build |

Both default to dashboard port 8080. Read the prompts and inspect actual service configuration; these are defaults, not a description of every existing deployment.

**Do not use a full installer as a routine upgrade command on an existing collection host.** It can change service definitions, ownership, Cowrie configuration, firewall rules, or SSH. Follow [Operations and backups](Operations-and-Backups).

## Source-based VPS setup

This deliberately selects the unreleased snapshot documented by the Wiki:

```bash
git clone --branch fix/reliability https://github.com/hett-patell/ShardLure.git
cd ShardLure
git checkout --detach e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d
sudo python3 scripts/shardlure.py run
```

The wrapper guides dependency installation, port choices, admin-IP exclusions, key-based access, SSH migration, Cowrie installation, persona/bait setup, a Go build, configuration, and services.

Keep the original SSH connection open. At the verification gate, open a **second terminal** and test the chosen administrative port:

```bash
ssh -p 2222 operator@your-vps
```

Use your actual username and chosen port. Confirm access before proceeding or closing the original session. Account for cloud security groups as well as the host firewall.

The reliability snapshot uses the tested Cowrie revision in `install/cowrie.commit`. It rejects incompatible existing checkouts instead of silently switching a customized honeypot to a different revision. Do not force through a failed compatibility check or reset a dirty Cowrie tree.

## Release-binary installation

The release checked on September 21, 2026 was `v2.7.0`. Its assets include Linux `amd64`, `arm64`, and `armv7` binaries plus `SHA256SUMS`.

Get the installer from the **same release tag** as the binary, inspect it, and select that release explicitly:

```bash
curl -fL -o shardlure-install.sh \
  https://raw.githubusercontent.com/hett-patell/ShardLure/v2.7.0/scripts/install.sh
less shardlure-install.sh
sudo bash shardlure-install.sh --tag v2.7.0 --honeypot-port 2222 --dash-port 8080
```

These binaries do not include subsequent reliability-branch fixes. Do not combine a development installer with arbitrary old release assets: the installer may expect version-specific checksums, scripts, or Cowrie pins.

Check `uname -m` before manual installation: `aarch64` normally uses ARM64, and `x86_64` uses AMD64. Verify the binary against the release's `SHA256SUMS` and run its side-effect-free `version` command before replacing a service executable.

## Verify the installation

```bash
shardlure version
sudo systemctl status cowrie.service shardlure-live.service --no-pager
sudo systemctl cat shardlure-live.service
sudo journalctl -u shardlure-live.service -n 80 --no-pager
sudo ss -ltnp
```

Check service state **and** an actual dashboard response. Live startup performs initial ingestion before the HTTP listener appears; `active` alone is not readiness.

For a loopback listener, use an SSH tunnel:

```bash
ssh -N -L 8080:127.0.0.1:8080 -p 2222 operator@your-vps
```

For a Tailscale-only listener, use that private address directly or forward to the **actual Tailscale listener address**, not `127.0.0.1`. Do not expose the dashboard publicly to bypass a connection error.

## Interrupted setup

```bash
sudo python3 scripts/shardlure.py status
sudo python3 scripts/shardlure.py finish
```

Inspect what was already changed before using `finish`; it completes setup and is not a read-only health check.

Sources: [Python wrapper](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/scripts/shardlure.py), [release installer](https://github.com/hett-patell/ShardLure/blob/e0bbe7b0bf6a3c64ce862bb9fe4ee4a46a79bc7d/scripts/install.sh), [releases](https://github.com/hett-patell/ShardLure/releases).
