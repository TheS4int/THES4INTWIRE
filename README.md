<p align="center"><img src="assets/thes4intwire-banner.png" alt="THES4INTWIRE – Network Monitoring" width="100%"></p>

# THES4INTWIRE
**Network Traffic · Browser Intelligence · Threat Intelligence for Windows and Linux**  
*Every Packet Tells a Story.* — by **TheS4int**

![Version](https://img.shields.io/badge/version-1.24.14--beta.1-555555) ![Beta](https://img.shields.io/badge/status-public%20beta-orange) ![Windows](https://img.shields.io/badge/Windows-11-555555) ![Linux](https://img.shields.io/badge/Linux-Kali%20Rolling-555555) ![Freeware](https://img.shields.io/badge/license-proprietary%20freeware-333333) ![Source](https://img.shields.io/badge/source-closed%20source-black)

THES4INTWIRE is a desktop network and security monitor built with Rust and Tauri 2. **Freeware, not open source:** this public repository contains documentation, artwork and a distributable browser extension package; the desktop application's source code stays private.

**[Download v1.24.14 Beta 1 (Windows & Linux)](../../releases/tag/v1.24.14-beta.1)** · **[Bedienungsanleitung (Deutsch)](BEDIENUNGSANLEITUNG.md)** · [Changelog](CHANGELOG.md) · [Browser setup](docs/BROWSER-SETUP-DE.md) · [Security](SECURITY.md)

**Public beta:** THES4INTWIRE is actively developed. Known issues are being fixed as development continues; reports with reproducible steps are welcome.

## Features (v1.24.14 Beta 1)
- **Live networking:** download/upload speed, adapter selection, RX/TX packets, historical charts, mini-window, system tray.
- **Processes & connections:** local processes, PIDs, TCP/UDP endpoints, process/connection traffic via ETW on Windows or the optional bpftrace collector on Linux (subject to permissions and event availability).
- **Network intelligence:** optional PTR reverse DNS, RDAP network registration, process executable metadata.
- **Browser Intelligence:** optional local browser bridge for Chrome, Edge, Brave, Opera and Firefox; open tabs, titles, URL origins and observable tab transfer counters. Tor tabs are not collected.
- **Threat Intelligence:** local IOC/IP/CIDR matching; manual online IP reputation via VirusTotal and AbuseIPDB (API keys required), report counts, confidence data and heuristic prioritization.
- **ETW diagnostics:** an expandable Windows session check, an eight-second event test and a restart limited to this instance's own session.
- **Cyber map and globe:** separate Cloudflare Radar and DShield views, with optional online street detail.
- **Neon / Noir Neon** appearance modes.

## Administratorrechte bei der Messung (Windows und Linux)

| | Windows 11 x64 | Linux x64 (Kali Linux) |
| --- | --- | --- |
| **Adapterwerte** | Download, Upload und Paketraten benötigen keine ETW-Freigabe. | Adapterwerte stehen auch ohne Linux-Messdienst zur Verfügung. |
| **Prozesse, Ziele und Dienste** | Die App nutzt **Event Tracing for Windows (ETW)**. Kann sie die ETW-Sitzung nicht starten, THES4INTWIRE schließen und per **Als Administrator ausführen** neu öffnen. Unter **Prozesse & Verbindungen → ETW-Diagnose & Funktionstest** lassen sich Status und Ereignisempfang prüfen. Ein erhöhter Start garantiert noch nicht, dass die Sitzung Ereignisse liefert. | Die App nutzt einen lokalen **bpftrace/eBPF-Messdienst** statt ETW. THES4INTWIRE **normal und ohne `sudo`** öffnen. Unter **Übersicht → Linux-Messdienst starten** den Administrator-Dialog von Polkit bestätigen. Nur der Dienst erhält erhöhte Rechte und erfasst TCP-/UDP-Metadaten des eigenen Benutzerkontos, keine Paket-Nutzdaten. |
| **Beenden** | Mit **Messung stoppen** wird die eigene ETW-Sitzung beendet. | **Linux-Messdienst stoppen** beendet den per App gestarteten Dienst. Kein Autostart und kein gespeichertes Admin-Passwort. |

Ein installierter Linux-Messdienst benötigt `bpftrace`, einen kompatiblen Kernel mit BTF und für den grafischen Dialog einen Polkit-Agenten in der Desktop-Sitzung. Fehlt der Dialog, kann bei installiertem Linux-Paket der Dienst im Terminal mit `sudo /usr/libexec/thes4intwire-kali-traffic` gestartet werden; danach die Messung in der normal gestarteten App aktivieren. Den manuell gestarteten Dienst beendet `Strg+C` im Terminal. Auf Arbeitsgeräten immer die eigenen IT-Richtlinien beachten.

## Windows installation
**Portable:** Download and run `THES4INTWIRE-v1.24.14-beta.1-Windows-x64.exe` from the linked prerelease. It is the portable program, not an installer.

Windows 11 x64 is the primary target. Microsoft Edge WebView2 Runtime is required. Some network measurement features may need elevated privileges or may be unavailable depending on the Windows ETW session state. Unsigned builds can trigger Windows security warnings: inspect the source of the download and hash before running. Respect workplace device policies.

## Linux installation

Download **[THES4INTWIRE-v1.24.14-beta.1-Linux-x64.deb](../../releases/download/v1.24.14-beta.1/THES4INTWIRE-v1.24.14-beta.1-Linux-x64.deb)**. From the download directory:

```bash
sudo apt install ./THES4INTWIRE-v1.24.14-beta.1-Linux-x64.deb
```

This beta targets **Kali Linux Rolling x64** and requires glibc 2.39 or newer. Ubuntu compatibility has not been verified. This package replaces the private **THES4INTWIRE Kali Lab** package if installed. Stop any manually launched Kali Lab collector before trying the new one. The desktop app does not need elevated privileges; see the measurement permissions section above. Windows Credential Manager and Windows ETW do not apply on Linux; Linux API credentials are session-only.

### Browser bridge
The desktop app functions without extensions. For live tab lists and observed transfer data, use the optional, separately distributed browser bridge from the [release assets](../../releases). See [setup instructions](docs/BROWSER-SETUP-DE.md) and [traffic measurement limits](docs/TAB-TRAFFIC-DE.md). Chromium variants need the browser debugger permission and may display a browser debugging warning; Firefox has its own installation path. Extension source files are included because the browser loads them directly, **not** because the desktop code is open source.

## Privacy and security
- Local adapter/process monitoring and local IOC matching do not require a cloud account.
- Browser tab titles, normalized addresses and counters are transmitted to a service bound to `127.0.0.1`; browser pairing is required. The bridge requires browser-level permissions. Do not install it on untrusted/shared machines without reviewing permissions.
- **On-demand external lookups:** RDAP/PTR may query external network services or DNS; VirusTotal/AbuseIPDB receive queried public IPs **only** when you initiate those checks. Radar, VirusTotal and AbuseIPDB credentials can optionally be saved per Windows user in Windows Credential Manager.
- Suspicious ratings are **signals**, not proof of maliciousness. No match is **not proof of safety**. The 0–100 indicator is a heuristic, not a malware probability.
- Browser transfer statistics are **observed browser-side bytes**, not full TCP/TLS on-wire usage and cannot always be reconciled with ETW process traffic.

More: [reputation setup](docs/REPUTATION-SETUP-DE.md) · [IOC analysis](docs/THREAT-INTELLIGENCE-DE.md).

## Support
Use [Issues](../../issues) to report problems. Do **not** share API keys, private IP inventories, browser URLs, system usernames or other sensitive data. See [SECURITY.md](SECURITY.md) for private security reports.

## Licensing
© 2026 TheS4int. THES4INTWIRE desktop is proprietary freeware; see [LICENSE.txt](LICENSE.txt) for proposed use terms. No desktop source-code license is granted. Third-party dependencies and browser platform components retain their respective licensing obligations. The author should review license terms and third-party notices before publishing.
