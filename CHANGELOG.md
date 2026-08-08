# Changelog

## 2.6.1.8 — 2026-08-08

- Fix the Amsterdam selector overwriting the automatic timezone with fixed CET.
- Apply CEST (UTC+2) in summer and CET (UTC+1) in winter automatically.
- Clarify the Amsterdam timezone label with both standard and daylight offsets.

## 2.6.1.7 — 2026-08-07

- Replaced all firmware web-interface branding with the new DEUS_GROUP logo.
- Added a compact transparent logo optimized for the desktop and mobile UI.
- Updated the GitHub repository branding to match the firmware.

## 2.6.1.6 — 2026-08-07

- Bind dnsmasq dynamically and explicitly to LAN to prevent cross-interface
  DNS exposure and remove the amplification warning emitted by dnsmasq 2.72.
- Retain all 2.6.1.5 stability, localization and hardening changes.

## 2.6.1.5 — 2026-08-07

- Restrict SSH to LAN and close unused WAN management ports.
- Disable WPS and set the wireless regulatory region to the Netherlands.
- Add dnsmasq hardening.
- Stop logging administrator passwords after successful authentication.
- Add persistent Dutch timezone and NTP configuration.
- Fix dnsmasq clean-boot directory creation.
- Fix station-interface MAC configuration and active-interface handling.
- Add DEUS_GROUP branding.
