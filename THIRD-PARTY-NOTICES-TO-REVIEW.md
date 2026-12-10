# Hinweise zu Drittanbieter-Komponenten · vor Veröffentlichung prüfen

THES4INTWIRE nutzt Rust, Tauri 2, JavaScript-Abhängigkeiten und Browser-Schnittstellen. Die Drittanbieter-Komponenten behalten ihre jeweiligen Lizenzen. Die Desktop-Anwendung selbst ist proprietär.

**Für die Veröffentlichung:** Erstelle und prüfe eine Komponenten- und Lizenzliste (SBOM) aus dem privaten Rust-/Node-Projekt und liefere erforderliche Lizenzhinweise mit der Distribution. Dieses Repository enthält derzeit kein verifiziertes vollständiges Verzeichnis. Prüfe auch die Rechte an mitgelieferten Symbolen und Bannern.

Für die interne Bestandsaufnahme eignen sich beispielsweise `cargo license`, `cargo about` und `npm ls --all` mit anschließender Lizenzprüfung. Automatisierte Ausgaben ersetzen keine vollständige Prüfung.
