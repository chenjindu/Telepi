# Changelog

All notable changes to Telepi are documented here.

## [2.3.0] — 2026-11-30

One name and one version number. The download is described as what it is: Raspberry Pi OS
Lite with Telepi pre-installed. The image, the web interface and the DNS service now share a
single version number, starting with 2.3.0.

### Added

- **DNS Server**: a line at the bottom of the *Settings*, *Blocklist*, *Allowlist* and
  *Domain Mapping* tabs explains why a device may not show a change straight away. It opens
  a card with the commands that clear the DNS cache on Windows, macOS and Linux, what to do
  on a phone, and an `nslookup` line that asks Telepi directly
- The image keeps the copyright file of every package it contains, under `/usr/share/doc`

### Changed

- **One version number.** The About page shows a single version. The web interface and the
  DNS service no longer have numbers of their own (they were 3.2.0 and 2.0.2)
- **About** shows the version and the system the image is based on; **Overview** shows the
  same system name in its *OS* row
- The image file is named `YYYY-MM-DD-telepi-X.Y.Z-arm64.img.xz`
- The boot and shutdown screens and the login banner show the name *Telepi*
- `/etc/os-release` is left as Raspberry Pi OS ships it. The Telepi version is in
  `/etc/telepi-release` (`TELEPI_VERSION`, `TELEPI_BASE`, `TELEPI_HOME`)

### Fixed

- **DNS Server**: the *Block Ads & Trackers* switch had no effect. The blocklist kept
  blocking when the switch was off. It now takes effect at once
- **DNS Server**: a new upstream server was not used until the DNS service was restarted.
  It is now used from the next query, and the DNS cache is cleared when the upstream changes
- **VPN Client**: the button that copies the public key did nothing

### Upgrading

Flash the 2.3.0 image — see the
[Flash Guide](https://github.com/he-ma-com/Telepi/blob/main/docs/flash-guide.md).
