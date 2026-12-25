---
title: "FORMRIVET Control"
subtitle: "Community-Nachbau • Von der Einkaufsliste bis zum ersten Live-Status"
date: "Release-Kandidat RC2 | 25.12.2026"
author: "FORMRIVET Control"
lang: de-DE
---

> **Projektstatus RC2:** Die bereinigten Firmware-Quellen, Druckdateien, Spoolman-Vorlage und die neutrale Web-App mit Gateway liegen bei. Beide ESP-IDF-Firmwarevarianten wurden reproduzierbar kompiliert und strukturell samt Prüfsummen geprüft; sie sind ungeflashte Entwicklungskandidaten, keine universelle Flash-Freigabe. Die Web-App hat 17 automatisierte Tests einschließlich eines lokalen HTTPS-Ende-zu-Ende-Durchlaufs mit synthetischen Geräten bestanden. Physische Geräte-, Passform- und reale Fernzugriffstests bleiben offen. Die integrierte HX711-Waage ist weiterhin experimentell. Für den Einstieg empfehlen wir R2 und optional die eigenständige SpoolmanScale.

# Schnellstart: So fängst du an

**Was du am Ende hast:** Ein eigenes Werkstattterminal, das Informationen vom 3D-Drucker und vom Filamentbestand anzeigt. Optional kannst du das Dashboard auch auf einem Smartphone aufrufen und eine Filamentwaage hinzufügen.

| Baustein | Brauche ich ihn? | Was macht er? |
|---|---|---|
| Rinkhals + Moonraker | Für einen unterstützten Anycubic-Drucker | Stellt die Live-Druckerdaten bereit. |
| ESP32-S3 mit Display | Für das physische Terminal | Zeigt Drucker, Bestand und Zusatzfunktionen. |
| Spoolman | Für Filamentverwaltung | Speichert Hersteller, Rollen und Restmengen. |
| SpoolKid | Optional | Filamentpflege und NFC mit dem iPhone. |
| Waage A oder B | Optional | Ermittelt das Filamentgewicht. Waage A ist experimentell. |
| Web-App + Gateway | Optional | Zeigt die Live-Daten auf Handy und Computer. |

**Reihenfolge für Anfänger:** 

1. Zuerst den Drucker mit Rinkhals und Moonraker lokal betreiben (Abschnitt 3).
2. Spoolman installieren und im Browser öffnen (Abschnitt 4).
3. Das ESP-Display passend zur Board-Revision vorbereiten und die geprüfte FORMRIVET-Variante aus dem Paket verwenden (Abschnitt 5).
4. Gehäuse drucken und das Display spannungsfrei montieren.
5. Entscheide erst danach, ob du eine Waage brauchst. Für einen unabhängig dokumentierten Waagenaufbau ist SpoolmanScale der einfachere Einstieg.
6. Richte das mobile Dashboard zunächst lokal ein. Fernzugriff erst nach erfolgreichem Sicherheitstest.

**Bitte zuerst lesen:** Ein laufender Druck darf niemals für die Installation unterbrochen werden. Alle Programme, Geräte und Zugangsdaten richtest du selbst ein. Das Projekt ist kein offizielles Anycubic-Produkt. Die frühere private Pilotinstallation wird nicht mitgeliefert.

## Inhalt des Downloads

| Ordner | Inhalt | Stand |
|---|---|---|
| `FORMRIVET-Firmware-Community/` | R2 Standard und R3 HX711, Konfigurations-/Buildskripte, Host-Tests | Bereinigte Quellstände; beide Cross-Builds erfolgreich, BINs separat und nicht hardwaregeprüft |
| `FORMRIVET-GEHAEUSE/` | 3MF, STEP, zwei STL, 3-seitige Montageanleitung mit Schablone, CAD-Ansichten, Prüfwerte | Digital geslicet; physische Passform offen |
| `spoolman/` | Docker-Compose und Beispielkonfiguration | Vorlagen geprüft, kein Produktivstart |
| Web-App + Gateway | Unabhängiger Quellstand und Konfigurationsskript | Quellpaket beigefügt; 17 Software-/Sicherheitstests inklusive lokalem HTTPS-E2E bestanden |

**Downloadstruktur RC2:** Öffne zuerst diesen Guide, dann entpacke `FORMRIVET-Control-GitHub-RC1.zip` (unveränderte Quellen und Gehäuse), `FORMRIVET-RC2-QA-Ergaenzung.zip` (Prüfskripte), das separat benannte Web-Community-Quellarchiv und bei Bedarf die beiden ausdrücklich als COMPILE-ONLY-NOT-HARDWARE-TESTED gekennzeichneten Firmware-Archive. `SHA256SUMS-RC2.txt` verifiziert alle enthaltenen Dateien. Die alte RC1-PDF ist nur historisch; diese RC2-Fassung ist führend.

**Wo findest du was?**

- Abschnitt 1: Funktionen und Überblick
- Abschnitt 2: Einkaufsliste mit direkten Links
- Abschnitt 3: Rinkhals und Drucker
- Abschnitt 4: Spoolman, SpoolKid und NFC
- Abschnitt 5: ESP32, Gehäuse und beide Waagen
- Abschnitt 6: Web-App und Gateway
- Abschnitt 7: Fehlerbehebung
- Abschnitt 8: Freigabe und Prüfstand

