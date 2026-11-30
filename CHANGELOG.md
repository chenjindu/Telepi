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

## [2.2.1] — 2026-11-29

A refresh of the web interface: every page opens with the same kind of status card, and you
can see how much traffic is flowing right now. The system underneath (kernel, drivers, boot
scripts) is the same as 2.2.0.

### Added

- **Live traffic.** The lines of the Overview diagram move with the traffic passing
  through them, and the card shows the total download and upload speed. The Internet page
  and both hotspot pages show the speed on their own adapter, and so does the Wired tab
- The Internet and hotspot pages show the MAC address of each adapter

### Changed

- **Local Network, DNS Server, SSH Server and VPN Client** open with an illustrated status
  panel. Restart, clear cache and the on/off switch moved to the top right of the page
- **Internet, 5 GHz Hotspot and 2.4 GHz Hotspot** have a rearranged top card: the adapter
  and its temperature gauge on the right, traffic, interface and MAC address along the
  bottom. The Internet card no longer repeats the signal strength — it is in the network
  list below
- **Overview**: the router is drawn with its antennas. The temperature gauge is now called
  *CPU Temperature*, and the gauges read CPU usage, CPU temperature, memory
- **DNS Server**: the tabs have icons. *Rewrites* is now *Domain Mapping*, the first tab
  is now *Settings*, and *Blocklists* / *Allowlists* are *Blocklist* / *Allowlist*
- Page titles are bold and the line under them is gone
- The web interface is now version 3.2.0

### Upgrading

