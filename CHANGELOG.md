# Changelog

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

