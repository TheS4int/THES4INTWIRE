# Änderungsprotokoll

## v1.24.14 Beta 1 · Windows und Kali Linux x64 (öffentliche Vorabversion)

- **Windows:** Ausklappbarer ETW-Funktionstest mit Sitzungsstatus, Hinweis zu Administratorrechten und Neustart nur der eigenen Sitzung. Der gemeldete Ausfall von ETW-Ereignissen ist nicht als behoben bestätigt.
- **Kali Linux:** Erste öffentliche x64-Ausgabe als `.deb`. Der optionale lokale bpftrace/eBPF-Messdienst erfasst TCP-/UDP-Metadaten des eigenen Kontos. Nur der Dienst benötigt erhöhte Rechte.
- **Übersicht:** Überarbeitete Verkehrsanzeige, lokale Warnungen und Prozessverlauf.
- **Karte:** Zoombare Cyberkarte und Erdkugel mit DShield-Länderansicht sowie optionalen Online-Straßen.
- **API-Schlüssel:** Unter Windows lassen sich Schlüssel für Cloudflare Radar, VirusTotal und AbuseIPDB optional in der Windows-Anmeldeinformationsverwaltung ablegen. Unter Linux gelten sie in dieser Ausgabe nur für die Sitzung.

## v1.24.0 · IP-Reputation (Freigabekandidat, 12.11.2026)

- Manuelle IP-Reputationsabfragen bei VirusTotal und AbuseIPDB mit den verfügbaren Meldedaten.
- Ein ausdrücklich als Heuristik gekennzeichneter Wert von 0 bis 100. Er ist von bestätigten Sicherheitsbefunden zu unterscheiden.
- Lokaler Abgleich von IPs und Prozessen mit Beobachtungslisten bleibt erhalten. Die Browser-Brücke, beobachtete Tab-Zähler und beide Neon-Designs sind weiterhin enthalten.

## v1.23.0 · Übertragungen pro Browser-Tab

- Beobachtete Sende- und Empfangswerte je Tab ergänzt. Die verfügbaren Messwerte unterscheiden sich je nach Browser.

## v1.22.0 · Lokaler Indikatorabgleich

- Lokaler Abgleich von IPs und CIDR-Bereichen mit einer Beobachtungsliste und Zuordnung zu Prozessen.

## v1.21.0 · Browser-Brücke

- Lokale Browser-Erweiterung für Chromium-Browser und Firefox angebunden.

## v1.20.0 · Prozesserkennung

- Abfrage von Anwendungsmetadaten ergänzt.

## v1.19.0 · Verbindungsdetails

- RDAP-Abfragen zum registrierten Netzinhaber ergänzt und die Verwaltung der ETW-Sitzung verbessert.

## Frühere Versionen

- PTR-Auflösung, ETW-Verkehr pro Prozess und Ziel, Verbindungsliste, zwei Designs und Live-Adapterwerte.

Das ist die Übersicht für Anwender, kein Nachweis einer vollständigen Sicherheitsprüfung.
