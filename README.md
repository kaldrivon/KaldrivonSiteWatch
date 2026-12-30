# Kaldrivon SiteWatch

SiteWatch is a small network probe for remote sites. It sits on the site's Wi-Fi, measures the gateway, the internet and DNS, and reports to your monitoring tool over standard interfaces.

## Supported hardware

**M5Stack ATOM Lite, SKU C008** (ESP32-PICO-D4, 4 MB flash, USB-C). This is the only supported board. Other M5Stack ATOM models (ATOM Matrix C008-B, AtomS3 / AtomS3 Lite, ATOM Echo) and other ESP32 boards won't run this firmware correctly.

## What it does

- Measures gateway latency, jitter and packet loss, internet reachability, DNS lookup time and Wi-Fi signal.
- Raises alarms (gateway unreachable, internet unreachable, high packet loss, high latency, weak Wi-Fi) and clears them again.
- NETCONF over SSH (RFC 6241, 6242) with `ietf-alarms` notifications, Call Home (RFC 8071) for probes behind NAT, and optional VES push.
- Set up from a browser over USB, no tools to install.
- Free, signed over-the-air updates for every probe.

## Monitoring with Kaldrivon MiniSMO

A probe connects to Kaldrivon MiniSMO as an external network function:

- **Alarms** arrive as NETCONF notifications (`ietf-alarms`).
- **Measurements** (gateway latency, jitter and loss, internet latency, DNS lookup time, Wi-Fi signal and drops) are read from the probe's YANG model or pushed as VES `perf3gpp` reports.
- **Behind NAT or a firewall:** turn on Call Home. The probe opens the connection to MiniSMO, so no inbound port is needed at the site.
- **Setup:** MiniSMO can provision the probe's VES destination itself, over NETCONF.
- **Self-signed collectors:** the probe pins up to four collector certificates per address, so several MiniSMO instances can share one address and port. It adds a certificate only right after MiniSMO writes the address, and refuses any other.

Any other NETCONF client or VES collector can use the same interfaces.

## Status

Current release: **[0.7.0-beta.2](../../releases/tag/v0.7.0-beta.2)** (pre-release). It is a beta: one NETCONF session is served at a time.

## Flashing a probe

You need an ATOM Lite (C008), a USB-C data cable, and a PC with Chrome or Edge.

1. From the latest release, download `kaldrivon-probe-flasher.html` and `atom-probe-<version>-merged.bin`.
2. Open the flasher page in Chrome or Edge, connect the probe, pick the `.bin` file and click Flash.
3. Use the Manage tab to set the Wi-Fi and the NETCONF login. The probe restarts and joins your Wi-Fi.

`SHA256SUMS` in the release lets you check the files.

## Updates

The firmware is free to use and to update. No account, license or registration is needed, and every feature works on every probe.

About a minute after it starts and then once a day, a probe reads [`ota/manifest.json`](ota/manifest.json) from this repository. When a newer release is listed, it downloads the image from the release and installs it only if the Kaldrivon release signature checks out. A bad image is rolled back automatically. The probe sends nothing about itself to check for updates.

To control when probes update, set your own manifest URL in the Manage tab (*Advanced > Update manifest URL*) and host a copy of the manifest yourself. Images still need the Kaldrivon signature.

## Third-party software

The firmware uses libssh (LGPL-2.1), ESP-IDF and mbed TLS (Apache-2.0) and IETF YANG modules (BSD-3-Clause). Each release includes the license texts and the libssh source with the steps to rebuild the firmware with a modified libssh.

## Contact

Kaldrivon, https://kaldrivon.com
