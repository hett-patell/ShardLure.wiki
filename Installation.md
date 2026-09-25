# Installation

Install ShardLure on a dedicated Linux VM with systemd, root access, and provider-console access for recovery. For a trial that changes nothing on the host, use [Getting started](Getting-Started). To move an existing v2.7.x host to v2.8.0, use [Upgrading](Upgrading), not an installer.

## Requirements

- Linux with systemd; the Python wrapper supports apt, dnf/yum, and pacman hosts.
- `python3` (standard library only). Both installers use it for ownership and safety checks, including `install.sh --no-cowrie`.
- A data directory on **ext4, XFS, Btrfs, tmpfs, or overlayfs**. On other filesystems (ZFS, F2FS, network filesystems) capture, backups, and readiness report an unsupported-filesystem error, and retention stops at the first evidence file it cannot delete safely.
- Release binaries exist for Linux `amd64`, `arm64`, and `armv7` (`uname -m`: `x86_64` is amd64, `aarch64` is arm64, `armv7l` is armv7).

## Choose an installer

The two installers have **inverted port defaults**.

| | `scripts/shardlure.py run` | `scripts/install.sh` |
| --- | --- | --- |
| Binary | Builds from the checked-out source (installs Go) | Downloads a release binary, verified against `SHA256SUMS` |
| Honeypot (Cowrie) | **22** | **2222** |
| Administrative SSH | Moved to **2222**, key-only | Stays on **22**; sshd is not changed |
| Dashboard | 8080 | 8080 |
| Extras | Interactive prompts, admin-IP detection, SSH key setup, stealth persona, bait files | Non-interactive flags |

Both bind the dashboard to `127.0.0.1` or, when Tailscale is present, to the Tailscale address (`--tailscale`). Neither opens the dashboard to the internet.

## What the installers refuse, and why

A full installer run rewrites units, accounts, and permissions, so both installers refuse anything they cannot prove is safe:

- **Active services.** Stop `shardlure-live` and `cowrie` and take a verified backup before any installer maintenance.
- **Installations they did not create**, including every install made before v2.8.0 (`legacy nonempty data has no installation provenance`). Upgrade those by binary swap: see [Upgrading](Upgrading).
- **Hand-edited administrative files.** Units and other managed files are recorded by checksum; a customized one is preserved and the run refuses. Put local changes in systemd drop-ins (below).
- **Conflicting or ambiguous service accounts** (`shardlure`, `cowrie`).
- **Unsafe data directories**: system or home directories, symlinks, hardlinks, special files, foreign-owned entries, or nested mounts in service data.
- **A different Cowrie checkout.** Cowrie is pinned to the commit in `install/cowrie.commit`; an existing checkout at another commit is refused rather than fetched, reset, or deleted.

Existing configurations and Cowrie checkouts are preserved. Do not work around a refusal by deleting installer records or data.

## Option A: source build with `shardlure.py`

```bash
git clone --branch v2.8.0 https://github.com/hett-patell/ShardLure.git
cd ShardLure
sudo python3 scripts/shardlure.py run
```

The wrapper asks you to confirm, installs dependencies, then prompts for three ports (defaults: honeypot `22`, admin SSH `2222`, dashboard `8080`; all must differ). It then:

1. Adds your Tailscale IP and current SSH client IP to `admin_ips`, plus any extras you enter.
2. Checks for an SSH key and lets you paste a public key if none is installed. With no key it aborts before touching sshd.
3. Moves real SSH to the admin port via `/etc/ssh/sshd_config.d/99-shardlure-admin.conf` (key-only, no root password login). The original config is backed up to `/etc/ssh/sshd_config.shardlure-bak`, and the new policy is checked with `sshd -T` for your client address. From a local console, set `SHARDLURE_ADMIN_SSH_FROM=<your client IP>` or it refuses to move SSH.
4. Stops at a verify gate: in a **second terminal**, confirm a fresh login on the admin port, then type `yes` (or `abort` to restore the previous SSH configuration).
5. Creates the `cowrie` user, installs Cowrie into `/var/lib/shardlure/cowrie`, applies the persona, regenerates host keys, and plants bait files.
6. Builds `/usr/local/bin/shardlure`, writes `/var/lib/shardlure/shardlure.yaml`, and opens the honeypot and admin ports in `ufw` (only if `ufw` is already active; the dashboard is allowed on the Tailscale interface only).
7. Installs and starts `cowrie.service` and `shardlure-live.service`.

