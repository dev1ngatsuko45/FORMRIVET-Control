# Sicherheit und Schutz eigener Daten

- Nur eigenständige, neu erstellte Konfigurationen verwenden. `.env`, WLAN-Zugangsdaten, Sitzungsschlüssel, Zertifikatsschlüssel, reale IP-Adressen, Flash-Backups und Filamentdatenbanken niemals committen.
- Kein Drucker-, Spoolman-, SSH- oder VNC-Port direkt ins Internet freigeben. Spoolman im geschützten LAN betreiben.
- Firmware nur für die nach Datenblatt verifizierte Boardrevision bauen und auf einem separaten, passenden Testgerät prüfen. Vor Arbeiten Drucker in den Leerlauf bringen und eigene Backups erstellen.
- Keine ungeprüfte Waagenverkabelung anschließen. Versorgung und Logikpegel des Moduls vor Einschalten prüfen. Siehe Firmware-Dokumentation.
- Sicherheitslücken nicht mit Zugangsdaten, Adressen oder reproduzierbaren privaten Live-Zugängen in öffentliche Issues schreiben. Nutze eine private Meldemöglichkeit des Repository-Inhabers, soweit eingerichtet.
- Fernzugriff zur Web-App erst nach verfügbarer Community-Version und bestandener lokaler Authentifizierungsprüfung konfigurieren.
