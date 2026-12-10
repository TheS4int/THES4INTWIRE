# Datenschutzhinweise (v1.24.14 Beta 1)

Die grundlegende Messung läuft auf deinem Gerät. Beim lokalen Abgleich mit Indikatorlisten werden beobachtete Adressen nicht an Online-Reputationsdienste übertragen.

## Optionale Funktionen

- **Namens- und Netzabfragen:** PTR fragt die eingerichteten DNS-Resolver ab. RDAP fragt öffentliche Registrierungsdienste ab.
- **IP-Reputation:** Bei einer manuell ausgelösten Abfrage erhalten VirusTotal oder AbuseIPDB die ausgewählte öffentliche IP und den eigenen API-Schlüssel für diesen Dienst. Für Verarbeitung und Aufbewahrung beim Anbieter gelten dessen Hinweise.
- **Browser-Brücke:** Die Erweiterung überträgt Tab-Metadaten und beobachtete Messwerte an den kopplungsgeschützten lokalen Dienst unter `127.0.0.1:38471`. Berechtigungen unterscheiden sich je nach Browser; in Chromium-Browsern kann beim Debugger-Zugriff ein Browser-Hinweis erscheinen.
- **Kartenquellen:** Cloudflare Radar und DShield sind getrennte Online-Datenquellen. Die optionale Straßenebene lädt Kartendaten erst nach Freigabe.
- **API-Schlüssel:** Radar-, VirusTotal- und AbuseIPDB-Schlüssel bleiben ohne gewählte Speicherung auf die Sitzung beschränkt. Unter Windows können sie optional pro Benutzer in der Windows-Anmeldeinformationsverwaltung gespeichert werden. Diese Ausgabe bietet unter Linux keine dauerhafte Schlüsselspeicherung. Beachte die Diagnoseeinstellungen der Laufzeitumgebung und des Betriebssystems.

Diese Hinweise beschreiben das Verhalten der Anwendung. Sie sind keine Aussage zur Speicherdauer bei Drittanbietern und keine auditierte Datenschutzgarantie.
