<p align="center">
  <img src="assets/deus-group-logo.png" alt="DEUS_GROUP" width="259">
</p>

# COMFAST CF-E314N VLAN — DEUS_GROUP Firmware

Unofficial hardened firmware for the COMFAST CF-E314N VLAN, based on the
vendor firmware `2.6.1.3`.

This project is not affiliated with or endorsed by COMFAST. Installing custom
firmware can make a device unreachable. Use it only on the exact supported
hardware and keep the original recovery image available.

## Current release

`CF-E314N-VLAN-2.6.1.8.bin`

SHA-256:

```text
b220fc4fe27a52b7e46c8022d318997211de46e0b3a1a62a25d08e2006283ddc
```

Download the binary from the GitHub Releases page. Verify the checksum before
uploading it.

## Improvements

- Fixes creation of `/tmp/hosts/dhcp` during clean boot.
- Fixes BusyBox MAC-address configuration for `vif-sta0`.
- Avoids changing a MAC address while the interface is active.
- Uses Dutch `NL` wireless regulatory settings.
- Configures CET/CEST with automatic European daylight-saving transitions.
- Uses Dutch and European NTP pools and prevents DHCP from replacing them.
- Applies automatic CET/CEST daylight saving when Amsterdam is selected.
- Disables WPS by default.
- Restricts SSH to LAN and disables WAN SSH by default.
- Disables unused WAN RADIUS CoA and WTP management ports by default.
- Limits forwarded DNS requests and binds dnsmasq dynamically to LAN only.
- Removes the administrator password from successful-login log messages.
- Preserves per-device generation of Dropbear SSH host keys.
- Includes DEUS_GROUP branding.
- Uses the new DEUS_GROUP network-firmware logo throughout the web interface.

## Installation

1. Confirm that the device is a COMFAST CF-E314N VLAN currently using the
   compatible vendor `2.6.1.3` firmware family.
2. Connect by Ethernet and ensure stable PoE/power.
3. Back up the configuration and retain the original firmware.
4. Verify the SHA-256 checksum.
5. Upload the `.bin` through the firmware upgrade page.
6. Do not interrupt power and allow at least five minutes for reboot.

The vendor web interface may incorrectly display `SET-failure` even after a
successful upload. Do not retry immediately. Wait for the reboot and verify the
reported firmware version first.

## Nederlandse toelichting

Deze firmware is een onofficiële DEUS_GROUP-aanpassing voor de COMFAST
CF-E314N VLAN. Flash uitsluitend via een bekabelde verbinding en stabiele
voeding. Onderbreek het proces niet en bewaar altijd de originele firmware voor
herstel.

## Known limitations

- The underlying vendor platform still uses an old Linux 3.10/OpenWrt-derived
  software stack. Hardening does not make that platform equivalent to a current
  OpenWrt release.
- Version `2.6.1.5` was observed booting successfully on the target device.
  Version `2.6.1.8` retains the later dnsmasq correction and new branding,
  fixes Amsterdam daylight saving, and has passed static image, CRC, extraction,
  timezone and embedded-asset checks.
- A CF-E314N hardware revision with a different flash layout may be
  incompatible.

## Redistribution notice

The release binary contains components originating from the vendor firmware
and other upstream projects. Their respective copyrights and licenses remain
with their owners. No ownership of COMFAST code or branding is claimed.
