# Release-Prüfung

## Checkliste vor dem Teilen
- [ ] Keine persönlichen Zugangsdaten, WLAN-Informationen oder private Geräteadressen.
- [ ] Keine persönlichen URLs, Tunnel, Zugangscookies oder Live-Daten.
- [ ] Keine Produktionskonfiguration, Flash-Dumps, Logs, Datenbank oder Git-Historie.
- [ ] Alle enthaltenen Quelldateien, Abhängigkeiten und Assets mit Herkunft/Lizenz versehen.
- [ ] Nur tatsächlich geprüfte Firmware-Dateien als flashbar kennzeichnen.
- [ ] Experimentelle HX711-Anbindung und noch fehlende reale Hardwaretests eindeutig benennen.
- [ ] Keine Veröffentlichung der privaten FORMRIVET-Instanz; nur unabhängiger Nachbau.

## Installation durch Nachbauer
- Zu installierende Hardware mit dem Datenblatt abgleichen.
- Vorhandene Firmware sichern, erst dann im Leerlauf installieren.
- Funktion zuerst lokal und ohne Druckbewegung prüfen.
- Live-/Offline-Zustände testen und Grenzfälle (Verbindungsverlust, falsche Zugangsdaten) beobachten.
- Fernzugriff nur auf die authentifizierte Schnittstelle beschränken.
- Waage tarieren und mit einer bekannten Referenzmasse prüfen, erst danach Bestandsdaten ändern.