Bei jedem Bestandteil steht eindeutig dabei, ob er als Quellcode, installierbarer Build, 3D-Datei oder Anleitung vorliegt. Eine fehlende Hardwareprüfung ist keine Freigabe zur Verwendung auf einem ähnlichen Board.



# 1. Was ist FORMRIVET?

FORMRIVET ist ein modulares DIY-Kontrollzentrum für den 3D-Druck. Ein ESP32-S3 mit Touchscreen verbindet den Druckerstatus, das originale Druckerdisplay, Filamentdaten, Uhr, Wetter, Radio, Timer und optional Sprachassistenz. Eine getrennte Web-App stellt ein mobiles Dashboard bereit.

**Die Komponenten bleiben unabhängig:** Rinkhals erweitert den Drucker, Moonraker liefert dessen Status, Spoolman verwaltet physische Filamentrollen, SpoolKid hilft bei NFC-Tags. FORMRIVET verbindet diese Daten. Eine Waage ist optional und kann extern oder integriert realisiert werden.

```text
Kobra S1 + ACE (optional)
    | Rinkhals / Moonraker + Remote Display
    +-----------------> FORMRIVET ESP32-S3
    |                          |
    +-------> Spoolman <-------+ (lesend)
                 ^
                 |      SpoolKid (iOS / NFC)
                 +------oder SpoolmanScale (separat)

HX711 + Waegezelle --> ESP32-S3 --> BLE zu SpoolKid
                     (experimenteller FORMRIVET-Pfad)

Optional: Drucker + Spoolman --> lokaler Gateway
          --> gesicherter HTTPS-Tunnel --> mobile Web-App
```

Der lokale Betrieb benötigt weder Cloud-Hosting für Druckerstatus noch einen externen Tunnel. Für Online-Wetter, Webradio und bestimmte Sprachdienste ist Internetzugang erforderlich.

## Funktionsstand

| Funktion | Stand |
|---|---|
| Live-Druckstatus, Düse, Bett, Fortschritt | Kernfunktion; Kobra S1 getestet |
| Original-Druckerdisplay per Rinkhals/VNC | ESP-Livebild und Touch getestet |
| ACE-Slotbelegung und Spoolman-Restbestand | Integriert; eindeutige ID-Zuordnung |
| Uhr, Timer/Wecker, Radio, Touch-Schnellmenü | Implementiert; teilweise praktisch bestätigt |
| Wetter und Sprache | Implementiert; Sprachabfragen zu Filament praktisch noch nicht vollständig bestätigt |
| Mobile Web-App | Kernansichten und Live-Fortschritt getestet; Kamera optional/noch nicht vollständig validiert |
| HX711-Waage und Bluetooth zu SpoolKid | Experimentell; keine erfolgreiche Kalibrierung/Kopplung am Prototyp bestätigt |
| Externe SpoolmanScale | Eigenständiges Community-Projekt; nicht Bestandteil der FORMRIVET-Firmware |

# 2. Einkaufsliste

## Grundaufbau

| Teil | Spezifikation / Bezug |
|---|---|
| 1 × ESP32-S3-Touchdisplay | 4,0 Zoll, 320 × 480 Pixel (480 × 320 quer), kapazitiv, 16 MB Flash und 8 MB PSRAM. Referenz: LCDWIKI ES3C40P (ST7796S + FT6336U). |
| 1 × USB-C-Datenkabel | Strom und Programmierung; kein reines Ladekabel. |
| 1 × USB-Netzteil | Geregelte 5 V, ausreichende Reserve (z. B. 2 A); passender USB-Anschluss. |
| 1 × Lautsprecher (optional) | Passend zum Board, zweipoliger Stecker. Herstellerangaben zu Impedanz und Leistung beachten. Mikrofon ist auf der Referenzplatine vorhanden. |
| 1 × Gehäuse / Halter | 3D-Druck oder eigenes Gehäuse; exakt an Platinenrevision, Anschlüsse und Schraublöcher anpassen. |
| 1 × Rechner zum Einrichten | macOS, Windows oder Linux mit USB-Datenanschluss. |
| 1 × vorhandener Server (optional) | Mac, PC, NAS oder anderer Docker-Host für Spoolman; muss für Live-Bestandsdaten erreichbar sein. |
| 1 × kompatibler Drucker | Referenz Anycubic Kobra S1; ACE optional. Nur für die jeweilige Modell-/Firmwarekombination passende Rinkhals-Version installieren. |