Flash the 2.2.1 image — see the
[Flash Guide](https://github.com/he-ma-com/Telepi/blob/main/docs/flash-guide.md).

## [2.2.0] — 2026-11-28

The Ethernet port can now be the uplink. Earlier versions never treated a network cable as
a way to get online and decided what the port was for by themselves.

### Added

- **Wired upstream.** The Internet page has a new choice of upstream: wireless or wired.
  Wireless is the default
  - *Wireless upstream*: the USB adapter joins an upstream WiFi, and the Ethernet port
    serves your own wired devices
  - *Wired upstream*: plug the Ethernet port into a modem or another router; the upstream
    WiFi is switched off
- The Overview diagram follows the upstream you picked: with wired upstream the uplink is
  the Ethernet port, and with wireless upstream the port appears below as part of your
  network

### Changed

- **Switching connects first, then disconnects.** The current connection stays up until
  the new upstream is working; if the new one cannot connect, nothing changes
- Telepi no longer guesses the role of the Ethernet port. Settings saved by older versions
  are treated as wireless upstream
- With wireless upstream, if the Ethernet port turns out to be plugged into another router
  or modem (something on the cable hands out addresses), the port is kept out of your
  local network

### Upgrading

Flash the 2.2.0 image — see the
[Flash Guide](https://github.com/he-ma-com/Telepi/blob/main/docs/flash-guide.md).

## [2.1.0] — 2026-11-27

One image now fits every supported WiFi card. Telepi looks at the hardware on each boot
and sets up the hotspots to match, so there is no longer a separate image per card.

### Added

- **AW7915-NPD support.** This Mini PCIe card (MediaTek MT7915) runs both hotspots, 5G and
  2.4G, with WiFi 6. It fits the Waveshare PCIe to MiniPCIe HAT+, and the Pi's onboard WiFi
  stays off in this setup
- **Hardware detection on every boot.** Swap the WiFi card, or move the microSD card to a
  Telepi built with a different card, and the hotspots come up with settings for that card.
  Hotspot names and passwords are kept
- The WAN, Wi-Fi 5G and Wi-Fi 2.4G pages show the adapter behind each of them: a picture,
  the model and its temperature. Known USB adapters are shown by brand
- The WAN page says so when no USB adapter is plugged in, and carries on by itself once
  you plug one in

### Changed

- **Changing the LAN subnet now restarts the router.** Reconnect to the same WiFi and your
  devices get addresses in the new subnet. The old step of confirming at the new address
  within two minutes is gone
- Faster boot: about 10 seconds with the AW7915-NPD (2.0.1 took about 15 seconds with the
  MT7922)
- Built on Raspberry Pi OS Lite 2026-10-06, kernel 6.18.50
- The image file name no longer ends in `_7922` and now carries the version
- The WAN page shows the last list of networks at once and rescans only when the list is old
- The kernel package is held back from `apt upgrade`, because the WiFi drivers in the
  image are built for this exact kernel
- Hotspot events (clients joining and leaving, the hotspot starting and stopping) are in
  the system log: `journalctl -u telepi-5g` and `journalctl -u telepi-24g`

### Fixed

- The first boot after flashing could stay on the splash screen for good and needed a
  power cycle (seen on a 128 GB card, while the system partition was being expanded).
  It now finishes by itself

### Supported WiFi hardware

| WiFi card (hotspots) | 5G hotspot | 2.4G hotspot | Status |
| --- | --- | --- | --- |
| MT7921 / MT7922 (M.2) | The card | Pi 5 onboard WiFi | Supported |
| AW7915-NPD (Mini PCIe) | The card, WiFi 6 | The card, WiFi 6 | Supported, new in 2.1.0 |
| AW7916-NPD (Mini PCIe) | — | — | Same driver as the AW7915-NPD, not tested yet |
| MT7925 (M.2) | — | — | Not supported: unstable as a hotspot in our tests |

The upstream radio is still a USB adapter with the MT7921AU chip. Drivers for the USB
version of the MT7925 and for MT7610U / MT7612U adapters are in the image, but these
adapters have not been tested.

### Upgrading

Flash the 2.1.0 image — see the
[Flash Guide](https://github.com/he-ma-com/Telepi/blob/main/docs/flash-guide.md).

## [2.0.1] — 2026-11-25

### Improved

- More robust WiFi drivers: the image ships an updated mt76 driver set, for better
  long-running stability of the upstream connection and both hotspots

### Changed

- Built on a newer Raspberry Pi OS base image (kernel 6.12.75)
- System logs are kept across reboots
- Web UI 3.0.1: the About page shows the version of the image

### Upgrading

Flash the 2.0.1 image — see the
[Flash Guide](https://github.com/he-ma-com/Telepi/blob/main/docs/flash-guide.md).

## [2.0.0] — 2026-11-22

The product is now **Telepi** (previously HelpRouter and HelpOS Router Edition). 2.0.0 focuses on being a portable router
and nothing else.

### Changed

- Renamed everything on the device: hotspot names are now `Telepi-5G-XXXX` / `Telepi-2.4G-XXXX`,
  the default password is `telepi.com`, and the web UI lives at `http://192.168.111.200:8080`
- Redesigned web UI: new look, network status cards (WAN / LAN / Wi-Fi 5G / Wi-Fi 2.4G) on the
  overview page, light and dark themes
- The connected upstream network is always listed first on the WAN page

### Removed

- SMB, FTP, Git, SVN, Web and File servers
- Remote access (`*.hc.ink` subdomain, DDNS, tunnel)
- VPN server and OpenVPN (the WireGuard **client** stays)
- Local Share, web terminal, backup & restore

### Upgrading

Devices running 1.x cannot be upgraded in place. Flash the 2.0.0 image — see the
[Flash Guide](docs/flash-guide.md).

## [1.0.0] — 2026-08-31

First public release (as HelpOS Router Edition; Raspberry Pi 5, arm64).

- WiFi repeater + dual-band (2.4G + 5G) hotspot, running simultaneously
- MAC clone
- DNS filtering
- VPN client (WireGuard)
- Full web UI, one-click upgrade
- Watchdogs for upstream WiFi reconnection and USB adapter recovery
- Also shipped file/code servers, remote access and a VPN server, all removed in 2.0.0
