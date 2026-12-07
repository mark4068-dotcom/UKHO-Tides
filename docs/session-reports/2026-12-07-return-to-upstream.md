# Return to upstream UKHO Tides — 7 December 2026

The owner authorised returning production to the original integration and
ending use of our fork after the compatibility monitor found upstream v1.1.3.

## Source and assessment

Installed upstream release `v1.1.3`, commit
`038feebd4e3877ccd97924bbbd026d5e9b386321`, from
`ianByrne/HASS-ukho_tides`. Merged PRs #44/#45 remove the deprecated connection
class and read-only options-flow assignment, modernise SensorEntity handling
and timeouts, and honour the configured API tier. The domain, station unique ID,
prediction pair format and pinned `ukhotides==1.1.2` dependency are compatible.

Seven isolated compatibility checks pass against Core 2026.11.3 / Python 3.14:
identity, prediction/attribute contract, rising/falling behaviour, no-future-event
handling without exceptions, coordinator failure, options form, and API-error
form. These are an upstream contract check, not a claim that every fork-specific
edge-case safeguard is present upstream. Upstream still retains attributes when
forecasts expire/shorten, uses modulo-day countdowns, and does not deep-copy its
options working data. Those differences did not affect the live Cowes comparison.

## Backup and managed cutover

Configuration backup `09591180`, **Before return to upstream UKHO Tides
2026-12-07**, completed before removal, including HA configuration and SSL,
without recorder database or apps. It uses the instance's default backup password.
An exact fork-file copy and private account snapshot remain on the HA host at
`/config/hlm-backups/ukho-return-upstream-20261207T170541Z/`.
The account snapshot is mode 0600; credentials are not committed or exported.

Removed config entry `01M89PBZ0SK8G043C3PCTDD05C` through the API, uninstalled
`mark4068-dotcom/UKHO-Tides`, installed upstream v1.1.3, forgot our custom
Marketplace repository and restarted Core. Recreated the integration through
the normal config flow with the saved account. No HA storage files were edited.

New config entry: `01M98T6F7CPNEV5H63SMZZGAST`, title **UKHO Tides**.
Cowes remains `sensor.cowes_tide`, unique ID `0060`, name `COWES Tide`, Discovery
tier, and zero high/low time offsets. The API key and station configuration were
compared privately and are unchanged. Registry overrides and voice exposure
settings match the baseline; the existing registry ID is preserved too.

## Live verification

- Upstream integration is loaded on Core 2026.11.3.
- Marketplace lists upstream v1.1.3 installed/latest as the only installed UKHO
  repository; our fork is neither installed nor registered as an update source.
- All 38 prediction pairs match exactly, as do the next high/low times/heights.
  The sensor remains available with state Rising during the comparison.
- The options form opens without errors and its test flow was cancelled.
- All 20 tide-reference matches across six dashboards retain their original
  configuration hashes and paths. No tide/beach calculation or 1.9 m / 15-minute
  setting was changed.
- No UKHO errors or deprecated-constant warnings appear in the post-restart
  system log. Separate pre-existing/offline-device and monitoring-service errors
  are outside this cutover and were not changed.
- Fresh rendered-screen verification was attempted, but Chrome reported an
  unattached debugger and the Companion app exposed no dashboard content.
  Verification is therefore API/configuration-based; no fresh visual pass is
  claimed. No physical controls were actuated.

## Recovery and future maintenance

Use upstream Marketplace releases from now on. This repository and its v1.2.1
release remain available as historical rollback material, but do not reinstall
the fork routinely or configure both repositories for the same domain.
Returning to the fork would require another managed source switch and fresh
pre-change backup; a configuration restore needs separate approval because it
reverts unrelated changes too. The focused compatibility monitor has fulfilled
its purpose and remains deleted. No new recurring monitor was created.
