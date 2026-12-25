# FORMRIVET Control

**Ein modulares DIY-Kontrollzentrum für den 3D-Drucker und die Filamentverwaltung.**

[Nachbau-Anleitung (PDF)](FORMRIVET-Community-Nachbau-Guide.pdf) · [Anleitung im Browser](FORMRIVET-Community-Nachbau-Guide.md) · [Aktueller Prüfstand](RELEASE-PRUEFUNG.md) · [Änderungen](CHANGELOG.md)

**[Komplettes RC1-Nachbaupaket herunterladen (.zip)](FORMRIVET-Control-GitHub-RC1.zip)** — enthält den Firmware-Quellcode R2/R3, die CAD- und Druckdateien, Spoolman-Vorlage und sämtliche komponentenspezifischen Anleitungen. Entpacke die ZIP vor Installation.

> **RC1 – Quellcode-Vorabversion:** Firmware R2/R3, Gehäuse und Spoolman-Vorlage. Kein universeller Flash-Build, keine freigegebene HX711-BLE-Kalibrierung, noch kein Web-App-Quellpaket. Keine Daten oder Zugänge einer bestehenden Installation. Die Anleitung benennt den Prüfstand je Funktion.

## Ergänzende Qualitätssicherung (RC2 in Arbeit)

1. Lade das RC1-Nachbaupaket oben herunter und entpacke es.
2. Lade die **[QA-Ergänzung (.zip)](FORMRIVET-RC2-QA-Ergaenzung.zip)** herunter. Sie enthält reproduzierbare Regressionstests, Prüfprotokolle, Archivprüfer, Web-App-Setup und eine Hardware-Abnahme-Checkliste. Entpacke die ergänzenden Verzeichnisse in den RC1-Projektordner; siehe `qa/README.md`.
3. Beide Firmwarevarianten wurden mit ESP-IDF 6.0.1 erfolgreich kompiliert und passen in die ESP32-S3-App-Partition. Der erste CI-Lauf hielt die BIN-Dateien wegen eines Credential-Signals zurück. Der [aktuelle Build- und Sicherheitsprüfstand](https://github.com/dev1ngatsuko45/FORMRIVET-Control/actions/workflows/formrivet-build.yml) ist hier nachvollziehbar. Kein freigegebener, hardwaregeprüfter Flash-Build.
4. 20 Python-Testmethoden, portable UI-Tests für R2/R3, ACE-/Spoolman-Tests und R3-HX711-Logik bestanden. Der vollständige Web-App-Quellcode, HTTPS-End-to-End-Test und reale Hardware-Abnahme stehen noch aus.

**Netzsicherheit:** R2/R3 nutzen lokales VNC/RFB ohne eigene Anmeldung und Verschlüsselung sowie lokale HTTP-Dienste. Nur im vertrauenswürdigen, möglichst isolierten LAN betreiben; keine direkte Internetfreigabe. Die Prüfungen sind keine vollständige Sicherheitszertifizierung.

## Was macht das Projekt?

- ESP32-S3-Touchdisplay: Druckfortschritt, Temperaturen, Originaldisplay über Rinkhals, Filamentdaten, Uhr, Timer/Wecker, Radio, optional Wetter und Sprache.
- Spoolman als zentrale Filamentverwaltung; optional SpoolKid für iPhone und NFC.
- Druckbares 4-Zoll-Gehäuse inklusive STEP, STL und 3MF.
- Zwei optionale Waagenwege: integrierter HX711 (experimenteller R3-Stand) oder eigenständige SpoolmanScale.
- Perspektivisch: mobiles Dashboard mit eigenem abgesichertem Gateway. Der Export ist noch nicht verfügbar.

## So baust du es nach – in dieser Reihenfolge

| Schritt | Aufgabe | Anleitung / Material |
|---|---|---|
| 0 | Einkaufsliste und Kompatibilität | [Kompletter Guide](FORMRIVET-Community-Nachbau-Guide.md#2-einkaufsliste), [Referenzdisplay-Datenblatt](https://www.lcdwiki.com/4.0inch_ESP32-S3_Display), [Bezugsmöglichkeit](https://www.benselectronics.nl/products/esp32-s3-4-inch-ips-touch-display-module-es3c40p) |
| 1 | Drucker sichern, Rinkhals installieren und lokal testen | [Rinkhals-Anleitung](https://rinkhals-community.github.io/Rinkhals/), [Rinkhals-Releases](https://github.com/rinkhals-community/Rinkhals/releases), [Guide: Rinkhals](FORMRIVET-Community-Nachbau-Guide.md#3-drucker-rinkhals-vorbereiten) |
| 2 | Spoolman einrichten und eine Testrolle anlegen | [Startvorlage](FORMRIVET-Control-GitHub-RC1.zip), [Spoolman-Projekt](https://github.com/Donkie/Spoolman), [Installationsanleitung](https://github.com/Donkie/Spoolman/wiki/Installation), [SpoolKid](https://github.com/marko-p/SpoolKid) |
| 3 | ESP32-S3 vorbereiten, R2 bauen, auf separatem kompatiblem Gerät prüfen | [Firmware und Build-Anleitung](FORMRIVET-Control-GitHub-RC1.zip), [ESP-IDF](https://developer.espressif.com/esp-idf/), [Prüfbericht](FORMRIVET-Control-GitHub-RC1.zip) |
| 4 | Gehäuse drucken und spannungsfrei montieren | [Gehäuse-README](FORMRIVET-Control-GitHub-RC1.zip), [3MF](FORMRIVET-Control-GitHub-RC1.zip), [Montage-PDF](FORMRIVET-Control-GitHub-RC1.zip) |
| 5 | Optional: eine der zwei Waagen wählen | [Waagenvergleich](#zwei-optionale-waagen), [HX711-Experiment](FORMRIVET-Control-GitHub-RC1.zip), [SpoolmanScale](https://github.com/Niko11111/SpoolmanScale) |
| 6 | Optional: Web-App und Gateway | [Architektur und Sicherheitsanforderungen](FORMRIVET-Community-Nachbau-Guide.md#6-optional-mobiles-dashboard); **Quelle noch ausstehend** |
| 7 | Abnahme und Fehlersuche | [Testliste](FORMRIVET-Community-Nachbau-Guide.md#7-checkliste-und-hilfe-bei-problemen), [Sicherheit](SECURITY.md) |

**Starte mit R2 und ohne Waage.** So lassen sich Fehler besser eingrenzen. Führe erst nach erfolgreichem lokalem Test weitere Integrationen durch. Drucker-Firmware nur kompatibel installieren, Drucker im Leerlauf, Backup vorher anlegen. Kein direktes Freigeben von Drucker-, VNC- oder Spoolman-Ports ins Internet.

## Hardware und 3D-Druck

![CAD-Ansichten der neutralen Schraubvariante](Gehaeuse-Ansichten.png)

Referenz: LCDWIKI ES3C40P, 4 Zoll, ESP32-S3, kapazitiver Touch, 16 MB Flash und 8 MB PSRAM. Platinenrevision, Controller und Maße vor Kauf abgleichen. Das Gehäuse ist digital geslicet, aber seine Passform wurde nicht für jede Platinenrevision physisch bestätigt. Details und Bezugsmöglichkeiten stehen im Guide.

## Zwei optionale Waagen

| | Waage A: direkt am FORMRIVET | Waage B: separate SpoolmanScale |
|---|---|---|
| Aufbau | 5-kg-Wägezelle, HX711, Plattform, Leitungen, 3,3-V-Logik | eigenes Display, Wägezelle, ADC, NFC, Gehäuse |
| Software | R3-HX711 experimentell; geplante BLE-Verbindung zu SpoolKid | eigenständiges Open-Source-Projekt, Spoolman-Netzwerkverbindung |
| Links | [Kit mit Plattform](https://pmdway.com/products/5kg-load-cell-and-hx711-load-cell-amplifier-with-scales-platform?variant=43924549828770) · [HX711-Dokumentation](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide) · [Prüfstand](FORMRIVET-Control-GitHub-RC1.zip) | [Stückliste & Montage](https://github.com/Niko11111/SpoolmanScale/blob/main/BUILDING.md) · [deutscher Guide](https://niko11111.github.io/SpoolmanScale-Docs/de/) · [Web-Flasher](https://niko11111.github.io/SpoolmanScale/) |

Die Waage A ist noch nicht durch eine erfolgreiche reale Kalibrierung und Kopplung bestätigt. Waage B bleibt ein separates Projekt. Für einen einfacheren Einstieg kannst du den Bestand auch ohne zusätzliche Waage pflegen.

## Ordnerübersicht nach dem Entpacken der ZIP

```text
FORMRIVET-Control/
├── README.md
├── FORMRIVET-Community-Nachbau-Guide.md / .pdf
├── FORMRIVET-Firmware-Community/
│   ├── R2-Standard/                 # empfohlener Quellstand
│   └── R3-HX711-Experimentell/       # zusätzliche Waagenlogik
├── FORMRIVET-GEHAEUSE/               # 3MF, STEP, STL, Anleitung
├── spoolman/                        # Compose-Vorlage
├── CHANGELOG.md
├── SECURITY.md
└── RELEASE-PRUEFUNG.md
```

## Quellen und Lizenzhinweise

FORMRIVET ist ein unabhängiges DIY-Projekt und kein offizielles Produkt von Anycubic, Rinkhals, Spoolman oder SpoolKid. Der Firmware-Unterbau stammt aus [XiaoZhi ESP32](https://github.com/78/xiaozhi-esp32). Die upstream-Lizenztexte in den Quellordnern gelten unverändert; weitere Informationen: [Herkunft & Weitergabe](FORMRIVET-Control-GitHub-RC1.zip). Die jeweiligen eigenständigen Projekte sind über ihre offiziellen Quellen verlinkt. **Eigene FORMRIVET-Bestandteile: nur nicht-kommerziell** — Software unter PolyForm Noncommercial 1.0.0, Guide und CAD unter CC BY-NC 4.0. Details und offizielle Lizenztexte: [LICENSE.md](LICENSE.md). Fremdlizenzen bleiben unverändert.

## Status und Feedback

RC1 enthält ausschließlich nachvollziehbare Quell- und Konstruktionsstände. Kein vorgeblicher vollständiger Flash-Build. Fehlerberichte sollten Boardrevision, Versionsnummer, Schritte und bereinigte Fehlermeldungen enthalten, **niemals Zugangsdaten, IP-Adressen oder personenbezogene Daten**. Siehe [Mitwirken](CONTRIBUTING.md).
