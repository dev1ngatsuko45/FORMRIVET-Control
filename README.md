# FORMRIVET Control

**Ein modulares DIY-Kontrollzentrum für den 3D-Drucker und die Filamentverwaltung.**

**[Komplettes RC2-Nachbaupaket herunterladen (.zip)](https://github.com/dev1ngatsuko45/FORMRIVET-Control/releases/download/v0.1.0-rc.2/FORMRIVET-Control-Community-RC2.zip)** · [Release RC2 und Einzeldownloads](https://github.com/dev1ngatsuko45/FORMRIVET-Control/releases/tag/v0.1.0-rc.2) · [Aktualisierte Anleitung im Browser](FORMRIVET-Community-Nachbau-Guide-RC2.md)

> **RC2 – Community-Vorabversion:** Firmware R2/R3 einschließlich kompilierten, nicht hardwaregeprüften Kandidaten, Gehäuse, Spoolman-Vorlage, Web-App/Gateway und Ergänzungsprüfungen. Keine Daten oder Zugänge einer bestehenden Installation. Die Anleitung benennt den Prüfstand je Funktion.

## Schnellstart

1. Komplettes RC2-Paket herunterladen und `START-HIER-RC2.md` öffnen. Die Teilarchive sind enthalten und zusätzlich einzeln in der Release-Seite verfügbar.
2. In der aktualisierten Anleitung stehen Hardware, Einkaufsliste mit direkten Links, Rinkhals, Spoolman, SpoolKid, beide Waagenwege und Web-App chronologisch erklärt.
3. Beide Firmwarevarianten wurden mit ESP-IDF 6.0.1 erfolgreich kompiliert, strukturell geprüft und passen in die ESP32-S3-App-Partition. [Erfolgreicher CI-Lauf 2/2](https://github.com/dev1ngatsuko45/FORMRIVET-Control/actions/runs/51805833418); Original-Archiv-SHAs und 10/10 Segment-SHAs stimmen. Kein freigegebener, hardwaregeprüfter Flash-Build.
4. 20 Python-Testmethoden, portable UI-/ACE-/Spoolman-/HX711-Hosttests und cJSON-Tests bestanden. Web-App/Gateway: 17/17 automatisierte Tests einschließlich lokalem HTTPS-End-to-End-Test mit synthetischen Geräten. Physische Hardware-Abnahme und echter Fernzugriff bleiben offen.

Das [unveränderte RC1-Paket](FORMRIVET-Control-GitHub-RC1.zip), die [historische RC1-PDF](FORMRIVET-Community-Nachbau-Guide.pdf) sowie die [QA-Ergänzung](FORMRIVET-RC2-QA-Ergaenzung.zip) bleiben als Grundlage und Referenz verfügbar.

**Netzsicherheit:** R2/R3 nutzen lokales VNC/RFB ohne eigene Anmeldung und Verschlüsselung sowie lokale HTTP-Dienste. Nur im vertrauenswürdigen, möglichst isolierten LAN betreiben; keine direkte Internetfreigabe. Die Prüfungen sind keine vollständige Sicherheitszertifizierung.

## Was macht das Projekt?

- ESP32-S3-Touchdisplay: Druckfortschritt, Temperaturen, Originaldisplay über Rinkhals, Filamentdaten, Uhr, Timer/Wecker, Radio, optional Wetter und Sprache.
- Spoolman als zentrale Filamentverwaltung; optional SpoolKid für iPhone und NFC.
- Druckbares 4-Zoll-Gehäuse inklusive STEP, STL und 3MF.
- Zwei optionale Waagenwege: integrierter HX711 (experimenteller R3-Stand) oder eigenständige SpoolmanScale.
- Optional: mobiles Dashboard mit eigenem abgesichertem Gateway, neutraler Quellstand und Testanleitung in RC2.

## So baust du es nach – in dieser Reihenfolge

| Schritt | Aufgabe | Anleitung / Material |
|---|---|---|
| 0 | Einkaufsliste und Kompatibilität | [Kompletter Guide](FORMRIVET-Community-Nachbau-Guide-RC2.md#2-einkaufsliste), [Referenzdisplay-Datenblatt](https://www.lcdwiki.com/4.0inch_ESP32-S3_Display), [Bezugsmöglichkeit](https://www.benselectronics.nl/products/esp32-s3-4-inch-ips-touch-display-module-es3c40p) |
| 1 | Drucker sichern, Rinkhals installieren und lokal testen | [Rinkhals-Anleitung](https://rinkhals-community.github.io/Rinkhals/), [Rinkhals-Releases](https://github.com/rinkhals-community/Rinkhals/releases), [Guide: Rinkhals](FORMRIVET-Community-Nachbau-Guide-RC2.md#3-drucker-rinkhals-vorbereiten) |
| 2 | Spoolman einrichten und eine Testrolle anlegen | [Startvorlage](FORMRIVET-Control-GitHub-RC1.zip), [Spoolman-Projekt](https://github.com/Donkie/Spoolman), [Installationsanleitung](https://github.com/Donkie/Spoolman/wiki/Installation), [SpoolKid](https://github.com/marko-p/SpoolKid) |
| 3 | ESP32-S3 vorbereiten, R2 bauen, auf separatem kompatiblem Gerät prüfen | [Firmware und Build-Anleitung](FORMRIVET-Control-GitHub-RC1.zip), [ESP-IDF](https://developer.espressif.com/esp-idf/), [Prüfbericht](FORMRIVET-Control-GitHub-RC1.zip) |
| 4 | Gehäuse drucken und spannungsfrei montieren | [Gehäuse-README](FORMRIVET-Control-GitHub-RC1.zip), [3MF](FORMRIVET-Control-GitHub-RC1.zip), [Montage-PDF](FORMRIVET-Control-GitHub-RC1.zip) |
| 5 | Optional: eine der zwei Waagen wählen | [Waagenvergleich](#zwei-optionale-waagen), [HX711-Experiment](FORMRIVET-Control-GitHub-RC1.zip), [SpoolmanScale](https://github.com/Niko11111/SpoolmanScale) |
| 6 | Optional: Web-App und Gateway | [Architektur und Sicherheitsanforderungen](FORMRIVET-Community-Nachbau-Guide-RC2.md#6-optional-mobiles-dashboard); [RC2-Web-Quellarchiv](https://github.com/dev1ngatsuko45/FORMRIVET-Control/releases/tag/v0.1.0-rc.2) |
| 7 | Abnahme und Fehlersuche | [Testliste](FORMRIVET-Community-Nachbau-Guide-RC2.md#7-checkliste-und-hilfe-bei-problemen), [Sicherheit](SECURITY.md) |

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

## Ordnerübersicht des enthaltenen RC1-Grundarchivs (unverändert)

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

RC2 enthält nachvollziehbare Quellen, Konstruktionen und digitale Prüfnachweise plus kompilierte Kandidaten. Kein vorgeblicher hardwaregeprüfter Flash-Build; reale Geräteprüfung und produktiver Fernzugriff bleiben offen. Fehlerberichte sollten Boardrevision, Versionsnummer, Schritte und bereinigte Fehlermeldungen enthalten, **niemals Zugangsdaten, IP-Adressen oder personenbezogene Daten**. Siehe [Mitwirken](CONTRIBUTING.md).
