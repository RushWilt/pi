# Changelog

All notable changes to the `rushwilt.pi` collection.

## 1.5.0 — 2026-11-27

### Added

- **rtc_battery** — new role: the Raspberry Pi 5 RTC battery's trickle
  charger. `rushwilt_rtc_battery: ml2020` (the official rechargeable
  battery) sets `dtparam=rtc_bbat_vchg=3000000` in the boot
  configuration and reboots the board in place to apply it; `none` (the
  default) keeps the charger off and removes the line. The battery is
  stated, not detected: its voltage cannot tell a flat ML-2020 from an
  empty socket, nor a CR2032 (never to be charged) from a charged
  ML-2020. The role reports the charger and battery voltages; boards
  without the Pi 5 RTC are a clean no-op.

### Fixed

- **tpm** — the firmware settings go after the first `[all]` of the
  boot configuration, not the last: a later `[all]` may sit in a block
  another role owns and rewrites (a hardening role's marked block),
  which then dropped the TPM settings. Lines already in place are not
  moved.

## 1.4.0 — 2026-11-19

### Added

- **luks_sd_tpm** — `rushwilt_luks_sd_whole_device: false` uses an
  existing partition (`rushwilt_luks_sd_partition`) beside others, e.g.
  partition 3 of an SD card that also holds the system (FreshPi's
  `--root-size`). A rebuild wipes that partition only and never rewrites
  the partition table; the role refuses to run if the partition is
  missing or mounted. The default (`true`) is unchanged.

## 1.3.2 — 2026-11-17

### Fixed

- **dhcp_to_static** — a `dhcp_to_static_exclude` that matches every
  leased interface failed with "'dhcp_to_static_targets' is undefined";
  it is now the documented clean no-op.

## 1.3.1 — 2026-10-20

### Fixed

- **luks_sd_tpm** — `rushwilt_luks_sd_format: true` on a healthy card
  that was closed when the role started (e.g. right after an OS
  reinstall) failed at `wipefs` with "Device or resource busy": the
  role opened the volume through the TPM first, then skipped closing it
  because the open/mounted state was read before. The rebuild path now
  unmounts and closes by the live state.

## 1.3.0 — 2026-10-15

### Changed

- **luks_sd_tpm** — the device-mapper name now follows from the
  mountpoint (path separators and colons become `_`; the default `/opt`
  opens as `/dev/mapper/opt`) and the default mountpoint moves from
  `/data` to `/opt`. `rushwilt_luks_sd_mapper` still overrides the
  derivation. A volume already open under the legacy `data` name
  migrates in place on the next run (closed and re-opened under the
  derived name) — no wipe, no data loss.

## 1.2.0 — 2026-10-14

### Added

- **luks_sd_tpm** — the volume is now mounted at a configurable
  mountpoint instead of the hardcoded `/data`: new default variable
  `rushwilt_luks_sd_mountpoint` (default `/data`). The fstab entry,
  the systemd boot-unlock ordering (`Before=<mountpoint>.mount`) and
  the "mount now" task all follow the configured mountpoint.

## 1.1.0 — 2026-10-12

### Added

- **tpm** — in-place auto-reboot: when the firmware configuration was just
  applied, the role reboots the board itself, waits for it to come back on
  its address, and continues the play with the verification, instead of
  stopping with "reboot the board and re-run the play". New default variable
  `rushwilt_tpm_auto_reboot` (default `true`) and new fact
  `rushwilt_tpm_reboot_now`. When the option is disabled — or when a
  dynamically leased interface with a gateway would lose its address across
  the reboot — the role falls back to reporting the pending reboot instead.
- **tpm** — check mode (`--check`) is now refused with an explanatory
  message, since the role rewrites the boot configuration and may reboot
  the host.

### Changed

- First contact with a freshly imaged Pi is now a single run of the play:
  the DHCP stage applies, the TPM stage reboots the board in place, and the
  LUKS stage seals the SD card and mounts `/data` in the same run.
- Root and role READMEs updated to match.
- **luks_sd_tpm** — the `format_sdcard` variable is now
  `rushwilt_luks_sd_format`, matching the `rushwilt_luks_sd_*` prefix of
  the role's other variables.

## 1.0.0 — 2026-10-12

Initial release:

- **dhcp_to_static** — convert DHCP-managed interfaces to static
  configuration.
- **tpm** — bring up the on-board SPI TPM 2.0 module (Infineon SLB 967x)
  and verify it answers on `/dev/tpm0`.
- **luks_sd_tpm** — provide the SD card as a LUKS data volume that only
  the board's own TPM can unseal.