Verify from a second terminal before closing your original session:

```bash
ssh -p 2222 user@your-vps        # your chosen admin port
```

Also allow the admin port in any cloud security group.

Other wrapper commands:

```bash
sudo python3 scripts/shardlure.py finish      # resume after an interrupted run (not read-only)
sudo python3 scripts/shardlure.py status
sudo python3 scripts/shardlure.py start       # or: stop
sudo python3 scripts/shardlure.py plant-bait
sudo python3 scripts/shardlure.py uninstall [--purge]
```

`sudo ./shardlure run` on a built binary execs into `scripts/shardlure.py run`.

## Option B: release binary with `install.sh`

Fetch the installer from the same tag as the release, inspect it, and pin the tag:

```bash
curl -fL -o shardlure-install.sh \
  https://raw.githubusercontent.com/hett-patell/ShardLure/v2.8.0/scripts/install.sh
less shardlure-install.sh
sudo bash shardlure-install.sh --tag v2.8.0
```

Options:

| Flag | Default | Meaning |
| --- | --- | --- |
| `--tag TAG` | latest release (GitHub API) | Release to install |
| `--honeypot-port N` | `2222` | Cowrie listener |
| `--dash-port N` | `8080` | Dashboard port |
| `--data-dir DIR` | `/var/lib/shardlure` | Data directory |
| `--no-cowrie` | Cowrie installed | Skip Cowrie |
| `--cowrie-branch REF` | release pin | Override the Cowrie commit (must resolve to exactly one commit) |
| `--token TOKEN` | none | Dashboard token (`SHARDLURE_DASH_TOKEN`) |

Unknown options are fatal. Before changing anything, the installer verifies the binary and `installer_safety.py` against the release's `SHA256SUMS`; a missing or mismatched checksum stops the install. It does not move sshd, so choose a honeypot port sshd is not already using.

## Secrets and local changes: use drop-ins

Never edit `shardlure-live.service` directly: the installers record the units they write, and an edited unit makes every later `finish` or installer run refuse. Use a drop-in, which the installers never modify and which survives upgrades:

```bash
sudo systemctl edit shardlure-live
# add:
#   [Service]
#   Environment=SHARDLURE_DASH_TOKEN=your-long-random-token
sudo systemctl restart shardlure-live
```

Provider API keys can go in the same drop-in or in the dashboard Settings panel. See [Configuration](Configuration).

## Verify the installation

```bash
shardlure version
sudo systemctl status cowrie shardlure-live --no-pager
sudo journalctl -u shardlure-live -n 80 --no-pager
curl http://127.0.0.1:8080/readyz
```

`active` is not the same as ready: the dashboard answers `503 starting` until the initial journal seed finishes. `/readyz` answers loopback callers only; for a Tailscale-only bind use `curl --interface 127.0.0.1 http://<tailscale-ip>:8080/readyz`.

Reach a loopback dashboard through an SSH tunnel (use the admin port):

```bash
ssh -N -L 8080:127.0.0.1:8080 -p 2222 user@your-vps
```

For a Tailscale bind, browse to `http://<tailscale-ip>:8080`. Open pages with `?token=...`; API calls take `Authorization: Bearer ...`. Without a token the server refuses to bind a public address. Do not expose the dashboard publicly to work around a connection problem.

To remove ShardLure, use the wrapper's `uninstall` (above). It restores SSH first and keeps data unless `--purge` is given.
