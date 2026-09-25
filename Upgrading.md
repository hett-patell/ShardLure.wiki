# Upgrading

Upgrade an existing v2.7.x installation to v2.8.0 by **replacing the binary**. A binary swap leaves Cowrie, `cowrie.cfg`, sshd, the firewall, your config, and systemd drop-ins exactly as they are.

## Why not re-run an installer

Both installers refuse to run over an active host or one they did not install, which includes every install made before v2.8.0. This is deliberate: a full installer run rewrites units, accounts, and permissions under live data. See [Installation](Installation#what-the-installers-refuse-and-why).

## 1. Download and verify

```bash
TAG=v2.8.0
ARCH=arm64          # amd64, arm64 or armv7 (check: uname -m)
cd "$(mktemp -d)"
curl -fsSLO "https://github.com/hett-patell/ShardLure/releases/download/$TAG/shardlure-linux-$ARCH"
curl -fsSLO "https://github.com/hett-patell/ShardLure/releases/download/$TAG/SHA256SUMS"
sha256sum --check --ignore-missing SHA256SUMS      # must print: shardlure-linux-$ARCH: OK
sudo install -m 0755 "shardlure-linux-$ARCH" /usr/local/bin/shardlure.new
```

Do not continue if the checksum line does not say `OK`.

## 2. Back up with the new binary

v2.7.x has no `backup` command, so run the backup with the new binary. The snapshot never migrates the database, so the running old version is unaffected.

Run it as the account the service runs as. The database belongs to that account, and any other account, including root, is refused with `database ownership mismatch`. Hosts upgraded from v2.7.x run the service as root; hosts installed by v2.8.0 run it as `shardlure`.

```bash
SVC=$(systemctl show -p User --value shardlure-live); SVC=${SVC:-root}
CONFIG=$(systemctl show -p Environment --value shardlure-live | tr ' ' '\n' | sed -n 's/^SHARDLURE_CONFIG=//p' | tail -1)
sudo install -d -o "$SVC" -g "$SVC" -m 0700 /var/backups/shardlure
sudo -u "$SVC" /usr/local/bin/shardlure.new -config "${CONFIG:-/var/lib/shardlure/shardlure.yaml}" \
  backup create --output "/var/backups/shardlure/before-$TAG"
sudo -u "$SVC" /usr/local/bin/shardlure.new backup verify --input "/var/backups/shardlure/before-$TAG"
```

The output directory must not exist yet, and the volume needs room for the database plus evidence. See [Operations and backups](Operations-and-Backups) for bundle details and destination rules.

## 3. Swap the binary

```bash
sudo cp -p /usr/local/bin/shardlure /usr/local/bin/shardlure.previous
sudo mv /usr/local/bin/shardlure.new /usr/local/bin/shardlure
sudo systemctl restart shardlure-live
shardlure version
```

## What to expect on first start

- **Schema migration.** The database migrates in place from schema 18 (v2.7.x) to 24 (v2.8.0). Larger databases then convert legacy timestamps in the background, in bounded batches, while collection continues.
- **Slow startup on big databases.** The dashboard answers `503 starting` until the 30-day journal seed finishes (about a minute on 1.75M events). Watch progress with:

  ```bash
  journalctl -u shardlure-live -f
  curl http://127.0.0.1:8080/readyz                                     # loopback bind
  curl --interface 127.0.0.1 http://<tailscale-ip>:8080/readyz          # Tailscale-only bind
  ```

  `/readyz` answers loopback callers only.

- **Database permissions are enforced.** v2.8.0 refuses a database not owned by the service account, or whose directory is group- or world-writable (`unsafe database path` in the journal). Installer-built hosts already comply. For a hand-built layout, fix ownership and mode (for example `chmod 0755 /var/lib/shardlure` and `chmod 0600 shardlure.db`), then restart.

## Rolling back

Do not point `shardlure.previous` at the upgraded database: it was migrated on first start.

1. Stop the service: `sudo systemctl stop shardlure-live`.
2. Restore the pre-upgrade bundle into a **new** directory:

   ```bash
   sudo -u "$SVC" shardlure backup restore --input /var/backups/shardlure/before-v2.8.0 \
     --to /var/backups/shardlure/rollback
   ```

3. Point the old binary's config at the restored directory and put `shardlure.previous` back in place of `/usr/local/bin/shardlure`.

The bundle was taken before the upgrade, so it is still schema 18 and v2.7.0 can read it. Restore never starts services; see [Operations and backups](Operations-and-Backups) for the recovery config it writes.
