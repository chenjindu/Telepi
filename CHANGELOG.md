# Changelog

All notable changes to Telepi are documented here.

## [2.4.0] — 2026-12-01

Network Activity: see which sites the devices on your network look up, and block one in a
click. This release also adds Telepi Pro, an optional one-time upgrade that keeps a longer
history and exports it. Everything that was in 2.3.0 stays free.

### Added

- **Network Activity**, a new page: the sites looked up most, the devices that were active,
  and how many lookups were blocked. Open a site to see which devices asked for it and which
  of its hostnames they used; open a device to see the sites it looked up
- Block or unblock a site from Network Activity in one click. A change takes effect within
  10 seconds
- Give a device your own name. The name is kept across restarts and follows the device when
  its address changes
- Recording can be paused at any time, and the records can be cleared
- **Telepi Pro**, an optional one-time purchase tied to the Raspberry Pi board. It adds the
  last 24 hours of Network Activity, records kept for 7, 30 or 90 days, and export as CSV or
  JSON for everything or for one device or site. The free version shows the last hour. Buy
  it from the new *Telepi Pro* page; details at [telepi.com/pro](https://telepi.com/pro)

### Changed

- **System Update** moved from the sidebar into *Settings*
- **DNS Server**: the blocking switch is at the top right of the page. *Restart* is in the
  status card and *Clear Cache* is next to the cache figures
- **SSH Server** and **VPN Client**: *Restart* is in the status card
- The per-query DNS log is replaced by Network Activity and is no longer written to the
  storage card

### Privacy

Network Activity records domain names, not page contents, and the records stay on the
router. Make sure the people who use your network know their activity is recorded.

### Upgrading

Flash the 2.4.0 image — see the
[Flash Guide](https://github.com/he-ma-com/Telepi/blob/main/docs/flash-guide.md).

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
  DNS service no longer have numbers of their own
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
