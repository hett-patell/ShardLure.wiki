# ShardLure v4 upgrade preview

**Not a released version.** Continue using the published release for production. This page describes the candidate; the combined Ubuntu ARM upgrade and forced-rollback gate is required before release.

## Prepare and back up

From v3.3.0, keep the previous binary, Cowrie runtime, host keys, protected configuration, unit/drop-ins and firewall settings. Confirm a second admin SSH login and enough space for a verified database-and-evidence bundle, the old Cowrie tree, and recovery work. Verify release checksums before installing. Do not rerun an installer on a working sensor.

Run `shardlure -config "$CONFIG" backup create --output "$BUNDLE"` as the service account, followed by `shardlure backup verify --input "$BUNDLE"`. Use a new path under a trusted parent. Protect backups like live evidence, and separately retain logs and captures written after the snapshot. See [Operations and backups](Operations-and-Backups).

## Two separate upgrades

1. Replacing the executable and restarting `shardlure-live` migrates SQLite from schema 30 to **31**. This adds retryable evidence cleanup. A binary-only upgrade does not update the Cowrie runtime.
2. The supported Cowrie upgrade uses `sudo python3 scripts/shardlure.py cowrie-upgrade` from the matching release checkout during idle maintenance. The new pin is **Cowrie 3.1.12** plus the matching patch bundle. Verify the runtime, patch integrity, all listener owners, admin SSH, unchanged firewall rules and continuing ingestion. Legacy in-place persona maintenance is retired.

## Rollback

Stop ShardLure and preserve the upgraded database and post-backup evidence. Do not run the old binary on schema 31. Verify and restore the **pre-upgrade** bundle to a fresh directory, verify integrity, and inspect the recovery config before starting the previous binary. Restore does not start services. Cowrie rollback is separate; verify the old runtime, listener ownership, identity and retained captures. Reconcile logs and evidence written after the snapshot rather than silently discarding them.

## Opt-in features and unknown results

Extra Cowrie listeners, passive listener sampling, Canarytoken receipts, mock inference, and external GeoIP lookup are optional. The passive sampler does not change firewall rules, probe listeners or establish public reachability. The seven-day yield report uses complete UTC days. Shared-port results only compare ports in the same complete five-minute windows with verified binds and healthy log reads. **Unknown** means the necessary evidence is missing or ambiguous; it does not mean zero traffic. A matching archive receipt is not a malware verdict or a fresh disk rehash.

Browser operator actions use the dashboard’s sign-in form. Tokenless private viewing does not authorize writes or sensitive views. Do not paste credentials into URLs.

[Candidate release notes](https://github.com/hett-patell/ShardLure/blob/b93c87d51dd916cc7005ffc8193989e36c7bdf9b/docs/releases/v4.0.0.md) · [Release gates](https://github.com/hett-patell/ShardLure/blob/b93c87d51dd916cc7005ffc8193989e36c7bdf9b/docs/release-v4-readiness.md)
