<p align="center"><img src="assets/thes4intwire-banner.png" alt="THES4INTWIRE – Netzwerküberwachung" width="100%"></p>

# THES4INTWIRE

**Netzwerkverkehr, Browser-Aktivität und Sicherheitsanalyse für Windows und Linux** · von **TheS4int**

![Version](https://img.shields.io/badge/version-1.24.14--beta.1-555555) ![Öffentliche Beta](https://img.shields.io/badge/Status-%C3%B6ffentliche%20Beta-orange) ![Windows](https://img.shields.io/badge/Windows-11-555555) ![Linux](https://img.shields.io/badge/Linux-Kali%20Rolling-555555) ![Kostenlos](https://img.shields.io/badge/Nutzung-kostenlos-333333)

THES4INTWIRE zeigt, welche Apps und Ziele zu deinem Netzwerkverkehr beitragen. Die Desktop-Anwendung basiert auf Rust und Tauri 2. Sie ist kostenlos, ihr Quellcode bleibt privat. Dieses Repository enthält die Dokumentation, Projektgrafiken und die separat verfügbare Browser-Erweiterung.

**[Download v1.24.14 Beta 1 (Windows und Linux)](../../releases/tag/v1.24.14-beta.1)** · **[Bedienungsanleitung](BEDIENUNGSANLEITUNG.md)** · [Änderungsprotokoll](CHANGELOG.md) · [Browser-Brücke einrichten](docs/BROWSER-SETUP-DE.md) · [Sicherheit](SECURITY.md)

**Öffentliche Beta:** Die Anwendung wird aktiv weiterentwickelt. Fehlerberichte mit nachvollziehbaren Schritten helfen dabei, Probleme einzugrenzen und zu beheben.

## Was du mit THES4INTWIRE machen kannst

| Bereich | Was du siehst und wofür es nützlich ist |
| --- | --- |
| **Live-Übersicht** | Wähle den Netzwerkadapter und beobachte Download, Upload, Paketraten und Verlauf. Minifenster und Taskleistenbereich halten die wichtigsten Werte sichtbar. |
| **Prozesse, Ziele und Dienste** | Sieh nach, welcher Prozess eine Verbindung nutzt und welche IP-Adresse sowie welcher TCP- oder UDP-Port dahinterstehen. Die Zuordnung benötigt ETW unter Windows oder den optionalen Linux-Messdienst. Adapterwerte und Prozesswerte können voneinander abweichen. |
| **Verbindungsdetails** | Ergänze eine IP-Adresse optional per PTR um einen Hostnamen und per RDAP um Informationen zur Netzregistrierung. Prüfe bei Bedarf Metadaten der Prozessdatei. |
| **Browser-Brücke** | Die optionale Erweiterung für Chrome, Edge, Brave, Opera oder Firefox ordnet beobachtete Übertragungen einzelnen Tabs zu. Die Werte erfassen nicht alle TCP- oder TLS-Bytes. Tor-Tabs werden nicht erfasst. |
| **Sicherheitsanalyse** | Gleiche IPs und Netzbereiche lokal mit Indikatorlisten ab. Öffentliche IPs kannst du manuell über VirusTotal oder AbuseIPDB prüfen. Bewertung und Fundzahlen sind Hinweise, keine Beweise für einen Angriff oder Unbedenklichkeit. |
| **Cyberkarte und Erdkugel** | Betrachte Cloudflare-Radar-Statistiken und DShield-Meldungen in getrennten Ebenen. Die einblendbaren Online-Straßen dienen der Orientierung. Ein markiertes Land ist kein Nachweis eines laufenden Angriffs; Straßen sind keine präzisen Angriffspunkte. |
| **ETW-Diagnose unter Windows** | Prüfe Sitzungsstatus und Ereignisempfang, starte einen achtsekündigen Funktionstest oder starte nur die eigene ETW-Sitzung dieser Programminstanz neu. |

## Schnellstart

1. Starte die passende Ausgabe und wähle in der Übersicht deinen Netzwerkadapter. Download und Upload lassen sich auch ohne erweiterte Prozessmessung beobachten.
2. Wenn du wissen willst, welche Prozesse, Ziele und Dienste den Verkehr verursachen, aktiviere die zur Plattform passende Messung. Die Rechte unterscheiden sich wie unten beschrieben.
3. Richte die Browser-Brücke oder Online-IP-Abfragen nur ein, wenn du diese Funktionen benötigst.

## Administratorrechte bei der Messung (Windows und Linux)

| | Windows 11 x64 | Linux x64 (Kali Linux) |
| --- | --- | --- |
| **Adapterwerte** | Download, Upload und Paketraten benötigen keine ETW-Freigabe. | Adapterwerte stehen auch ohne Linux-Messdienst zur Verfügung. |
| **Prozesse, Ziele und Dienste** | Die App nutzt **Event Tracing for Windows (ETW)**. Kann sie die ETW-Sitzung nicht starten, THES4INTWIRE schließen und per **Als Administrator ausführen** neu öffnen. Unter **Prozesse & Verbindungen → ETW-Diagnose & Funktionstest** lassen sich Status und Ereignisempfang prüfen. Ein erhöhter Start garantiert noch nicht, dass die Sitzung Ereignisse liefert. | Die App nutzt einen lokalen **bpftrace/eBPF-Messdienst** statt ETW. THES4INTWIRE **normal und ohne `sudo`** öffnen. Unter **Übersicht → Linux-Messdienst starten** den Administrator-Dialog von Polkit bestätigen. Nur der Dienst erhält erhöhte Rechte und erfasst TCP-/UDP-Metadaten des eigenen Benutzerkontos, keine Paket-Nutzdaten. |
| **Beenden** | Mit **Messung stoppen** wird die eigene ETW-Sitzung beendet. | **Linux-Messdienst stoppen** beendet den per App gestarteten Dienst. Kein Autostart und kein gespeichertes Admin-Passwort. |

Ein installierter Linux-Messdienst benötigt `bpftrace`, einen kompatiblen Kernel mit BTF und für den grafischen Dialog einen Polkit-Agenten in der Desktop-Sitzung. Fehlt der Dialog, kann bei installiertem Linux-Paket der Dienst im Terminal mit `sudo /usr/libexec/thes4intwire-kali-traffic` gestartet werden; danach die Messung in der normal gestarteten App aktivieren. Den manuell gestarteten Dienst beendet `Strg+C` im Terminal. Auf Arbeitsgeräten immer die eigenen IT-Richtlinien beachten.

## Installation unter Windows

Lade im [Beta-Release](../../releases/tag/v1.24.14-beta.1) die Datei `THES4INTWIRE-v1.24.14-beta.1-Windows-x64.exe` herunter und starte sie direkt. Ein Installer ist nicht nötig.

Hauptziel ist Windows 11 x64. Die Microsoft Edge WebView2 Runtime wird benötigt. Die EXE ist nicht digital signiert; Windows kann deshalb eine Warnung anzeigen. Prüfe den Download-Ursprung und die SHA-256-Prüfsumme in den Versionshinweisen. Beachte auf Arbeitsgeräten die geltenden IT-Richtlinien.

## Installation unter Linux

Lade [THES4INTWIRE-v1.24.14-beta.1-Linux-x64.deb](../../releases/download/v1.24.14-beta.1/THES4INTWIRE-v1.24.14-beta.1-Linux-x64.deb) herunter. Führe im Download-Ordner aus:

```bash
sudo apt install ./THES4INTWIRE-v1.24.14-beta.1-Linux-x64.deb
```

Die Beta richtet sich an **Kali Linux Rolling x64** und benötigt glibc ab 2.39. Ubuntu wurde nicht geprüft. Das Paket ersetzt gegebenenfalls das private Kali-Lab-Paket. Beende einen zuvor manuell gestarteten Kali-Lab-Messdienst, bevor du den neuen Dienst ausprobierst. Die Desktop-App startest du ohne `sudo`. ETW und die Windows-Anmeldeinformationsverwaltung stehen unter Linux nicht zur Verfügung; API-Schlüssel gelten dort nur für die Sitzung.

## Datenschutz und Grenzen

- **Lokal:** Adapter- und Prozessmessung sowie der Abgleich mit lokalen Indikatorlisten benötigen kein Cloud-Konto. Die optionale Browser-Brücke überträgt Tabtitel, normalisierte Adressen und Zähler nur an den gekoppelten lokalen Dienst auf `127.0.0.1`. Chromium-Browser können wegen der Debugger-Berechtigung einen Hinweis anzeigen. Firefox hat einen eigenen Installationsweg.
- **Online bei Nutzung:** PTR und RDAP können externe Netz- oder DNS-Dienste anfragen. VirusTotal und AbuseIPDB erhalten die ausgewählte öffentliche IP bei einer bewusst ausgelösten Abfrage. API-Schlüssel für Radar, VirusTotal und AbuseIPDB lassen sich unter Windows optional in der Windows-Anmeldeinformationsverwaltung getrennt speichern.
- **Einordnung:** Ein fehlender Treffer ist keine Entwarnung. Der Wert von 0 bis 100 dient der groben Priorisierung und gibt keine Wahrscheinlichkeit für Schadsoftware an. Tab-Zähler lassen sich nicht immer mit den ETW-Prozesswerten abgleichen.

Mehr dazu: [Browser-Brücke einrichten](docs/BROWSER-SETUP-DE.md) · [Grenzen der Tab-Messung](docs/TAB-TRAFFIC-DE.md) · [IP-Reputation einrichten](docs/REPUTATION-SETUP-DE.md) · [Sicherheitsanalyse](docs/THREAT-INTELLIGENCE-DE.md).

## Fehler melden

Nutze [Issues](../../issues) für Fehlerberichte. Gib die Version und die Schritte zum Nachstellen an. Veröffentliche keine API-Schlüssel, privaten IP-Listen, Browser-Adressen oder Benutzernamen. Für vertrauliche Meldungen siehe [Sicherheitshinweise](SECURITY.md).

## Lizenz

© 2026 TheS4int. Die Desktop-Anwendung ist proprietäre Freeware; siehe [Nutzungsbedingungen](LICENSE.txt). Die Dateien der Browser-Erweiterung liegen vor, weil der Browser sie direkt lädt. Daraus folgt keine Freigabe des Desktop-Quellcodes. Lizenzpflichten für Drittanbieter-Komponenten bleiben bestehen.