**Direktlinks:** [Display-Datenblatt, Pinout, Schaltplan und Maße](https://www.lcdwiki.com/4.0inch_ESP32-S3_Display) · [Display-Bezugsbeispiel (ES3C40P)](https://www.benselectronics.nl/products/esp32-s3-4-inch-ips-touch-display-module-es3c40p) · [Rinkhals-Dokumentation](https://rinkhals-community.github.io/Rinkhals/)

Das ES3C40P ist eine öffentlich identifizierbare Referenz mit passender Displaygröße und Speicherausstattung. Platinenaufdruck, Revision, Pinbelegung, Display- und Audiotreiber vor Kauf/Flashen vergleichen. Ähnlich aussehende ESP32-S3-Displays sind nicht automatisch kompatibel. Ein Gehäuse muss zur konkreten Platine passen; technische Maße und 3D-Referenz des Herstellers finden sich auf der verlinkten Wiki-Seite. Die beiliegenden Dateien sind die neutrale Schraubvariante für das ES3C40P (118,012 × 66,84 × 17,6 mm im Zusammenbau). Die 3MF enthält Geometrie, keine privaten Slicer-Profile oder G-Code.

## Waage A – HX711 direkt am FORMRIVET-Terminal (experimentell)

- 1 × 5-kg-Balkenwägezelle (vieradrige Vollbrücke).
- 1 × HX711-Wägezellenverstärker, mit sicherem 3,3-V-Logikpegel für den ESP32.
- 2 × Acrylplatten als Boden und Wiegeplattform, Abstandshalter und passende Schrauben.
- 1 × passende 1,25-mm-4-polige Anschlussleitung für die Displayplatine, Dupont-Leitungen, gegebenenfalls Stiftleiste.
- Lötkolben/Lötzinn, Multimeter; bei Bedarf fachgerechte Lötunterstützung.
- Ein Referenzgewicht mit bekannter tatsächlicher Masse.

**Direktlinks:** [5-kg-HX711-Waagen-Kit mit Acrylplattform (vergleichbares Kit)](https://pmdway.com/products/5kg-load-cell-and-hx711-load-cell-amplifier-with-scales-platform?variant=43924549828770) · [weiteres vollständiges Kit, 5 kg wählbar](https://mematrix.shop/products/hx711-load-cell-scale-kit/) · [HX711-Modul mit Herstellerdokumentation](https://www.sparkfun.com/sparkfun-load-cell-amplifier-hx711.html) · [Wiring und Kalibriergrundlagen](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide)

Die verlinkten Angebote entsprechen dem beschriebenen Aufbau, nicht einer garantierten identischen Händlercharge. Kein Kauf eines zweiten Displayboards erforderlich. Die Waage ist über Kabel mit dem FORMRIVET-ESP verbunden. Der geplante BLE-Datenweg zu SpoolKid ist derzeit noch nicht erfolgreich am Prototyp validiert.

## Waage B – SpoolmanScale als separater Aufbau

Eine eigenständige Open-Source-Filamentwaage von Niko11111 mit Display, NFC und Netzwerkverbindung zum Filamentbestand. Sie ist unabhängig von FORMRIVET und kann parallel zum Terminal genutzt werden.

- WT32-SC01 Plus (ESP32-S3, 3,5 Zoll).
- YZC-133 Balkenwägezelle; upstream empfiehlt 2 kg, 5 kg ist eine Alternative.
- NAU7802-Wägezellen-ADC oder unterstützte HX711-Variante.
- PN532 NFC-Reader; je nach gewählter Firmware auch weitere unterstützte NFC-Hardware.
- Verkabelung, USB-C-Versorgung, Befestigungsmaterial und 3D-gedruckte Waagenplattform/Gehäuse.

**Direktlinks:** [Projekt & Releases](https://github.com/Niko11111/SpoolmanScale) · [deutsche Dokumentation](https://niko11111.github.io/SpoolmanScale-Docs/de/) · [Stückliste mit direkten Kauf- und 3D-Drucklinks, Verdrahtung](https://github.com/Niko11111/SpoolmanScale/blob/main/BUILDING.md) · [offizieller Web-Flasher](https://niko11111.github.io/SpoolmanScale/)

| Vergleich | A: FORMRIVET + HX711 | B: SpoolmanScale |
|---|---|---|
| Display | Vorhandenes FORMRIVET-Display | Eigenes Display |
| NFC | Über SpoolKid; kein Zusatzleser vorgesehen | Eigener NFC-Reader |
| Daten | Geplantes BLE-Gewicht zu SpoolKid; Spoolman über App | Spoolman direkt im Netz |
| Aufwand | Einfache Hardware, Firmware/Integration experimentell | Mehr Komponenten, unabhängiger dokumentierter Aufbau |
| Empfehlung | Für Bastler, die eine integrierte Waage ausprobieren möchten | Für einen separat aufgebauten, bereits dokumentierten Waagenweg |

Keine der beiden Waagen ist zwingend. Für Filamentverwaltung reicht zunächst Spoolman und – optional – SpoolKid mit einer gewöhnlichen Waage; Restgewicht manuell eintragen.

# 3. Drucker: Rinkhals vorbereiten

Rinkhals ist ein Community-Overlay für unterstützte Anycubic-Kobra-Drucker. Es ist kein erforderlicher Bestandteil eines unveränderten Anycubic-Druckers und nicht mit beliebigen Modellen kompatibel.

1. Modell, aktuelle Originalfirmware und Kompatibilitätsliste abgleichen; Konfiguration sichern. Referenzstand des FORMRIVET-Prototyps: Kobra S1, Anycubic 2.7.2.7, Rinkhals 20261203_01. Andere Kombinationen müssen separat geprüft werden.
2. Im offiziellen Release den **Installer für exakt das Druckermodell** laden. Release-Hinweise und bekannte Probleme beachten.
3. USB-Stick FAT32 mit MBR vorbereiten. Nach der offiziellen Anleitung die passende Installer-Datei im Ordner `aGVscF9zb3Nf` als `update.swu` ablegen.
4. Nur im Leerlauf installieren, Stromversorgung stabil halten. Am Drucker den offiziellen Installationsablauf vollständig abschließen. Erst weitergehen, wenn Rinkhals vollständig gestartet ist.
5. Moonraker und Mainsail bzw. Fluidd in Rinkhals einrichten. Das **Remote Display** per VNC bei Bedarf über den offiziellen Rinkhals-App-Manager aktivieren.
6. Im gleichen lokalen Netzwerk prüfen, ob der Druckerstatus und das Remote Display erreichbar sind. VNC nicht ins Internet freigeben. Anycubic-App/Kamera separat in ihrer bisherigen Konfiguration testen; LAN-Modus kann Cloud-Funktionen einschränken.
7. Keine Bewegungs-, Heizungs-, Z-Offset-, Motor- oder ACE-Firmwareänderungen für dieses Projekt nötig. Bei Problemen die dokumentierte Rinkhals-Rückfallmöglichkeit nutzen.

**Direktlinks:** [Installation & Firmware-Updates](https://rinkhals-community.github.io/Rinkhals/about/installation-and-firmware-updates/) · [offizielle Downloads](https://github.com/rinkhals-community/Rinkhals/releases) · [Installer-Anleitung](https://rinkhals-community.github.io/Rinkhals/about/rinkhals-installer/) · [Quick Start](https://rinkhals-community.github.io/Rinkhals/guides/rinkhals-quick-start/) · [Anycubic-App und LAN-Modus](https://rinkhals-community.github.io/Rinkhals/guides/anycubic-app-in-lan-mode/)

# 4. Spoolman und SpoolKid einrichten

## Spoolman installieren

Spoolman ist eine selbst gehostete Datenbank mit Weboberfläche für Filament, einzelne Rollen und Restmengen. Empfohlen wird die Installation mit Docker, persistentem Datenordner und regelmäßigen Sicherungen.

1. Docker auf einem geeigneten Rechner installieren. Für einen Mac die passende Intel-/Apple-Silicon-Version wählen.
2. Den mitgelieferten Ordner `spoolman` öffnen. Die Datei `.env.example` nach `.env` kopieren. Für den ersten Start den lokalen Bind-Wert unverändert lassen. Die Vorlage verwendet ein persistentes Docker-Volume und den Referenzstand Spoolman 0.27.1. Die genaue Anleitung steht in `spoolman/README.md`.
3. Container starten: `docker compose up -d`.
4. Im Browser zunächst `http://localhost:7912` auf dem Host öffnen. Zugriff aus dem eigenen LAN separat testen. Kein direkter öffentlicher Internetzugriff.
5. Einträge für Hersteller, Filamenttypen und **jede physische Rolle einzeln** anlegen. Spulenleergewicht und tatsächliches Ausgangsgewicht korrekt hinterlegen. Zwei gleichfarbige Rollen erhalten zwei verschiedene IDs.

**Direktlinks:** [Spoolman Quellcode](https://github.com/Donkie/Spoolman) · [Installation](https://github.com/Donkie/Spoolman/wiki/Installation) · [Konfiguration](https://github.com/Donkie/Spoolman/wiki/Configuration) · [Releases](https://github.com/Donkie/Spoolman/releases) · [Docker Desktop für macOS](https://docs.docker.com/desktop/setup/install/mac-install/)

## SpoolKid und NFC (optional)

SpoolKid ist eine iOS-App zur Filamentverwaltung und zum Lesen/Schreiben von NFC-Tags. In den Einstellungen den eigenen Spoolman-Server verbinden, die Rollen zuordnen und jeweils einen kompatiblen Tag beschreiben. Die App kann eine lokale Bibliothek migrieren; vor der Migration Dubletten prüfen.

Für automatische ACE-Slot-Zuordnung den zum ACE und zur Rinkhals-Version passenden Tag-Modus wählen. Ein Spoolman-ID-Tag ist wichtiger als ein bloß gleicher Farbname. Je nach Version unterstützt Rinkhals beispielsweise die SpoolKid-ACE-ID im RFID-SKU. Stock-Tags können eine Produktvariante, nicht jede einzelne Rolle eindeutig erkennen.

Beispiel für die eigene `moonraker.custom.conf` bei passender Rinkhals-Version (keine vertraulichen Werte; vorhandene Abschnitte nicht doppelt anlegen):

```ini
[spoolman]
server: http://SPOOLMAN_HOST:7912
sync_rate: 5

[mmu_ace]
sku_spool_id: spoolkid_ac
```

`SPOOLMAN_HOST` durch den eigenen lokalen Hostnamen bzw. die eigene IP ersetzen. Nur im Druckerleerlauf Moonraker neu starten. Den Status und die tatsächliche Slot-Reihenfolge in Mainsail prüfen. Eine Testrolle im Leerlauf in einen anderen Slot setzen und kontrollieren, dass die eindeutige Rollen-ID mitwandert. Bei fehlendem oder falschem Tag die Rolle manuell zuordnen; nicht nach Farbe raten.

**Direktlinks:** [SpoolKid (App & Informationen)](https://www.spoolkid.com/) · [SpoolKid Repository](https://github.com/marko-p/SpoolKid) · [Rinkhals: Spoolman und automatische ACE-Zuordnung](https://rinkhals-community.github.io/Rinkhals/guides/spoolman-support/)

# 5. FORMRIVET-ESP aufbauen

## Vorbereitung und Firmware

1. Unverändertes ESP-Board per USB-C an den Rechner anschließen. Herstelleranleitung lesen; Display, Touch und Audio anhand des passenden Herstellerbeispiels prüfen.
2. Den Boardtyp und Flash/PSRAM-Größe feststellen. Bei einem bereits programmierten Board ein privates Backup erstellen und Rückfallmöglichkeit prüfen. Kein Hersteller-Bootloader/Partitionslayout aus fremden Builds übernehmen.
3. Für eine Entwicklung aus Quellcode die passenden Abhängigkeiten installieren. Der FORMRIVET-Referenzbuild basiert auf einem XiaoZhi-kompatiblen ESP32-S3-Projekt mit ESP-IDF 6.0.1 und LVGL 9.5.0. Upstream-Projekte und ihre Versionsvorgaben prüfen; eine aktuelle upstream-Version allein enthält die FORMRIVET-Anpassungen nicht.
4. Aus dem beigefügten Ordner `FORMRIVET-Firmware-Community` zunächst R2-Standard verwenden. Der bereinigte Quellstand ist ein Release-Kandidat. Die beigefügten BIN-Kandidaten wurden mit ESP-IDF 6.0.1 kompiliert und strukturell geprüft, jedoch nicht auf einem Gerät getestet. Anleitung, Toolchain und Prüfer sind beigelegt; erst nach eigenem Geräteabgleich, Sicherung und Test auf einem separaten Referenzmodul flashen. R3 nur für das gesonderte Waagenexperiment.
5. Beim ersten Start eigenes WLAN, eigenen Drucker-Endpunkt, eigenen Spoolman-Host und bei Bedarf den eigenen Sprachdienst konfigurieren. Niemals Zugangsdaten anderer Installationen übernehmen. Zeitzone und Wetterort selbst wählen.
6. Druckerstatus, Temperatur und Filamentbestand vergleichen; zuerst lesend testen. Remote Display in der Anzeige bewusst öffnen, Orientierung prüfen und nur harmlose Menü-Navigation testen. Touch beenden und in die FORMRIVET-Oberfläche zurückwechseln.
7. Audio, Timer, Zeit, Wiederverbindung und die Offline-Anzeigen testen. Erst danach Gehäuse schließen.

**Direktlinks:** [Hersteller-Board-Dokumentation](https://www.lcdwiki.com/4.0inch_ESP32-S3_Display) · [ESP-IDF](https://developer.espressif.com/esp-idf/) · [XiaoZhi-ESP32](https://github.com/78/xiaozhi-esp32) · [XiaoZhi Build-Anleitung](https://docs.xiaozhi.me/en/development/build-firmware.html) · [LVGL](https://github.com/lvgl/lvgl)

## Download, Programmierung und Gehäuse

### Welche Firmware ist die richtige?

- **R2-Standard:** empfohlen, wenn das Terminal ohne integrierte Waage aufgebaut wird. Druckerstatus, Originaldisplay, Filament, Uhr, Wetter (optional), Radio, Timer und Sprachschnittstelle.
- **R3-HX711-Experimentell:** nur für fortgeschrittenen Nachbau der integrierten Waage. Die Softwarelogik ist digital geprüft, die physische Kalibrierung/Kopplung noch nicht abgenommen.

**Schritt für Schritt für den eigenen Quellcode-Build:**

1. [ESP-IDF](https://developer.espressif.com/esp-idf/) 6.0.1/kompatible 6.x-Version gemäß [ESP32-S3-Installationsanleitung](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/index.html) mit Python, Git, CMake und Ninja installieren. Für Windows die offizielle ESP-IDF-Shell verwenden.
2. Im entpackten Firmwareordner die Datei `README.md` öffnen und in `R2-Standard` wechseln.
3. In der bereits eingerichteten ESP-IDF-Shell die lokale, absichtlich leere Konfiguration erstellen und bauen:

```bash
cd R2-Standard
python3 configure.py --offline
idf.py --version
bash BUILD.sh
python3 verify_build.py
```

Die eigene Drucker-IP später am Display eintragen. Optionale Spoolman-IP und Wetterdaten mit `python3 configure.py --help` konfigurieren. Die generierte lokale Konfiguration und daraus kompilierte Bilder nicht weitergeben. Der erste Build benötigt Internet für offizielle Abhängigkeiten. Der Cross-Build wurde in [GitHub Actions](https://github.com/dev1ngatsuko45/FORMRIVET-Control/actions/runs/51805833418) für beide Varianten erfolgreich bestätigt. Der lokale Nachbau muss dennoch auf dem eigenen Gerät geprüft werden. Bei Fehlern nicht flashen; keine alten privaten BINs verwenden.

4. Nur nach erfolgreichem Build auf einem passenden separaten Test-ESP die Flash-Anleitung der Firmware-README benutzen. Der dort beschriebene Befehl nutzt den konkreten generierten Partitionsplan; keine Offsets aus anderen Projekten abschreiben. Vorher private Sicherung erstellen und USB-Port eindeutig prüfen.
5. Tests der vorhandenen Oberfläche: Bild, Touch, WLAN, Druckerstatus lesend, Originaldisplay bewusst öffnen und wieder schließen, Bestand, Timer, Radio und optional Sprache. Bei R3 erst anschließend die Waagenprüfung.

Firmware-Zugangspunkte, Rechenlogik, Konfigurationsprüfung und genaue Abhängigkeiten sind in `PRUEFUNG.md`, `URHEBERRECHT.md` und den versionsspezifischen Dateien dokumentiert.

### Gehäuse drucken und montieren

- Öffne `FORMRIVET-GEHAEUSE/FORMRIVET-Gehaeuse-ES3C40P.3mf` oder die beiden STL-Dateien. Die mitgelieferte STEP-Datei kann in einem CAD-Programm bearbeitet werden.
- Druckbett mindestens etwa 118 × 147 mm plus Rand für beide Teile zusammen; alternativ einzeln. Maßstab 100 %. Referenz: PETG, 0,4-mm-Düse, 0,20-mm-Schichten, 3 Wände, 15 % Infill, Vorschau ohne Stützen prüfen. Isoliert mit OrcaSlicer 2.3.1 und Kobra S1 geslicet: 29,42 g, etwa 65 Minuten, 45 Schichten. 
- Vier M3×14-mm-Schrauben und vier M3-Sechskantmuttern bereitlegen. Druck vollständig abkühlen lassen. Platinenmaß (112,212 × 61,040 mm) und Lochabstand (104,212 × 53,040 mm) mit der tatsächlichen Hardware abgleichen. 
- **Strom vollständig trennen.** Display mit Sichtseite nach unten in den Frontrahmen legen; Anschlüsse und Leitungen ausrichten, Rückdeckel spannungsfrei schließen. Detaillierte bebilderte Schritte und 1:1-Schablone: `FORMRIVET-Gehaeuse-Montage.pdf`. Nicht festziehen, wenn Glas oder Platine klemmen. Keine physische Passform für alle Revisionen nachgewiesen.

## Lokales Anschlussschema der Waage A (Entwicklungsstand)

Die HX711-Platine verarbeitet die Signale der Wägezelle; sie ist weder direkt ein USB-Gerät noch ein I²C-Sensor. Die FORMRIVET-Testimplementierung sieht folgende Signale vor, **keine veröffentlichte abgenommene Verdrahtungsanleitung**:

| HX711 | Referenz / Ziel |
|---|---|
| GND | Gemeinsame Masse |
| VCC/VDD | Passende Versorgung entsprechend der konkreten HX711-Platine; sichere 3,3-V-Digitalpegel |
| DOUT / DT | GPIO14, geplanter Datenpin |
| SCK / CLK | GPIO21, geplanter Taktpin |
| E+, E-, A+, A- | Wägezelle laut deren Datenblatt; Farbkonventionen können abweichen |

**Wichtig:** Das 4-polige GPIO-Expansion-Kabel des ES3C40P führt GPIO2/3/14/21 heraus, nicht automatisch Betriebsspannung und Masse! Eine geeignete 3,3-V-Versorgung und GND müssen separat anhand des konkreten Board-Schaltplans identifiziert werden. Nicht von Kabelfarben oder gleich aussehenden Steckerformen ausgehen; UART, I²C und GPIO sind unterschiedliche Anschlüsse. Die 5-V-USB-Versorgung ist kein zulässiger ESP32-Logikpegel. Vor dem An-/Umstecken USB-Strom abziehen. Erst nach fachgerechter Prüfung der Versorgung und Lötstellen einschalten.

Mechanisch die Balkenwägezelle zwischen zwei Platten so montieren, dass der flexible Messbalken nicht eingeklemmt wird und nur der dafür vorgesehene Lastpunkt belastet wird. Die Nennlast einschließlich Plattform nicht überschreiten, Kabel entlasten und die Platte vor seitlicher Last schützen. Erst stabile unbelastete Messwerte nachweisen, dann Tara durchführen. Mit einem unabhängig exakt gewogenen Referenzstück, idealerweise nahe 1 kg, kalibrieren. Wiederholbarkeit und unterschiedliche Lastpositionen testen. Bei „Waage nicht erreichbar“ nicht blind kalibrieren und keine fehlerhaften Werte in Spoolman speichern.

Vorgesehener BLE-Pfad: FORMRIVET → Bluetooth LE → SpoolKid → gewählte Spoolman-Rolle. In SpoolKid die unterstützte Waagenfunktion wählen, stabile Gewichtsanzeige überprüfen und die richtige Rolle inkl. Leergewicht bestätigen. **Noch nicht als funktionierende FORMRIVET-Kompatibilität bewiesen.** Keine automatische Bestandskorrektur bei unsicherer Messung.

## Waage B (SpoolmanScale) einrichten

1. Die aktuelle Hardware-/Versionsmatrix und Stückliste im offiziellen Projekt prüfen. Passendes WT32-SC01 Plus und den gewählten ADC verwenden.
2. Firmware ausschließlich über den [SpoolmanScale-Web-Flasher](https://niko11111.github.io/SpoolmanScale/) bzw. die passenden offiziellen Release-Dateien auf das dafür unterstützte Board installieren.
3. Gemäß [Build Guide](https://github.com/Niko11111/SpoolmanScale/blob/main/BUILDING.md) NFC, ADC und Wägezelle nacheinander anschließen, Einzelfunktionen testen; 3D-Dateien dort verlinkt.
4. Eigenes 2,4-GHz-WLAN und eigene Spoolman-Serveradresse einstellen. Waage ausrichten, tarieren und mit exakt bekanntem Gewicht kalibrieren.
5. Eine vorhandene Testrolle identifizieren, vor dem Speichern die Rollen-ID und das tatsächliche Netto-/Bruttogewicht prüfen. Bestand in Spoolman kontrollieren.
6. FORMRIVET liest anschließend den aktualisierten Spoolman-Bestand wie gewohnt. Keine spezielle direkte FORMRIVET-zu-SpoolmanScale-Verbindung nötig. Beide Geräte können getrennt laufen.

# 6. Optional: mobiles Dashboard

Die Web-App ist ein separater Projektbaustein, kein Ersatz für die ESP-Firmware. Der Community-Quellstand enthält den Node.js-Gateway, das mobile Frontend, die neutrale Beispielkonfiguration und ein lokales Setup. Ein Desktop-Rechner oder anderer geeigneter Host muss für Live-Daten erreichbar bleiben. 17 automatisierte Tests einschließlich eines vollständigen lokalen HTTPS-Tests mit synthetischen Drucker-/Kamera-/VNC-Daten waren erfolgreich. Die Bereitstellung mit eigenem Vercel- und ngrok-Konto sowie realen Geräten wurde in diesem Release nicht End-to-End abgenommen. Beginne mit der README im Web-Quellarchiv.
**Aufbau:**

- Gateway liest explizit erlaubte Druckerstatus- und Spoolman-Endpunkte. Keine freie Proxy-Funktion, keine Browser-Direktzugriffe auf private Geräteadressen.
- Optionaler HTTPS/WSS-Tunnel (z. B. ngrok) führt nur zum gesicherten Gateway, **niemals direkt zu Moonraker, Spoolman oder zum VNC-Port**.
- Die Web-App nutzt serverseitigen Benutzerlogin, gesalzenen Passwort-Hash, sichere Sitzungscookies, CSRF-/Herkunftsprüfung, Begrenzung von Loginversuchen und eine separate Gerätekopplung. Der Datenkanal benötigt signierte und gegen Wiederholungen geschützte Anfragen sowie authentifizierte Verschlüsselung.
- Beim mobilen Zugriff über einen Vermittler ist HTTPS allein nicht automatisch Ende-zu-Ende-Verschlüsselung zwischen Browser und eigenem Gateway. Für die genaue Umsetzung und den Prüfstand der FORMRIVET-Verschlüsselung siehe die beigefügten Web-App-Releasehinweise.
- Eigene Geheimnisse lokal bzw. als serverseitige Secret-Variablen verwalten. Keine Tokens im statischen Web-Code. Anonyme Zugriffe ablehnen; kein Router-Portforwarding. Wenn der Rechner oder Drucker aus ist, zeigt das Dashboard dies ausdrücklich als offline.

### Lokale Web-App-Installation

1. [Node.js 22 oder neuer](https://nodejs.org/) installieren. Das separate Web-App-Paket entpacken und im Stammordner dessen README lesen.
2. `node scripts/setup.mjs` erzeugt lokale, eindeutige eigene Admin- und Kopplungsdaten. Keine bereitgestellten privaten Zertifikate oder Zugangsdaten übernehmen.
3. `cd gateway` und `npm ci`; danach im Ordner `web` `npm ci` und `npm run build` ausführen.
4. Eine eigene lokale HTTPS-Verbindung verwenden (zum Beispiel über [mkcert](https://github.com/FiloSottile/mkcert)). Lokalen Modus nach dessen README starten und nur die eigenen Daten konfigurieren. Zuerst mit Mockdaten prüfen, dass Login, Live-/Offline-Anzeigen und verschlüsselter Gatewaykanal funktionieren.
5. Fernzugriff nur optional über eigenes Vercel-Hosting und den eigenen ngrok-Account. Exakte eigene Origin-Adressen, selbst erzeugte Schlüssel und Zugangsdaten ausschließlich serverseitig setzen. Tunnel nur an den Gateway-Loopback-Port, nicht an Drucker- oder Filamentports. Am Mobiltelefon aus dem Mobilfunknetz Zugriff und Logout prüfen.

Die Web-App wurde aus dem bereinigten Quellstand lokal gebaut und mit einem synthetischen HTTPS-Ende-zu-Ende-Test geprüft. Dieser Test umfasst Login, Live-Daten, Kamera, authentifiziertes WSS, Replay-/Fremd-Origin-/CSRF-Schutz und Logout. Er ersetzt weder die Überprüfung des eigenen Netzwerks noch die reale Drucker- oder Mobilfunkprobe.

**Direktlinks:** [Node.js](https://nodejs.org/) · [Vercel Environment Variables](https://vercel.com/docs/environment-variables) · [Vercel Secret-Variablen](https://vercel.com/docs/environment-variables/sensitive-environment-variables) · [ngrok Agent Quickstart](https://ngrok.com/docs/start) · [ngrok Sicherheitsleitfaden](https://ngrok.com/docs/gateway/security-dev-productivity/securing-your-tunnels)

Wer keine Fernverbindung braucht, kann dieses Modul vollständig auslassen und im eigenen WLAN mit Rinkhals, Mainsail und Spoolman arbeiten.

# 7. Checkliste und Hilfe bei Problemen

| Symptom | Erste Prüfung |
|---|---|
| ESP bleibt schwarz | Exakter Boardtyp und freigegebener Build; USB-Datenkabel; Display-/Backlight-Treiber. Keine unpassenden Images flashen. |
| Kein Druckerstatus | Gleiches LAN, richtige Adresse, laufender Moonraker; keine Änderungen an Druckmechanik nötig. |
| Originaldisplay nicht sichtbar | Remote-Display-App aktiv? Erreichbarkeit nur im LAN prüfen; Sitzung nach Nutzung schließen. |
| Keine aktuellen Filamentmengen | Spoolman-Host wach, Container aktiv, richtige Rollen-ID; offline bleibt unbekannt, nicht 0 g. |
| ACE zeigt falsche Rolle | Tag-Format, Material und einzelne ID prüfen; nicht allein nach Farbe zuordnen. |
| Waage A nicht erreichbar | Strom aus, Board-Pinout, Versorgung und Lötstellen prüfen; keine 5-V-Logik; stabilen ADC-Rohwert vor Tara nachweisen. |
| Waage B erkennt keine Rolle | Offizielle SpoolmanScale-Anleitung für NFC-Reader/Tagformat und Serververbindung prüfen. |
| Mobil kein Login/keine Daten | Eigene Webapp-URL, Sitzungsstatus, Gateway und Tunnel prüfen. Sicherheitsprüfungen nicht abschalten. |

**Abnahme vor regulärer Nutzung:** Live-/Offline-Zustände testen, eindeutige ACE-Rollen-ID verifizieren, bei Waage Tara und mehrere bekannte Gewichte wiederholen, Netzwerkunterbrechung simulieren, bei Remote-Display Touch wieder sperren. Kein laufender Druck darf durch Bastelarbeiten unterbrochen werden.

# 8. Prüfergebnisse, Sicherheit und Veröffentlichungsstand

| Bestandteil | Ergebnis | Noch offen |
|---|---|---|
| Gehäuse | 2 gültige STEP-Volumen, 2 watertighte Netze, keine Montageüberschneidung; digital geslicet | Probedruck und Passform am eigenen Modul |
| Firmware R2/R3 | Host- und cJSON-Tests, R2/R3 Cross-Build und Image-Prüfung erfolgreich; 10 Segment-SHAs verifiziert; private Defaults entfernt | Separater physischer ESP-Test, eigene Konfiguration |
| HX711/R3 | Rechenlogik und Rahmen separat geprüft | Reale Messdaten, Kalibrierung und SpoolKid-Kopplung |
| Web-App/Gateway | 17 automatisierte Tests inklusive HTTPS-End-to-End bestanden, private Standardwerte entfernt | Reale Drucker-/Fernzugriffsabnahme beim Nachbau |
| Spoolman | Neutrale YAML-Startvorlage syntaktisch überprüft | Neuinstallation auf eigener Infrastruktur |

**Nicht als flash-ready, hardwarezertifiziert oder fehlerfrei bezeichnen.** Das Paket ist ein Community-Release-Kandidat mit bereinigtem Quellcode, ergänzenden Testskripten und kompilierten, ausdrücklich nicht am Gerät geprüften Firmware-Kandidaten für nicht-kommerzielle Nachbauten. R2-App 3.158.752 Bytes, R3-App 3.351.632 Bytes; Kapazität je 4.128.768 Bytes. Die Binärarchive sind byte-identisch mit den CI-Artefakten. Bei Moonraker/Spoolman HTTP und RFB/VNC im vertrauenswürdigen isolierten LAN bleiben; niemals direkt ins Internet freigeben. Die Standardkomponenten der verlinkten Eigenprojekte können unabhängig genutzt werden.

**Vor dem Veröffentlichen:** Nur die separat bereitgestellten Release-Dateien weitergeben. Nicht die eigene `.env`, Routerdaten, Drucker-IP, WLAN-Namen, NVS-Inhalte, Gerätesicherungen, Spoolman-Datenbank, Zugangsdaten, Logs, Zertifikatsschlüssel oder den Tunnel der eigenen Installation hochladen.

**Lizenz:** Eigene FORMRIVET-Softwareanteile stehen unter der [PolyForm Noncommercial 1.0.0](https://github.com/polyformproject/polyform-licenses/blob/1.0.0/PolyForm-Noncommercial-1.0.0.md); eigene Dokumentation, Bilder und CAD-Dateien unter [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.de). Ausschließlich nicht-kommerzielle Nutzung der eigenen Bestandteile; die Lizenz- und Urheberhinweise sämtlicher fremder Bestandteile gelten unverändert (z. B. XiaoZhi-Upstream unter MIT). Details in `LICENSE.md`.

**Ressourcen:** Direkte Projekt-, Installations-, Hardware-, Kaufbeispiel- und Downloadlinks stehen im zugehörigen Abschnitt. Hilfe bei der Installation: zunächst die zum jeweiligen Baustein gehörende README lesen. Es gibt keine öffentlich freigegebene private Installation oder Zugangsdaten in diesem Paket.
