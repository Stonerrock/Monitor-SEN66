# AirRing — Monitor SEN66

🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english) · 🇪🇸 [Español](#español)

<p align="center">
  <img src="docs/img/pagina_0.png" width="300" alt="AirRing — Monitor SEN66">
</p>

| Übersicht / Overview / Resumen | CO₂ | Partikel / Particles / Partículas |
|---|---|---|
| ![](docs/img/pagina_0.png) | ![](docs/img/pagina_1.png) | ![](docs/img/pagina_2.png) |
| **Gase / Gases** | **Klima / Climate / Clima** | **Ruhemodus / Idle / Reposo** |
| ![](docs/img/pagina_3.png) | ![](docs/img/pagina_4.png) | ![](docs/img/reposo.png) |

*(Screenshots aus dem beiliegenden Desktop-Simulator / Simulator captures / Capturas del simulador — exakt dieselbe UI wie in der Firmware / exact same UI as the firmware / la misma UI que el firmware)*

---

## Deutsch

**Druckbares Gehäuse auf MakerWorld: [AirRing](https://makerworld.com/en/models/3199590-airring-air-quality-monitor-mqtt)**

Luftqualitätsmonitor für das **Waveshare ESP32-S3-Touch-AMOLED-1.75** (466×466 rund, CO5300 über QSPI, Touch CST9217) mit einem **Sensirion SEN66**, eigenständigem Display und automatischer Erkennung in **Home Assistant** über MQTT.

Inspiriert vom [PowerDot Air](https://makerworld.com/es/models/3029930-powerdot-air-home-assistant-air-sensor) von Scoolt96, der dasselbe auf dem Waveshare 1.46"-LCD umsetzt. Dessen [Firmware ist closed-source](https://github.com/Scoolt96/PowerDot-fw) (das Repository enthält nur `.bin`-Dateien), daher handelt es sich hierbei um eine komplette Neuimplementierung von Grund auf für das runde AMOLED-Display: CO5300-Treiber über QSPI, CST9217-Touchcontroller, RTC für den Verlauf und ein Desktop-Simulator zum schnellen Iterieren der Oberfläche.

### Funktionsumfang

- **Zehn Messwerte insgesamt:** Neun über den Sensirion SEN66 (**CO₂**, **PM1.0 / PM2.5 / PM4.0 / PM10**, **VOC-Index**, **NOx-Index**, **Temperatur** und **Luftfeuchtigkeit**) plus **Schallpegel (dB)** über die beiden Onboard-Mikrofone (**ES7210**).
- **Sechs per Wischen wechselbare Seiten** auf dem runden AMOLED-Display plus eine **Ruheansicht (Idle-Screen)** mit allen Messwerten auf einen Blick.
- **Optimiertes 1,75"-AMOLED-Layout:** Randfüllende 446-px-Skalenringe (`RING_D = 446`), synchronisierte 22-px-Spur- und Messwertbögen mit abgerundeten Enden, exakt zentriert (`UI_X_OFFSET = 4`) sowie vergrößerte Typografie (48 px Uhrzeit & Hauptstatus, 28 px Überschriften/Werte, echtes `°C`-Symbol und getrennte farbige Überschriften für Temperatur und Feuchte).
- **Grüne WLAN-/MQTT-Statusanzeige:** Sobald eine WLAN-Verbindung besteht, leuchtet der Status (`wifi` bzw. `wifi + mqtt`) oben unter der Uhrzeit **grün** (grau ohne WLAN).
- **Stufenloses Dimmen, Smooth Fading, Touch-Wakeup & Burn-in-Schutz:**
  - Kombiniertes Hardware-Dimming (CO5300-Register `0x53` / `0x51`) und schwarzes LVGL-Software-Overlay (`lv_layer_top()`) bis Wert `0` (komplett aus/schwarz).
  - Sanftes animiertes Ausblenden (**500 ms**) beim Abdunkeln und Einblenden (**250 ms**) beim Aufwecken.
  - Zuverlässiges Touch- und Wisch-Wakeup direkt über das Tileview.
  - **AMOLED-Burn-in-Schutz (Pixel-Shift):** Verschiebt die Anzeige alle 60 s um ±3 px auf einer 9-Punkte-Bahn; im Webpanel getrennt schaltbar für **gedimmten Modus** (Standard: an) und **ungedimmten Modus** (Standard: aus). Beim Aufwecken springt die Anzeige sofort auf `(0, 0)` zurück, falls der Schutz im Aktivmodus deaktiviert ist.
- **WLAN mit WPA3-Personal (SAE) & PMF:** Zuverlässige Verbindung auch an Routern im WPA2/WPA3-Mischbetrieb (z. B. FRITZ!Box) dank `CONFIG_ESP_WIFI_ENABLE_WPA3_SAE=y` und `pmf_cfg.capable = true`, inkl. verständlicher deutscher Disconnect-Fehlermeldungen im Log.
- **Automatische Erkennung in Home Assistant** via MQTT-Autodiscovery (12 Standard-Entitäten + 4 optionale Akku-Diagnosewerte) sowie **HomeKit**-Unterstützung über Homebridge ([Anleitung](docs/HOMEBRIDGE.md)).
- **Vollständig lokal:** Keine Cloud, kein Konto, keine Telemetrie. Läuft auch ohne Netzwerk uneingeschränkt weiter.
- **Weboberfläche** (derzeit auf Deutsch) mit **Live-Übernahme** vieler Einstellungen ohne unnötigen Neustart, **JSON-Backup & -Wiederherstellung**, **WLAN-OTA-Updates** sowie **Browser-Web-Flasher** ([docs/index.html](docs/index.html)).
- **Akustischer CO₂-Alarm** mit Hysterese und einstellbarer Lautstärke.
- **Akkubetrieb** mit automatischem Energiesparprofil beim Abstecken (~5–6 Std. gemessen mit einer 1000-mAh-Zelle).
- **Displaysprachen:** **Deutsch** (Standard), **Englisch** und **Spanisch**.

### Hardwarekomponenten

| Komponente | Hinweise |
|---|---|
| Waveshare ESP32-S3-Touch-AMOLED-1.75 | SKU 31261 (Varianten -B und -G funktionieren ebenfalls) — [Waveshare Store](https://www.waveshare.com/esp32-s3-touch-amoled-1.75.htm) oder Variante **-G** auf Amazon: 🇪🇸 [.es](https://www.amazon.es/dp/B0F7XWWMJW?tag=capsuleradar-21) · 🇺🇸 [.com](https://www.amazon.com/dp/B0F7XWWMJW?tag=capsuleradar-20) · 🇩🇪 [.de](https://www.amazon.de/dp/B0F7XWWMJW?tag=capsulerada03-21) · 🇬🇧 [.co.uk](https://www.amazon.co.uk/dp/B0F7XWWMJW?tag=capsulerada0d-21) · 🇮🇹 [.it](https://www.amazon.it/dp/B0F7XWWMJW?tag=capsulerada08-21) · 🇫🇷 [.fr](https://www.amazon.fr/dp/B0F7XWWMJW?tag=capsulerada0e-21) · 🇯🇵 [.co.jp](https://www.amazon.co.jp/dp/B0F7XWWMJW?tag=capsuleradar-22) · 🇨🇦 [.ca](https://www.amazon.ca/dp/B0F7XWWMJW?tag=capsulerada09-20) |
| Sensirion SEN66 | 3,3 V ±5 %, I2C, inklusive 6-poligem JST-GH-Kabel — bei Distributoren erhältlich ([Mouser](https://www.mouser.de/c/?q=SEN66), [DigiKey](https://www.digikey.de/en/products/result?keywords=SEN66)); nicht auf Amazon verfügbar |
| 4 Kabel zur 8-Pin-Stiftleiste | 3V3, GND, SDA, SCL |
| 3 Schrauben M2×6 | Befestigen das Board am Blendenring — 🇪🇸 [Amazon.es](https://www.amazon.es/s?k=tornillos+M2x6&tag=capsuleradar-21) · 🇺🇸 [Amazon.com](https://www.amazon.com/s?k=M2x6+machine+screws&tag=capsuleradar-20) |
| [Gehäuse AirRing](https://makerworld.com/en/models/3199590-airring-air-quality-monitor-mqtt) | 3D-druckbar, 0,24 mm Schichthöhe, 2 Wände, 15 % Infill |
| USB-C-Kabel | Stromversorgung und Flashen |

<sub>Die Amazon-Links sind Affiliate-Links. Als Amazon-Partner verdiene ich an qualifizierten Verkäufen.</sub>

### Verkabelung — Bitte vor dem Anschließen lesen

**Der SEN66 meldet sich auf der I2C-Adresse `0x6B` — exakt derselben Adresse wie die fest verlötete IMU QMI8658.** Beide können sich keinen Bus teilen. Der Sensor läuft daher an einem **zweiten I2C-Bus** (Port 1) über GPIOs der Erweiterungsstiftleiste mit 100 kHz (Maximum des SEN66), während der Onboard-Bus (Touch, PMU, RTC, IMU, Audio) weiter mit 400 kHz arbeitet. Praktischer Nebeneffekt: Der Sensor bremst die Touch-Bedienung nicht aus.

**Der vollständige Schaltplan steht in [docs/CABLEADO.md](docs/CABLEADO.md).** Zusammenfassung — verkabelt wird nach der **aufgedruckten Beschriftung**, nicht nach Pin-Nummer:

| SEN66 | Kabelfarbe | → | Beschriftung auf der Platine |
|---|---|---|---|
| 1 VDD | rot | → | **3V3** (keinesfalls VBUS — das sind 5 V!) |
| 2 GND | schwarz | → | **GND** |
| 3 SDA | grün | → | **IO17** |
| 4 SCL | gelb | → | **IO18** |

Blau und violett (Pins 5 und 6 des Sensors) bleiben unbelegt. Die tatsächliche Reihenfolge der Stiftleiste lautet `IO18 IO17 IO16 RXD TXD 3V3 GND VBUS` und stimmt **nicht** mit der Nummerierung 1..8 der [offiziellen Hardware-Referenz](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75/blob/main/HARDWARE_REFERENCE.md) überein.

Bei abweichender Verkabelung scannt die Firmware beim Start automatisch mögliche Pin-Paare der Stiftleiste und meldet das gefundene Paar im Log:

```
W (1234) sen66: no responde en SDA=17 SCL=18, barriendo header
I (1500) sen66: producto: 'SEN66'
W (1500) sen66: encontrado en SDA=16 SCL=17 (no en los de board.h); fija esos valores en BOARD_SEN66_PIN_*
```

Die Prüfung verlangt nicht nur ein ACK auf `0x6B`, sondern liest den Produktnamen aus und prüft, dass er mit `SEN6` beginnt. Gefundene Pins einfach in `main/board.h` eintragen und neu bauen.

Der Lüfter des SEN66 verursacht laut Sensirion **Stromspitzen bis zu 350 mA**. In der Praxis reicht der Step-Down-Wandler des AXP2101 aus; es empfiehlt sich dennoch ein USB-C-Netzteil mit mindestens 1 A (kein ungespeister USB-Hub). Bei Brownout-Resets, CRC-Fehlern oder `fan_error` schafft eine separate 3,3-V-Versorgung mit gemeinsamem GND Abhilfe.

### Installation, Kompilieren und Flashen

#### Option 1 — Browser-Web-Flasher & WLAN-OTA (`docs/index.html`)

- **Update über WLAN (empfohlen für eingerichtete Geräte):** Die Datei [`docs/monitor_sen66.bin`](docs/monitor_sen66.bin) herunterladen und im Webinterface unter **Wartung → Firmware aktualisieren (.bin)** hochladen. WLAN, MQTT und alle Einstellungen bleiben vollständig erhalten.
- **Neuinstallation über USB (löscht alle Daten):** Über Chrome/Edge mit [docs/index.html](docs/index.html) (ESP Web Tools) und [`docs/manifest.json`](docs/manifest.json). Es werden getrennte Partitionsdateien geflasht (`bootloader.bin`, `partition-table.bin`, `ota_data_initial.bin`, `monitor_sen66.bin`). Falls das Gerät bereits eingerichtet war, vorher im Webinterface unter **Sicherung** ein Backup **mit Passwörtern** herunterladen.

#### Option 2 — Aus dem Quellcode bauen (ESP-IDF ≥ 5.3, getestet mit 5.5.2)

```bash
source ~/esp/esp-idf/export.sh
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/cu.usbmodem1101 flash monitor
```

Für Windows / VS Code gibt es eine Schritt-für-Schritt-Anleitung unter **[vs_code_build_flash_anleitung.md](vs_code_build_flash_anleitung.md)**.

Der IDF Component Manager lädt LVGL 9, `esp_lvgl_port`, `esp_lcd_co5300` und `esp_lcd_touch_cst9217` automatisch herunter. Die Partitionstabelle stellt **zwei App-Slots à 4 MB** für WLAN-OTA bereit.

### Erste Inbetriebnahme & WLAN

1. Ohne gespeichertes WLAN öffnet das Gerät einen offenen Access Point **`SEN66-XXXXXX`** (auf dem Display angezeigt).
2. Damit verbinden und im Browser **http://192.168.4.1** öffnen.
3. WLAN-Daten und optional den MQTT-Broker (`mqtt://192.168.1.10:1883`) eintragen und speichern.
4. Nach dem Neustart ist die Weboberfläche unter der auf dem Display angezeigten IP erreichbar.

Schlägt die WLAN-Verbindung 8 Mal in Folge fehl (z. B. nach einem Passwortwechsel), öffnet sich das Konfigurationsportal automatisch wieder, ohne die übrigen Einstellungen zu verlieren. Dank **WPA3-Personal (SAE)** und **PMF** (`capable = true`, `required = false`) funktioniert der Verbindungsaufbau auch an WPA2/WPA3-Mischbetriebs-Routern (z. B. FRITZ!Box).

### Home Assistant

Einrichtung und Prüfung des MQTT-Brokers sind in **[docs/MQTT.md](docs/MQTT.md)** beschrieben. Danach in Home Assistant einfach unter **Einstellungen → Geräte & Dienste → Integration hinzufügen → MQTT** den Broker eintragen — **kein YAML nötig**.

Beim Verbinden veröffentlicht die Firmware Retained-Discovery-Nachrichten unter `homeassistant/sensor/sen66-xxxxxx/<key>/config` und erstellt **ein Gerät mit 12 Standard-Entitäten**:
- Die **9 Messwerte des SEN66** (CO₂, PM1.0, PM2.5, PM4.0, PM10, VOC-Index, NOx-Index, Temperatur, Luftfeuchtigkeit),
- **Schallpegel / Lärm** (`sound_pressure`, dB),
- **Gesamt-Luftqualität** (`level`),
- **WLAN-Signalstärke** (`rssi`, Diagnose).

**Mit angeschlossenem Akku kommen 4 weitere Diagnose-Entitäten hinzu:** Ladestand (`battery`, %), Zellenspannung (`bat_mv`, mV) sowie die Binärsensoren *Laden* (`charging`) und *USB-Strom* (`usb`). Ohne Akku werden sie nicht veröffentlicht. Die Erkennung erfolgt beim Verbinden mit dem Broker; nach nachträglichem Akku-Einbau bitte neu starten.

#### Automatische Mehrsprachigkeit in Home Assistant

Alle Standard-Entitäten mit nativer `device_class` (`temperature`, `humidity`, `carbon_dioxide`, `sound_pressure`, `pm1`, `pm25`, `pm10`, `battery`, `voltage`, `battery_charging`, `plug`) senden im Discovery-Payload **keinen** fest verdrahteten `"name"`-Eintrag mehr. Home Assistant benennt sie dadurch automatisch **in der im jeweiligen HA-Profil eingestellten Sprache**. Die Gesamt-Luftqualität (`level`, ohne `device_class`) übernimmt dynamisch die eingestellte Gerätesprache (`Luftqualität` / `Air quality` / `Calidad del aire`).

> **Hinweis beim Upgrade von älteren Versionen:** Falls in Home Assistant noch alte spanische Entitätsnamen gespeichert sind, das Gerät einmalig unter **Einstellungen → Geräte & Dienste → MQTT** löschen, damit es mit den neuen Discovery-Daten frisch angelegt wird.

- **Status-Topic:** `sen66-xxxxxx/state` (JSON alle 10 s).
- **Verfügbarkeit:** `sen66-xxxxxx/status` mit *Last Will and Testament (LWT)*.

Der Statuswert von `level` bleibt bewusst unübersetzt auf Englisch (`good`, `fair`, `moderate`, `poor`, `bad`), damit Automatisierungen beim Sprachwechsel nicht brechen. Für einen deutschen Text im Dashboard hilft ein Template-Sensor in `configuration.yaml`:

```yaml
template:
  - sensor:
      - name: "Luftqualität (Text)"
        state: >
          {{ {'good':'Gut','fair':'Mäßig','moderate':'Mittel',
              'poor':'Schlecht','bad':'Sehr schlecht'}.get(
              states('sensor.monitor_sen66_luftqualitat'), 'Unbekannt') }}
```

Für Automatisierungen numerische Werte verwenden:

```yaml
trigger:
  - platform: numeric_state
    entity_id: sensor.monitor_sen66_co2
    above: 1200
```

#### Langzeitstatistik vs. detaillierter Verlauf

Home Assistant trennt zwei Speicher:
- **Langzeitstatistiken:** Stündlich Min/Max/Mittelwert, **werden nie gelöscht** (automatisch dank `state_class: measurement`).
- **Detaillierter Verlauf:** Jede einzelne 10-Sekunden-Probe, verfällt standardmäßig nach **10 Tagen**.

Bei 10-s-Takt erzeugt das Gerät ca. **15.000 Zeilen/Tag** (~80 MB für 30 Tage). Wer den Detailverlauf verlängern möchte, kann die WLAN-Diagnose (~1.700 Zeilen/Tag) ausschließen:

```yaml
recorder:
  purge_keep_days: 30
  commit_interval: 30
  exclude:
    entities:
      - sensor.monitor_sen66_wifi
```

### HomeKit (ohne Home Assistant)

Mit Homebridge und `homebridge-mqttthing` lassen sich die Werte in Apples **Home-App** und Siri nutzen (gleicher MQTT-Broker aus [docs/MQTT.md](docs/MQTT.md)). Fertige Beispiele und Hinweise stehen in **[docs/HOMEBRIDGE.md](docs/HOMEBRIDGE.md)**. In diesem Fall das **Discovery-Präfix** im Webpanel leer lassen.

### Anzeige, Seiten & Schwellenwerte

**Sechs Seiten**, die per Wischen gewechselt werden (keine automatische Rotation). Nach Ablauf von `screen_timeout_s` dimmt das Display sanft ab (500 ms) und zeigt die **Ruheansicht mit allen Messwerten**; bei Berührung blendet es weich (250 ms) zurück auf die vorherige Seite.

| Seite | Inhalt |
|---|---|
| Übersicht | Großer Ampel-Ring (446 px) mit schlechtestem Schadstoff und führender Metrik |
| CO₂ | Großer Wert, Ring 400–2400 ppm und Verlaufskurve im Hintergrund |
| Partikel | PM2.5 groß mit Ring und Kurve; PM1.0 / PM4.0 / PM10 darunter |
| Gase | VOC- und NOx-Index in zwei vergrößerten Ringen (188 px) mit Verlaufsdiagramm |
| Klima | Temperatur (`°C`) und Feuchte mit getrennten farbigen Überschriften und Doppelkurve |
| Lärm | Schallpegel in dB mit Ring 30–90 dB und Verlauf (siehe Kalibrierungshinweis) |

Die Grenzwerte stammen zentral aus `k_bands` in [`main/air.c`](main/air.c):

| Messgröße | Stufen: GUT · MÄSSIG · MITTEL · SCHLECHT · SEHR SCHLECHT |
|---|---|
| CO₂ (ppm) | 800 · 1000 · 1400 · 2000 |
| PM1.0 und PM2.5 (µg/m³) | 10 · 20 · 25 · 50 |
| PM4.0 und PM10 (µg/m³) | 20 · 40 · 50 · 100 |
| VOC-Index | 150 · 250 · 400 · 450 |
| NOx-Index | 20 · 150 · 300 · 400 |
| Lärm (dB)* | 45 · 55 · 65 · 75 |

\* **Temperatur** (Ideal 19–25 °C), **Luftfeuchtigkeit** (Ideal 40–60 % r.F.) und **Lärm** fließen **nicht** in die globale Luftqualitätsampel ein.

#### Displaysprachen & Schriften

Das Display unterstützt **Deutsch** (Standard), **Englisch** und **Spanisch**. Da LVGLs Montserrat-Schriften nur ASCII enthalten, ergänzt eine schlanke **Fallback-Schrift** (`main/fonts/`, ~37 KB) gezielt die deutschen Umlaute `ÄÖÜäöüß` über RAM-Deskriptoren (`main/fonts/fonts.c`). Spanische Displaytexte verzichten bewusst auf Akzente (`Particulas`, `ug/m3`). MQTT-Statuswerte bleiben stets Englisch.

### Weboberfläche, Wartung & Backup

Konfigurierbar sind: WLAN, MQTT, Gerätename, Discovery-Präfix, Sprache, Zeitzone & NTP, normale und gedimmte Helligkeit (Live-Schieberegler, `0` = komplett aus), frei wählbare Dimmer-Zeit in Sekunden (`0` = nie bis `86400`), Burn-in-Schutz getrennt für gedimmten und aktiven Modus, sichtbare Seiten (Bitmaske für alle 6 Seiten), Diagramm-Zeitfenster (30 min–24 h), Temperatur-Offset, Höhe über NN, CO₂-ASC, Lärm-Kalibrierungs-Offset sowie der CO₂-Alarm (ein/aus, Alarmschwelle, Rücksetzschwelle mit Hysterese, Lautstärke).

- **Live-Übernahme vs. Neustart:** Helligkeit, gedimmte Helligkeit, Dimmer-Zeit, Burn-in-Schutz, Diagramm-Zeitfenster, Lärm-Offset und CO₂-Alarmeinstellungen wirken **sofort ohne Neustart**. Ein Neustart erfolgt nur noch bei Änderungen an WLAN, MQTT, Sprache, Zeitzone/NTP, sichtbaren Seiten oder SEN66-Hardwareparametern (`temp_offset`, `altitude_m`, `co2_asc`).
- **Hysterese beim CO₂-Alarm:** Der Alarm löst oberhalb von `alarm_co2_ppm` aus und verstummt erst unterhalb von `alarm_clear_ppm`. Vertauschte Werte korrigiert das Panel automatisch.
- **Wartung:** Manuelle und automatische wöchentliche **Lüfterreinigung** (Zeitpunkt in NVS gespeichert), Lautsprechertest, Neustart, **OTA-Upload (`.bin`)** und erzwungene **CO₂-Rekalibrierung** (nur im Freien nach 5 min bei 420 ppm — schreibt dauerhaft in das Sensor-EEPROM; wird sicher im Sensor-Task ausgeführt, VOC-Zustand bleibt erhalten).
- **Backup & Restore:** Alle Einstellungen lassen sich als JSON herunterladen (*ohne* oder *mit Passwörtern im Klartext*) und über eine Datei wiederherstellen.
- **Sicherheitshinweis:** Das Webpanel besitzt **bewusst kein Passwort**. Im lokalen Netz kann jeder Einstellungen ändern oder Firmware per `/api/ota` aufspielen.

### Sensor-Abstimmung, Schallpegelmesser & Gehäuse

- **VOC- und NOx-Indizes** sind adaptiv und lernen in den ersten Stunden das typische Raumklima (100 bzw. 1).
- **Temperatur-Offset** wird direkt im SEN66 hinterlegt und korrigiert automatisch die relative Feuchte. Vor dem Setzen bitte [Hinweise zur Messung von Abweichungen](#hinweise-zur-messung-von-abweichungen) lesen.
- **Höhe über NN** beeinflusst die optische CO₂-Messung; **CO₂-ASC** (Standard: an) setzt regelmäßiges Lüften voraus.

#### Schallpegelmesser (ES7210)

Zwei Mikrofone hängen am separaten ADC **ES7210** (`0x40`; der ES8311 ist nur Ausgang). Der Standard-Offset liegt bei **112 dB**, kalibriert über zwei Messpunkte gegen eine Schallpegel-App mit Energie-Mittelung:

| Szenario | Referenz | Monitor | Offset |
|---|---|---|---|
| Raumruhe | 54,6 dB | −57,8 dBFS | 112,4 |
| Musik | 64,2 dB | −48,1 dBFS | 112,2 |

- **Momentanwert:** 125-ms-RMS („Fast“-Bewertung), daher stärkere Schwankungen als bei minutenweise mittelnden Geräten.
- **Grundrauschen:** ca. **43 dB** (−69,2 dBFS bei gestopptem Lüfter).
- **Keine A-Bewertung (dBA):** Roh-RMS erfasst auch tiefe Frequenzen; daher verlässlich vor allem ab ca. **50–55 dB**.
- **Lüftereinfluss des SEN66:** misst etwa **0,9 dB** Differenz am Boden (~36 dB SPL Eigenanteil) und ist in normalen Räumen praktisch irrelevant.

#### Gehäuse & Luftführung

Der SEN66 besitzt zwei Einlässe (quadratische Öffnung + Membran) und einen Auslass (Lüfter) auf derselben Seite. Nach [Sensirions Design-Richtlinien](https://sensirion.com/media/documents/EA641247/6977159F/PS_AN_SEN6x_Mechanical_Design_and_Assembly_Guidelines_D1.pdf) müssen Ein- und Auslass voneinander getrennt und gegenüber dem warmen Gehäuseinneren abgedichtet sein (Mindestquerschnitte: **56 mm² je Einlass**, **148 mm² Auslass**; Öffnungen nicht nach oben ausrichten). Das **AirRing-Gehäuse** erfüllt beides nachweislich: **+0,4 °C** Abweichung zu einem unabhängigen Thermometer und **9,7 min vs. 8,7 min** Abklingzeit beim PM2.5-Rauchtest.

#### Hinweise zur Messung von Abweichungen

22 Stunden Parallelmessung gegen einen Qingping Air Monitor 2 und ein drittes unabhängiges Thermometer zeigen:
- **Zwei Geräte liefern nur die Differenz, nie die Wahrheit:** Der Feuchte-Unterschied (+8,9 %) stammte vom Qingping, der SEN66 lag lediglich **+0,4 °C** neben der Referenz (innerhalb ±0,5 °C Toleranz).
- **Immer 24 Stunden messen:** Die Temperaturdifferenz schwankte zwischen +0,20 und +1,30 °C über Tag und Nacht.
- **Mehrere CO₂-Konzentrationen prüfen:** Die Abweichung war eine **Steigung** (`SEN66 = 1,20 × Qingping − 138`, Kreuzung bei 675 ppm), kein konstanter Nullpunkt-Fehler.
- **ASC war korrekt:** Ein Nachmittag bei 403 ppm wirkte verdächtig tief, stieg nachts im geschlossenen Raum jedoch sauber bis 831 ppm an.
- **Fazit:** Ab Werk wird **kein Offset** gesetzt.

### Desktop-Simulator

Kompiliert dieselbe UI und Logik (`air.c`, `history.c`, `ui.c`) gegen SDL2 auf dem PC:

```bash
brew install sdl2                      # macOS (Linux: apt install libsdl2-dev)
idf.py build                           # einmalig, damit LVGL geladen wird
cd sim && cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j
./build/sen66_sim --lang de --page 2 --scenario bad --warp 60
./build/sen66_sim --offset 2400 --shots /tmp/caps 5
```

### Projektstruktur & Status

```
main/
  app_main.c      Startreihenfolge, FreeRTOS-Tasks und Zeitabgleich
  board.h         Verifiziertes Pinout der Platine
  display.c       CO5300 (QSPI) + CST9217 + LVGL-Portierung + HW-Dimming
  sen66.c         I2C-Treiber (eigener Bus 1, CRC-8, Auto-Scan)
  air.c           Kernlogik: Metriken, Schwellenwerte, Stufen, Farben
  history.c       24-h-Ringpuffer in PSRAM
  ui.c            6 Seiten + Ruhemodus + Fading + Burn-in (reines LVGL)
  i18n.c          Sprachverwaltung (DE / EN / ES)
  mic.c           ES7210-Dual-Mikrofon / Schallpegelmessung
  sound.c         ES8311-Audioausgang für CO2-Alarm
  pmu_axp2101.c   Power-Management & Akkuüberwachung
  rtc_pcf85063.c  Echtzeituhr (RTC ohne Netzwerk)
  net.c           WLAN (WPA3/PMF, Portal) + SNTP
  ha_mqtt.c       HA-Autodiscovery (mehrsprachig) & MQTT-Publisher
  webcfg.c        Webserver, Live-Settings, JSON-API, Backup & OTA
  settings.c      Persistente Speicherung im NVS
  version.h       Firmware-Version (1.7.2)
  fonts/          Montserrat-Fallback-Schriften für Umlaute (SIL OFL 1.1)
sim/              SDL2-Desktop-Simulator (nutzt air.c, history.c, ui.c)
docs/             Web-Flasher (index.html, manifest.json), CABLEADO.md, MQTT.md, HOMEBRIDGE.md
```

`air.c`, `history.c` und `ui.c` enthalten keinen ESP-IDF-Code und laufen identisch im Simulator.

**Status:** Auf echter Hardware (**Waveshare ESP32-S3-Touch-AMOLED-1.75** + **Sensirion SEN66**) verifiziert und im Einsatz. Firmware **v1.7.2** kompiliert mit ESP-IDF 5.5.2 und LVGL 9 **komplett ohne Compiler-Warnungen**. Eine vollständige Übersicht aller Erweiterungen findet sich in **[AENDERUNGEN.md](AENDERUNGEN.md)**.

### Lizenz & Danksagung

**[PolyForm Noncommercial 1.0.0](LICENSE).** Frei nutzbar, änderbar und teilbar für alle **nicht-kommerziellen Zwecke** (Privat, Forschung, Lehre, gemeinnützig). Kein zertifiziertes Messgerät — keine Gewährleistung.
- Schriften in `main/fonts/`: [SIL OFL 1.1](main/fonts/NOTICE.md).
- Abhängigkeiten (ESP-IDF, LVGL, Espressif-/Waveshare-Komponenten): eigene permissive Lizenzen.
- 3D-Gehäuse: separate Lizenz auf MakerWorld.

Dank an **[PowerDot Air](https://makerworld.com/es/models/3029930-powerdot-air-home-assistant-air-sensor)** (Scoolt96), **Sensirion** ([raspberry-pi-i2c-sen66](https://github.com/Sensirion/raspberry-pi-i2c-sen66)), **Espressif** (ESP-IDF / [es8311](https://components.espressif.com/components/espressif/es8311)) und **Waveshare** ([HARDWARE_REFERENCE.md](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75) — Achtung: es gilt die Platinen-Beschriftung!).

[⬆ Top](#airring--monitor-sen66) · [Deutsch](#deutsch) · [English](#english) · [Español](#español)

---

## English

**3D-printable enclosure on MakerWorld: [AirRing](https://makerworld.com/en/models/3199590-airring-air-quality-monitor-mqtt)**

Air quality monitor for the **Waveshare ESP32-S3-Touch-AMOLED-1.75** (466×466 round, CO5300 over QSPI, CST9217 touch) with a **Sensirion SEN66**, standalone display, and **Home Assistant** MQTT autodiscovery.

Inspired by Scoolt96's [PowerDot Air](https://makerworld.com/es/models/3029930-powerdot-air-home-assistant-air-sensor) on the Waveshare 1.46" LCD. Since its [firmware is closed-source](https://github.com/Scoolt96/PowerDot-fw) (only `.bin` files are published), this is a clean-room implementation built from scratch for the round AMOLED: CO5300 QSPI driver, CST9217 touch, RTC for history, and a desktop simulator for fast UI iteration.

### Features

- **Ten measured metrics in total:** Nine from the Sensirion SEN66 (**CO₂**, **PM1.0 / PM2.5 / PM4.0 / PM10**, **VOC index**, **NOx index**, **temperature**, and **humidity**) plus **sound level (dB)** from the onboard dual microphones (**ES7210**).
- **Six swipeable pages** on the round AMOLED screen plus an **idle screen** showing all metrics at a glance.
- **Optimized 1.75" AMOLED layout:** Edge-to-edge 446 px gauge rings (`RING_D = 446`), synchronized 22 px track and indicator arcs with rounded caps, centered via `UI_X_OFFSET = 4`, enlarged typography (48 px clock & main status, 28 px headings/values, real `°C` symbol, separate colored Temperature/Humidity headings on the Climate page).
- **Green WiFi / MQTT status indicator:** As soon as WiFi is connected, the status text (`wifi` or `wifi + mqtt`) below the clock glows **green** (gray when disconnected).
- **Stepless Dimming, Smooth Fading, Touch Wakeup & Burn-in Protection:**
  - Combined CO5300 hardware dimming (`0x53` / `0x51`) and black LVGL software dimming overlay (`lv_layer_top()`) down to `0` (completely off/black).
  - Smooth animated fade-out (**500 ms**) on dim and fade-in (**250 ms**) on touch wakeup.
  - Reliable touch and swipe wakeup directly on the tileview.
  - **AMOLED Burn-in Protection (Pixel-Shift):** Shifts the UI ±3 px every 60 s along a 9-point path; independently configurable in the web panel for **dimmed/idle mode** (default: on) and **active/undimmed mode** (default: off). Resets cleanly to `(0, 0)` on wakeup when disabled in active mode.
- **WiFi WPA3-Personal (SAE) & PMF:** Connects reliably to WPA2/WPA3 transition-mode routers (e.g. FRITZ!Box) via `CONFIG_ESP_WIFI_ENABLE_WPA3_SAE=y` and `pmf_cfg.capable = true`, with human-readable disconnect-reason logging.
- **Automatic Home Assistant discovery** via MQTT (12 standard entities + 4 optional battery diagnostic entities) plus **HomeKit** support via Homebridge ([guide](docs/HOMEBRIDGE.md)).
- **100% local:** No cloud, no account, no telemetry. Keeps working autonomously if the network goes down.
- **Web panel** (currently in German) with **live setting updates** (no unnecessary reboots), JSON **backup & restore**, **WiFi OTA updates**, and a **browser web flasher** ([docs/index.html](docs/index.html)).
- **Acoustic CO₂ alarm** with hysteresis and adjustable volume.
- **Battery operation** with an automatic power-saving profile when unplugged (~5–6 h measured with a 1000 mAh cell).
- **Display languages:** **German** (default), **English**, and **Spanish**.

### Parts

| Part | Notes |
|---|---|
| Waveshare ESP32-S3-Touch-AMOLED-1.75 | SKU 31261 (-B and -G variants also work) — [Waveshare Store](https://www.waveshare.com/esp32-s3-touch-amoled-1.75.htm) or **-G** on Amazon: 🇪🇸 [.es](https://www.amazon.es/dp/B0F7XWWMJW?tag=capsuleradar-21) · 🇺🇸 [.com](https://www.amazon.com/dp/B0F7XWWMJW?tag=capsuleradar-20) · 🇩🇪 [.de](https://www.amazon.de/dp/B0F7XWWMJW?tag=capsulerada03-21) · 🇬🇧 [.co.uk](https://www.amazon.co.uk/dp/B0F7XWWMJW?tag=capsulerada0d-21) · 🇮🇹 [.it](https://www.amazon.it/dp/B0F7XWWMJW?tag=capsulerada08-21) · 🇫🇷 [.fr](https://www.amazon.fr/dp/B0F7XWWMJW?tag=capsulerada0e-21) · 🇯🇵 [.co.jp](https://www.amazon.co.jp/dp/B0F7XWWMJW?tag=capsuleradar-22) · 🇨🇦 [.ca](https://www.amazon.ca/dp/B0F7XWWMJW?tag=capsulerada09-20) |
| Sensirion SEN66 | 3.3 V ±5 %, I2C, includes 6-pin JST GH cable — from distributors ([Mouser](https://www.mouser.com/c/?q=SEN66), [DigiKey](https://www.digikey.com/en/products/result?keywords=SEN66)); not sold on Amazon |
| 4 wires to the 8-pin header | 3V3, GND, SDA, SCL |
| 3× M2×6 screws | Fasten the board to the bezel ring — 🇪🇸 [Amazon.es](https://www.amazon.es/s?k=tornillos+M2x6&tag=capsuleradar-21) · 🇺🇸 [Amazon.com](https://www.amazon.com/s?k=M2x6+machine+screws&tag=capsuleradar-20) |
| [AirRing enclosure](https://makerworld.com/en/models/3199590-airring-air-quality-monitor-mqtt) | 3D-printable, 0.24 mm layer height, 2 walls, 15 % infill |
| USB-C cable | Power and flashing |

<sub>Amazon links are affiliate links; as an Amazon Associate I earn from qualifying purchases.</sub>

### Wiring — Read Before Connecting

**The SEN66 responds on I2C address `0x6B`, the exact same address as the soldered QMI8658 IMU.** They cannot share a bus. The sensor therefore runs on a **second I2C bus** (port 1) on the expansion header at 100 kHz (the SEN66 maximum), while the onboard bus (touch, PMU, RTC, IMU, audio) stays at 400 kHz. Bonus: the sensor does not contend with the touch controller.

**Full schematic: [docs/CABLEADO.md](docs/CABLEADO.md).** Wire by the **silkscreen label**, not pin numbers:

| SEN66 | Wire | → | Board label |
|---|---|---|---|
| 1 VDD | red | → | **3V3** (not VBUS — that is 5 V!) |
| 2 GND | black | → | **GND** |
| 3 SDA | green | → | **IO17** |
| 4 SCL | yellow | → | **IO18** |

Blue and violet (sensor pins 5 and 6) are left unconnected. The actual header order is `IO18 IO17 IO16 RXD TXD 3V3 GND VBUS`, which does **not** match pins 1..8 in the [official hardware reference](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75/blob/main/HARDWARE_REFERENCE.md).

If wired differently, the firmware automatically scans candidate header pin pairs at boot and prints the working pair:

```
W (1234) sen66: no responde en SDA=17 SCL=18, barriendo header
I (1500) sen66: producto: 'SEN66'
W (1500) sen66: encontrado en SDA=16 SCL=17 (no en los de board.h); fija esos valores en BOARD_SEN66_PIN_*
```

Detection verifies the product name begins with `SEN6` rather than just checking for an I2C ACK. Update `main/board.h` and rebuild.

The SEN66 fan causes **current peaks up to 350 mA**. In practice the AXP2101 buck handles it fine, but use a USB-C charger rated at **1 A or more** (avoid unpowered hubs). Brownouts, CRC errors, or `fan_error` indicate power sag — use a separate 3.3 V supply sharing GND if needed.

### Installation, Building & Flashing

#### Option 1 — Browser Web Flasher & WiFi OTA (`docs/index.html`)

- **WiFi OTA update (recommended for existing devices):** Download [`docs/monitor_sen66.bin`](docs/monitor_sen66.bin) and upload it in the web panel under **Wartung → Firmware aktualisieren (.bin)** (Maintenance → Update firmware). WiFi, MQTT, and all settings are preserved.
- **Fresh USB install (erases all data):** Use Chrome/Edge with [docs/index.html](docs/index.html) (ESP Web Tools) and [`docs/manifest.json`](docs/manifest.json), which flashes separate partition binaries (`bootloader.bin`, `partition-table.bin`, `ota_data_initial.bin`, `monitor_sen66.bin`). If the device is already configured, download a JSON backup **with passwords** from the web panel first.

#### Option 2 — Build from Source (ESP-IDF ≥ 5.3, tested 5.5.2)

```bash
source ~/esp/esp-idf/export.sh
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/cu.usbmodem1101 flash monitor
```

For Windows / VS Code instructions, see **[vs_code_build_flash_anleitung.md](vs_code_build_flash_anleitung.md)**.

The component manager automatically fetches LVGL 9, `esp_lvgl_port`, `esp_lcd_co5300`, and `esp_lcd_touch_cst9217`. The partition table provides **two 4 MB app slots** for browser OTA updates.

### First Boot & WiFi

1. Without saved WiFi credentials, the device opens an open access point named **`SEN66-XXXXXX`** (shown on screen).
2. Connect and open **http://192.168.4.1**.
3. Enter WiFi credentials and optional MQTT broker (`mqtt://192.168.1.10:1883`), then save.
4. After reboot, the web panel is available at the IP displayed on screen.

If WiFi fails 8 times in a row (e.g. password change), the portal reopens automatically without erasing your configuration. **WPA3-Personal (SAE)** and **PMF** (`capable = true`, `required = false`) ensure reliable connections to WPA2/WPA3 transition-mode routers such as FRITZ!Box.

### Home Assistant

Broker setup and verification are documented in **[docs/MQTT.md](docs/MQTT.md)**. In Home Assistant go to **Settings → Devices & Services → Add Integration → MQTT** and point it to your broker — **no YAML required**.

On connect, retained autodiscovery messages are published to `homeassistant/sensor/sen66-xxxxxx/<key>/config`, creating **one device with 12 standard entities**:
- The **9 SEN66 sensors** (CO₂, PM1.0, PM2.5, PM4.0, PM10, VOC index, NOx index, temperature, humidity),
- **Noise** (`sound_pressure`, dB),
- **Overall air quality** (`level`),
- **WiFi signal** (`rssi`, diagnostic).

**With a battery attached, 4 extra diagnostic entities appear:** battery level (`battery`, %), cell voltage (`bat_mv`, mV), plus binary sensors for *charging* (`charging`) and *USB power* (`usb`). They are omitted when no battery is detected on broker connect (reboot after adding a battery).

#### Automatic Language Support in Home Assistant

Standard entities with a native `device_class` (`temperature`, `humidity`, `carbon_dioxide`, `sound_pressure`, `pm1`, `pm25`, `pm10`, `battery`, `voltage`, `battery_charging`, `plug`) omit any hardcoded `"name"` field, so Home Assistant automatically names them **in the user's HA UI language**. The overall air quality entity (`level`, no `device_class`) dynamically uses the configured device language (`Luftqualität` / `Air quality` / `Calidad del aire`).

> **Upgrading from older firmware?** Delete the device once under **Settings → Devices & Services → MQTT** so Home Assistant re-discovers the localized names.

- **State topic:** `sen66-xxxxxx/state` (JSON every 10 s).
- **Availability:** `sen66-xxxxxx/status` with *Last Will and Testament (LWT)*.

The `level` state stays untranslated in English (`good`, `fair`, `moderate`, `poor`, `bad`) so automations do not break when changing display language. Optional template sensor & automation examples:

```yaml
template:
  - sensor:
      - name: "Air quality (label)"
        state: >
          {{ {'good':'Good','fair':'Fair','moderate':'Moderate',
              'poor':'Poor','bad':'Very poor'}.get(
              states('sensor.monitor_sen66_air_quality'), 'Unknown') }}
```

```yaml
trigger:
  - platform: numeric_state
    entity_id: sensor.monitor_sen66_co2
    above: 1200
```

#### Long-Term Statistics vs. Detailed History

- **Long-term statistics:** Hourly min/max/mean, **never purged** (automatic via `state_class: measurement`).
- **Detailed history:** Every 10-second sample, purged after **10 days** by default (~15,000 rows/day, ~80 MB for 30 days). Exclude WiFi RSSI (~1,700 rows/day) if extending retention:

```yaml
recorder:
  purge_keep_days: 30
  commit_interval: 30
  exclude:
    entities:
      - sensor.monitor_sen66_wifi
```

### HomeKit (without Home Assistant)

Use Homebridge + `homebridge-mqttthing` with the same broker ([docs/MQTT.md](docs/MQTT.md)) to expose the monitor to Apple **Home** and Siri. Ready-to-paste configs and caveats are in **[docs/HOMEBRIDGE.md](docs/HOMEBRIDGE.md)**. Leave the **discovery prefix** empty in the web panel.

### Display, Pages & Thresholds

**Six swipeable pages** (no auto-rotation). After `screen_timeout_s` of inactivity, the display smoothly fades down (500 ms) into the **idle screen** showing all metrics; touching wakes it smoothly (250 ms) back to the previous page.

| Page | Content |
|---|---|
| Overview | Large traffic-light ring (446 px) showing the worst pollutant and leading metric |
| CO₂ | Large reading, 400–2400 ppm arc, and background history chart |
| Particles | Large PM2.5 with ring and curve; PM1.0 / PM4.0 / PM10 underneath |
| Gases | VOC and NOx indices in two enlarged rings (188 px) with history chart |
| Climate | Temperature (`°C`) and humidity with separate colored headings and dual-axis curve |
| Noise | Sound level in dB with 30–90 dB ring and chart (see calibration note) |

Thresholds are defined in `k_bands` in [`main/air.c`](main/air.c):

| Metric | Boundaries: GOOD · FAIR · MODERATE · POOR · VERY POOR |
|---|---|
| CO₂ (ppm) | 800 · 1000 · 1400 · 2000 |
| PM1.0 and PM2.5 (µg/m³) | 10 · 20 · 25 · 50 |
| PM4.0 and PM10 (µg/m³) | 20 · 40 · 50 · 100 |
| VOC index | 150 · 250 · 400 · 450 |
| NOx index | 20 · 150 · 300 · 400 |
| Noise (dB)* | 45 · 55 · 65 · 75 |

\* **Temperature** (ideal 19–25 °C), **humidity** (ideal 40–60 %RH), and **noise** do **not** feed into the global air-quality traffic light.

#### Display Languages & Fonts

Display languages: **German** (default), **English**, and **Spanish**. Because LVGL's built-in Montserrat fonts only include ASCII glyphs, a compact fallback font (`main/fonts/`, ~37 KB) adds the German umlauts `ÄÖÜäöüß` via RAM font descriptors (`main/fonts/fonts.c`). Spanish UI strings intentionally omit accents (`Particulas`, `ug/m3`). MQTT tokens stay English.

### Web Panel, Maintenance & Backup

Configurable options include WiFi, MQTT, device name, discovery prefix, language, timezone & NTP, normal and dimmed brightness (live sliders, `0` = completely off), free-entry numeric dim timeout (`0` = never to `86400` s), burn-in protection toggles (dimmed/active mode separately), visible pages bitmask (6 pages), chart span (30 min–24 h), temperature offset, altitude, CO₂ ASC, noise offset, and CO₂ alarm (enable, trigger threshold, clear threshold with hysteresis, volume).

- **Live apply vs. reboot:** Brightness, dimmed brightness, dim timeout, burn-in protection, chart span, noise offset, and CO₂ alarm settings take effect **immediately without rebooting**. A reboot only happens when WiFi, MQTT, language, timezone/NTP, visible pages, or SEN66 hardware settings (`temp_offset`, `altitude_m`, `co2_asc`) change.
- **CO₂ alarm hysteresis:** Triggers above `alarm_co2_ppm` and clears only below `alarm_clear_ppm`; inverted values are auto-corrected.
- **Maintenance:** Manual and automatic weekly **fan cleaning** (last epoch stored in NVS), speaker test, reboot, **OTA `.bin` upload**, and forced **CO₂ recalibration** (only outdoors after 5 min at 420 ppm — persisted in sensor EEPROM; executed safely by the sensor task while preserving VOC learning state).
- **Backup & Restore:** Download JSON settings (*without* or *with plaintext passwords*) and restore from a JSON file.
- **Security note:** The web panel intentionally has **no password**. Anyone on your local network can modify settings or upload firmware via `/api/ota`.

### Sensor Tuning, Sound Meter & AirRing Enclosure

- **VOC and NOx indices** are adaptive and need several hours to learn your baseline environment (100 and 1).
- **Temperature offset** is programmed directly inside the SEN66 so relative humidity is corrected as well — read [Measuring deviations](#measuring-deviations) before applying one.
- **Altitude** compensates the optical CO₂ sensor; **CO₂ ASC** (enabled by default) expects periodic fresh air.

#### Sound Meter (ES7210)

Two onboard microphones connect to a separate **ES7210** ADC (`0x40`; ES8311 is output only). The default offset is **112 dB**, calibrated against a phone sound-meter app using energy-averaged windows at two levels:

| Scenario | Reference | Monitor | Offset |
|---|---|---|---|
| Quiet room | 54.6 dB | −57.8 dBFS | 112.4 |
| Music | 64.2 dB | −48.1 dBFS | 112.2 |

- **Instantaneous reading:** 125 ms fast RMS, so it fluctuates more than minute-averaged consumer meters.
- **Noise floor:** ~**43 dB** (−69.2 dBFS with fan stopped).
- **Unweighted (no A-weighting):** Raw RMS includes low-frequency rumble; readings are most meaningful above **~50–55 dB**.
- **SEN66 fan contribution:** ~**0.9 dB** at the floor (~36 dB SPL), negligible in normal rooms.

#### Enclosure & Airflow

The SEN66 has two inlets (square opening + membrane) and one outlet (fan) on the same face. Per [Sensirion's mechanical guidelines](https://sensirion.com/media/documents/EA641247/6977159F/PS_AN_SEN6x_Mechanical_Design_and_Assembly_Guidelines_D1.pdf), inlets and outlet must be separated and sealed from warm internal electronics (minimum duct areas: **56 mm² per inlet**, **148 mm² outlet**; avoid facing openings upward). The **AirRing enclosure** is verified on both counts: **+0.4 °C** vs an independent thermometer and **9.7 min vs 8.7 min** PM2.5 decay in an incense test.

#### Measuring deviations

22 hours of side-by-side logging against a Qingping Air Monitor 2 and an independent thermometer showed:
- **Two devices only show their difference, not who is right:** The humidity gap (+8.9 %) belonged to the Qingping; the SEN66 was only **+0.4 °C** from the reference (within its ±0.5 °C tolerance).
- **Always measure a full 24 h cycle:** The temperature delta drifted between +0.20 and +1.30 °C across day and night.
- **Test multiple CO₂ concentrations:** The discrepancy was a **slope** (`SEN66 = 1.20 × Qingping − 138`, crossing at 675 ppm), not a constant offset.
- **ASC worked properly:** Five hours at 403 ppm looked suspiciously pinned, but overnight in a closed room it climbed smoothly to 831 ppm.
- **Conclusion:** **No default offset** is applied.

### Desktop Simulator

Compiles the exact same UI and logic (`air.c`, `history.c`, `ui.c`) against SDL2:

```bash
brew install sdl2                      # macOS (Linux: apt install libsdl2-dev)
idf.py build                           # once, so LVGL is downloaded
cd sim && cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j
./build/sen66_sim --lang en --page 2 --scenario bad --warp 60
./build/sen66_sim --offset 2400 --shots /tmp/caps 5
```

### Project Structure & Status

```
main/
  app_main.c      Boot sequence, FreeRTOS tasks, clock sync
  board.h         Verified board pinout
  display.c       CO5300 (QSPI) + CST9217 + LVGL port + HW dimming
  sen66.c         I2C driver (bus 1, CRC-8, auto-scan)
  air.c           Pure logic: metrics, thresholds, levels, colors
  history.c       24 h ring buffer in PSRAM
  ui.c            6 pages + idle + fading + burn-in (pure LVGL)
  i18n.c          Localization (DE / EN / ES)
  mic.c           ES7210 dual microphones / sound meter
  sound.c         ES8311 audio output for CO2 alarm
  pmu_axp2101.c   Power management & battery monitoring
  rtc_pcf85063.c  RTC (timekeeping without network)
  net.c           WiFi (WPA3/PMF, captive portal) + SNTP
  ha_mqtt.c       HA autodiscovery (localized) & MQTT publisher
  webcfg.c        Web server, live settings, JSON API, backup & OTA
  settings.c      NVS persistence
  version.h       Firmware version (1.7.2)
  fonts/          Montserrat fallback fonts for umlauts (SIL OFL 1.1)
sim/              SDL2 desktop simulator (reuses air.c, history.c, ui.c)
docs/             Web flasher (index.html, manifest.json), CABLEADO.md, MQTT.md, HOMEBRIDGE.md
```

`air.c`, `history.c`, and `ui.c` have zero ESP-IDF dependencies and compile identically on the desktop.

**Status:** Verified and running on real hardware (**Waveshare ESP32-S3-Touch-AMOLED-1.75** + **Sensirion SEN66**). Firmware **v1.7.2** builds cleanly with ESP-IDF 5.5.2 and LVGL 9 with **zero compiler warnings**. Full changelog of enhancements: **[AENDERUNGEN.md](AENDERUNGEN.md)** (German).

### License & Acknowledgments

**[PolyForm Noncommercial 1.0.0](LICENSE).** Free to use, modify, and share for any **noncommercial purpose** (personal, research, education, nonprofits). Not a certified measuring instrument — provided without warranty.
- Fonts in `main/fonts/`: [SIL OFL 1.1](main/fonts/NOTICE.md).
- Dependencies (ESP-IDF, LVGL, Espressif/Waveshare components): permissive licenses.
- 3D enclosure: separate license on MakerWorld.

Thanks to **[PowerDot Air](https://makerworld.com/es/models/3029930-powerdot-air-home-assistant-air-sensor)** (Scoolt96), **Sensirion** ([raspberry-pi-i2c-sen66](https://github.com/Sensirion/raspberry-pi-i2c-sen66)), **Espressif** (ESP-IDF / [es8311](https://components.espressif.com/components/espressif/es8311)), and **Waveshare** ([HARDWARE_REFERENCE.md](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75) — follow the PCB silkscreen!).

[⬆ Top](#airring--monitor-sen66) · [Deutsch](#deutsch) · [English](#english) · [Español](#español)

---

## Español

**Carcasa imprimible en MakerWorld: [AirRing](https://makerworld.com/en/models/3199590-airring-air-quality-monitor-mqtt)**

Monitor de calidad del aire para la **Waveshare ESP32-S3-Touch-AMOLED-1.75** (466×466 redonda, CO5300 por QSPI, táctil CST9217) con un **Sensirion SEN66**, pantalla autónoma y autodescubrimiento en **Home Assistant** por MQTT.

Inspirado en el [PowerDot Air](https://makerworld.com/es/models/3029930-powerdot-air-home-assistant-air-sensor) de Scoolt96 sobre la Waveshare 1.46" LCD. Su [firmware es cerrado](https://github.com/Scoolt96/PowerDot-fw) (solo publica los `.bin`), así que esto es una implementación nueva desde cero para la AMOLED redonda: driver CO5300 por QSPI, táctil CST9217, RTC para el histórico y un simulador de escritorio para iterar la pantalla.

### Qué hace

- **Diez magnitudes medidas:** Nueve con el Sensirion SEN66 (**CO₂**, **PM1.0 / PM2.5 / PM4.0 / PM10**, **índice VOC**, **índice NOx**, **temperatura** y **humedad**) más el **nivel sonoro (dB)** con los dos micrófonos integrados (**ES7210**).
- **Seis páginas deslizables** en la pantalla AMOLED redonda, más una **vista de reposo** que las muestra todas de un vistazo.
- **Diseño optimizado para AMOLED de 1,75":** Anillos de 446 px de borde a borde (`RING_D = 446`), pista e indicador sincronizados a 22 px con extremos redondeados, centrado exacto (`UI_X_OFFSET = 4`) y tipografía ampliada (reloj y estado principal de 48 px, títulos/valores de 28 px, símbolo `°C` real y cabeceras separadas en color para Temperatura y Humedad).
- **Indicador de estado WiFi / MQTT en verde:** En cuanto el WiFi está conectado, el texto (`wifi` o `wifi + mqtt`) debajo del reloj se ilumina en **verde** (gris sin conexión).
- **Atenuación continua, fundido suave, despertar táctil y protección anti burn-in:**
  - Atenuación combinada por hardware (registros CO5300 `0x53` / `0x51`) y capa negra por software en LVGL (`lv_layer_top()`) hasta el valor `0` (pantalla completamente apagada).
  - Fundido animado suave al atenuar (**500 ms**) y al despertar (**250 ms**).
  - Despertar fiable al tocar o deslizar directamente sobre el tileview.
  - **Protección anti burn-in AMOLED (pixel-shift):** Desplaza la interfaz ±3 px cada 60 s en un patrón de 9 puntos; configurable por separado en el panel web para **modo atenuado/reposo** (activado por defecto) y **modo activo** (desactivado por defecto). Al despertar vuelve exactamente a `(0, 0)` si está desactivado en modo activo.
- **WiFi WPA3-Personal (SAE) y PMF:** Conexión fiable con routers en modo mixto WPA2/WPA3 (p. ej. FRITZ!Box) mediante `CONFIG_ESP_WIFI_ENABLE_WPA3_SAE=y` y `pmf_cfg.capable = true`, con motivos de desconexión legibles en el log.
- **Autodescubrimiento en Home Assistant** por MQTT (12 entidades estándar + 4 opcionales de batería) y soporte para **HomeKit** vía Homebridge ([guía](docs/HOMEBRIDGE.md)).
- **Todo local:** Sin nube, sin cuenta y sin telemetría. Sigue funcionando con la red caída.
- **Panel web** (actualmente en alemán) con **aplicación en vivo** de ajustes (sin reinicios innecesarios), **copia de seguridad y restauración JSON**, **actualizaciones OTA por WiFi** y **flasheador web en navegador** ([docs/index.html](docs/index.html)).
- **Aviso sonoro de CO₂** con histéresis y volumen ajustable.
- **Funciona con batería**, con perfil de ahorro automático al desenchufar (~5–6 h medidas con una celda de 1000 mAh).
- **Idiomas de pantalla:** **Alemán** (por defecto), **inglés** y **español**.

### Piezas

| Pieza | Notas |
|---|---|
| Waveshare ESP32-S3-Touch-AMOLED-1.75 | SKU 31261 (las variantes -B y -G también sirven) — [tienda Waveshare](https://www.waveshare.com/esp32-s3-touch-amoled-1.75.htm) o la **-G** en Amazon: 🇪🇸 [.es](https://www.amazon.es/dp/B0F7XWWMJW?tag=capsuleradar-21) · 🇺🇸 [.com](https://www.amazon.com/dp/B0F7XWWMJW?tag=capsuleradar-20) · 🇩🇪 [.de](https://www.amazon.de/dp/B0F7XWWMJW?tag=capsulerada03-21) · 🇬🇧 [.co.uk](https://www.amazon.co.uk/dp/B0F7XWWMJW?tag=capsulerada0d-21) · 🇮🇹 [.it](https://www.amazon.it/dp/B0F7XWWMJW?tag=capsulerada08-21) · 🇫🇷 [.fr](https://www.amazon.fr/dp/B0F7XWWMJW?tag=capsulerada0e-21) · 🇯🇵 [.co.jp](https://www.amazon.co.jp/dp/B0F7XWWMJW?tag=capsuleradar-22) · 🇨🇦 [.ca](https://www.amazon.ca/dp/B0F7XWWMJW?tag=capsulerada09-20) |
| Sensirion SEN66 | 3,3 V ±5 %, I2C, con cable JST GH de 6 hilos — en distribuidores ([Mouser](https://www.mouser.es/c/?q=SEN66), [DigiKey](https://www.digikey.es/en/products/result?keywords=SEN66)); no está en Amazon |
| 4 cables al header de 8 pines | 3V3, GND, SDA, SCL |
| 3 tornillos M2×6 | Sujetan la placa al aro del bisel — 🇪🇸 [Amazon.es](https://www.amazon.es/s?k=tornillos+M2x6&tag=capsuleradar-21) · 🇺🇸 [Amazon.com](https://www.amazon.com/s?k=M2x6+machine+screws&tag=capsuleradar-20) |
| [Carcasa AirRing](https://makerworld.com/en/models/3199590-airring-air-quality-monitor-mqtt) | Imprimible en 3D, 0,24 mm de capa, 2 paredes, 15 % de relleno |
| Cable USB-C | Alimentación y flasheo |

<sub>Los enlaces de Amazon son de afiliado; como Afiliado de Amazon, obtengo ingresos por las compras adscritas.</sub>

### Cableado — leer antes de conectar

**El SEN66 responde en la dirección I2C `0x6B`, exactamente la misma que el IMU QMI8658 soldado en la placa.** No pueden compartir bus. Por eso el sensor va en un **segundo bus I2C** (puerto 1) sobre GPIOs del header a 100 kHz (el máximo del SEN66), mientras el bus interno (táctil, PMU, RTC, IMU, audio) sigue a 400 kHz. Ventaja extra: no compite con el táctil.

**El esquema completo está en [docs/CABLEADO.md](docs/CABLEADO.md).** Se cablea por la **etiqueta serigrafiada**, no por número de pin:

| SEN66 | Cable | → | Etiqueta en la placa |
|---|---|---|---|
| 1 VDD | rojo | → | **3V3** (¡no VBUS, que son 5 V!) |
| 2 GND | negro | → | **GND** |
| 3 SDA | verde | → | **IO17** |
| 4 SCL | amarillo | → | **IO18** |

Los cables azul y violeta (pines 5 y 6) no se conectan. El orden real del header es `IO18 IO17 IO16 RXD TXD 3V3 GND VBUS` y **no** coincide con la numeración 1..8 de la [referencia oficial de hardware](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75/blob/main/HARDWARE_REFERENCE.md).

Si se cablea distinto, el firmware barre automáticamente los pares candidatos del header al arrancar y lo avisa por consola:

```
W (1234) sen66: no responde en SDA=17 SCL=18, barriendo header
I (1500) sen66: producto: 'SEN66'
W (1500) sen66: encontrado en SDA=16 SCL=17 (no en los de board.h); fija esos valores en BOARD_SEN66_PIN_*
```

La detección exige que el nombre del producto empiece por `SEN6`. Se anota el par en `main/board.h` y se recompila.

El ventilador del SEN66 tiene **picos de hasta 350 mA**. Conviene usar un cargador USB-C de **1 A o más** (no un hub sin alimentación). Si aparecen brownouts, errores de CRC o `fan_error`, la solución es una fuente aparte de 3,3 V con GND común.

### Instalación, compilación y flasheo

#### Opción 1 — Flasheador web en navegador y OTA por WiFi (`docs/index.html`)

- **Actualización por WiFi (recomendada si ya está configurado):** Descargar [`docs/monitor_sen66.bin`](docs/monitor_sen66.bin) y subirlo en el panel web en **Wartung → Firmware aktualisieren (.bin)** (Mantenimiento → Actualizar firmware). Conserva WiFi, MQTT y todos los ajustes.
- **Instalación limpia por USB (borra todos los datos):** Desde Chrome/Edge con [docs/index.html](docs/index.html) (ESP Web Tools) y [`docs/manifest.json`](docs/manifest.json), que flashea las particiones por separado (`bootloader.bin`, `partition-table.bin`, `ota_data_initial.bin`, `monitor_sen66.bin`). Si ya estaba configurado, descargar antes una copia de seguridad **con contraseñas** desde el panel web.

#### Opción 2 — Compilar desde el código fuente (ESP-IDF ≥ 5.3, probado con 5.5.2)

```bash
source ~/esp/esp-idf/export.sh
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/cu.usbmodem1101 flash monitor
```

Para Windows / VS Code existe la guía **[vs_code_build_flash_anleitung.md](vs_code_build_flash_anleitung.md)**.

El gestor de componentes descarga solo LVGL 9, `esp_lvgl_port`, `esp_lcd_co5300` y `esp_lcd_touch_cst9217`. La tabla de particiones tiene **dos slots de app de 4 MB** para OTA desde el navegador.

### Primer arranque y WiFi

1. Sin red guardada, el aparato abre el punto de acceso abierto **`SEN66-XXXXXX`** (mostrado en pantalla).
2. Conectarse y abrir **http://192.168.4.1**.
3. Introducir WiFi y opcionalmente el broker MQTT (`mqtt://192.168.1.10:1883`), y guardar.
4. Tras reiniciar, el panel web está disponible en la IP que muestra la pantalla.

Si falla 8 veces seguidas (p. ej. cambio de contraseña), el portal se reabre solo sin perder la configuración. Con **WPA3-Personal (SAE)** y **PMF** (`capable = true`, `required = false`) funciona sin problemas con routers en modo mixto WPA2/WPA3 (p. ej. FRITZ!Box).

### Home Assistant

Cómo montar y probar el broker MQTT está en **[docs/MQTT.md](docs/MQTT.md)**. Luego en Home Assistant basta con **Ajustes → Dispositivos y servicios → Añadir integración → MQTT** — **sin tocar YAML**.

Al conectar, se publican mensajes retenidos en `homeassistant/sensor/sen66-xxxxxx/<clave>/config` creando **un dispositivo con 12 entidades estándar**:
- Las **9 del SEN66** (CO₂, PM1.0, PM2.5, PM4.0, PM10, VOC, NOx, temperatura, humedad),
- **Ruido** (`sound_pressure`, dB),
- **Nivel global de calidad del aire** (`level`),
- **Cobertura WiFi** (`rssi`, diagnóstico).

**Con batería conectada aparecen 4 más de diagnóstico:** carga (`battery`, %), tensión (`bat_mv`, mV) y binarios para *cargando* (`charging`) y *USB* (`usb`). Si no hay celda no se publican (reiniciar si se añade después).

#### Idioma automático en Home Assistant

Las entidades estándar con `device_class` nativa (`temperature`, `humidity`, `carbon_dioxide`, `sound_pressure`, `pm1`, `pm25`, `pm10`, `battery`, `voltage`, `battery_charging`, `plug`) omiten el campo `"name"` fijo, de modo que Home Assistant las muestra **automáticamente en el idioma del usuario**. La entidad de calidad del aire (`level`, sin `device_class`) usa dinámicamente el idioma del dispositivo (`Luftqualität` / `Air quality` / `Calidad del aire`).

> **¿Actualizas desde una versión antigua?** Borra una vez el dispositivo en **Ajustes → Dispositivos y servicios → MQTT** para que Home Assistant lo redescubra con los nombres actualizados.

- **Estado:** `sen66-xxxxxx/state` (JSON cada 10 s).
- **Disponibilidad:** `sen66-xxxxxx/status` con *last will (LWT)*.

El valor de `level` viaja siempre en inglés (`good`, `fair`, `moderate`, `poor`, `bad`) para no romper automatizaciones al cambiar de idioma. Ejemplo de plantilla y automatización:

```yaml
template:
  - sensor:
      - name: "Calidad del aire (texto)"
        state: >
          {{ {'good':'Bueno','fair':'Aceptable','moderate':'Regular',
              'poor':'Malo','bad':'Muy malo'}.get(
              states('sensor.monitor_sen66_calidad_del_aire'), 'Desconocido') }}
```

```yaml
trigger:
  - platform: numeric_state
    entity_id: sensor.monitor_sen66_co2
    above: 1200
```

#### Estadísticas a largo plazo frente al histórico detallado

- **Estadísticas a largo plazo:** Mínimo, máximo y media por hora; **no se purgan nunca** (automático por `state_class: measurement`).
- **Detalle:** Cada muestra de 10 s; caduca a los **10 días** por defecto (~15.000 filas/día, ~80 MB en 30 días). Se recomienda excluir el RSSI WiFi (~1.700 filas/día):

```yaml
recorder:
  purge_keep_days: 30
  commit_interval: 30
  exclude:
    entities:
      - sensor.monitor_sen66_wifi
```

### HomeKit (sin Home Assistant)

Con Homebridge y `homebridge-mqttthing` (mismo broker de [docs/MQTT.md](docs/MQTT.md)) funciona en la app **Casa** de Apple y con Siri. Configuración y notas en **[docs/HOMEBRIDGE.md](docs/HOMEBRIDGE.md)**. En ese caso deja vacío el **prefijo de descubrimiento**.

### Pantalla, páginas y umbrales

**Seis páginas deslizables** (no rotan solas). Tras `screen_timeout_s` sin tocar, se atenúa suavemente (500 ms) mostrando la **vista de reposo con todas las magnitudes**; al tocar vuelve con fundido suave (250 ms) a la página anterior.

| Página | Contenido |
|---|---|
| Resumen | Anillo semáforo grande (446 px) con el peor contaminante y la métrica dominante |
| CO₂ | Valor grande, arco 400–2400 ppm y gráfica al fondo |
| Partículas | PM2.5 en grande con anillo y curva; PM1.0 / PM4.0 / PM10 debajo |
| Gases | Índices VOC y NOx en dos anillos ampliados (188 px) con gráfica |
| Clima | Temperatura (`°C`) y humedad con cabeceras separadas en color y curva doble |
| Ruido | Nivel en dB con anillo 30–90 dB y gráfica (ver nota de calibración) |

Los umbrales están en la tabla `k_bands` de [`main/air.c`](main/air.c):

| Métrica | Fronteras: BUENO · ACEPTABLE · REGULAR · MALO · MUY MALO |
|---|---|
| CO₂ (ppm) | 800 · 1000 · 1400 · 2000 |
| PM1.0 y PM2.5 (µg/m³) | 10 · 20 · 25 · 50 |
| PM4.0 y PM10 (µg/m³) | 20 · 40 · 50 · 100 |
| Índice VOC | 150 · 250 · 400 · 450 |
| Índice NOx | 20 · 150 · 300 · 400 |
| Ruido (dB)* | 45 · 55 · 65 · 75 |

\* **Temperatura** (ideal 19–25 °C), **humedad** (ideal 40–60 %HR) y **ruido** **no** entran en el semáforo global.

#### Idiomas de pantalla y fuentes

Soporta **alemán** (por defecto), **inglés** y **español**. Como Montserrat de LVGL solo trae ASCII, una fuente de reserva (`main/fonts/`, ~37 KB) añade `ÄÖÜäöüß` mediante descriptores en RAM (`main/fonts/fonts.c`). El español se escribe sin acentos a propósito (`Particulas`, `ug/m3`). Los valores MQTT siguen siempre en inglés.

### Panel web, mantenimiento y copia de seguridad

Ajustes disponibles: WiFi, MQTT, nombre del dispositivo, prefijo de descubrimiento, idioma, zona horaria y NTP, brillo normal y atenuado (deslizadores en vivo, `0` = apagado), tiempo hasta atenuar numérico libre (`0` = nunca hasta `86400` s), protección anti burn-in separada (modo atenuado/activo), páginas visibles (máscara de 6 bits), ventana de gráficas (30 min–24 h), corrección de temperatura, altitud, ASC de CO₂, calibración de ruido y aviso sonoro de CO₂ (activar, disparo, rearme con histéresis y volumen).

- **Aplicación en vivo vs. reinicio:** Brillo, brillo atenuado, tiempo de atenuación, burn-in, ventana de gráficas, offset de ruido y alarma de CO₂ se aplican **al instante sin reiniciar**. Solo se reinicia al cambiar WiFi, MQTT, idioma, zona horaria/NTP, páginas visibles o parámetros físicos del SEN66 (`temp_offset`, `altitude_m`, `co2_asc`).
- **Histéresis del aviso de CO₂:** Salta por encima de `alarm_co2_ppm` y se calla bajo `alarm_clear_ppm`; si se invierten, el panel los corrige automáticamente.
- **Mantenimiento:** **Limpieza del ventilador** manual y automática semanal (guardada en NVS), prueba de altavoz, reinicio, subida **OTA (`.bin`)** y **recalibración forzada de CO₂** (solo al aire libre tras 5 min a 420 ppm — se guarda en la EEPROM del sensor; la ejecuta la tarea del sensor preservando el estado VOC).
- **Copia de seguridad y restauración:** Descarga de configuración en JSON (*sin* o *con contraseñas en texto plano*) y restauración desde archivo.
- **Seguridad:** El panel web **no lleva contraseña a propósito**. Cualquiera en la red local puede cambiar ajustes o subir firmware por `/api/ota`.

### Puesta a punto del sensor, sonómetro y carcasa

- **VOC y NOx** son índices adaptativos: necesitan varias horas para aprender el ambiente habitual (100 y 1).
- **Offset de temperatura:** se graba dentro del SEN66 y corrige también la humedad relativa. Leer antes [Sobre medir el desvío](#sobre-medir-el-desvío).
- **Altitud:** compensa la lectura óptica de CO₂. **ASC de CO₂** (activa por defecto) asume aire fresco regular.

#### Sonómetro (ES7210)

Dos micrófonos conectados al ADC **ES7210** (`0x40`; el ES8311 es solo salida). Desfase por defecto: **112 dB**, calibrado en dos puntos frente a una app de sonómetro promediando energía:

| Escenario | Referencia | Monitor | Desfase |
|---|---|---|---|
| Ambiente | 54,6 dB | −57,8 dBFS | 112,4 |
| Música | 64,2 dB | −48,1 dBFS | 112,2 |

- **Lectura instantánea:** RMS rápido de 125 ms; oscila más que los medidores que promedian por minutos.
- **Suelo de ruido:** ~**43 dB** (−69,2 dBFS con ventilador parado).
- **Sin ponderación A:** El RMS crudo incluye graves; es fiable sobre todo a partir de **~50–55 dB**.
- **Ventilador del SEN66:** aporta ~**0,9 dB** al suelo (~36 dB SPL), irrelevante en salas normales.

#### Carcasa y flujo de aire

El SEN66 tiene dos entradas (hueco cuadrado + membrana) y una salida (ventilador) en la misma cara. Según las [guías mecánicas de Sensirion](https://sensirion.com/media/documents/EA641247/6977159F/PS_AN_SEN6x_Mechanical_Design_and_Assembly_Guidelines_D1.pdf), deben separarse y aislarse del interior caliente (áreas mínimas: **56 mm² por entrada**, **148 mm² en salida**; evitar aberturas hacia arriba). La **carcasa AirRing** cumple ambas cosas medido en laboratorio: **+0,4 °C** frente a termómetro independiente y **9,7 min vs 8,7 min** de caída de PM2.5 con incienso.

#### Sobre medir el desvío

22 horas contra un Qingping Air Monitor 2 y un tercer termómetro independiente demostraron:
- **Dos aparatos solo muestran la diferencia, nunca quién acierta:** El descuadre de humedad (+8,9 %) era del Qingping; el SEN66 quedaba a **+0,4 °C** de la referencia (dentro de ±0,5 °C).
- **Medir 24 horas completas:** La diferencia térmica varió entre +0,20 y +1,30 °C entre el día y la noche.
- **Probar varias concentraciones de CO₂:** Era una **pendiente** (`SEN66 = 1,20 × Qingping − 138`, cruce en 675 ppm), no un offset fijo.
- **La ASC funcionaba bien:** 403 ppm por la tarde parecían fijados abajo, pero de noche subió con limpieza hasta 831 ppm.
- **Conclusión:** **No se aplica ningún offset** por defecto.

### Simulador de escritorio

Compila la misma UI y lógica (`air.c`, `history.c`, `ui.c`) contra SDL2:

```bash
brew install sdl2                      # macOS (Linux: apt install libsdl2-dev)
idf.py build                           # una vez, para descargar LVGL
cd sim && cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j
./build/sen66_sim --lang es --page 2 --scenario bad --warp 60
./build/sen66_sim --offset 2400 --shots /tmp/caps 5
```

### Estructura y estado

```
main/
  app_main.c      Secuencia de arranque, tareas FreeRTOS y reloj
  board.h         Pinout verificado de la placa
  display.c       CO5300 (QSPI) + CST9217 + port LVGL + atenuación HW
  sen66.c         Driver I2C (bus 1, CRC-8, autodetección)
  air.c           Lógica pura: métricas, umbrales, niveles, colores
  history.c       Histórico circular de 24 h en PSRAM
  ui.c            6 páginas + reposo + fundido + burn-in (solo LVGL)
  i18n.c          Idiomas (DE / EN / ES)
  mic.c           Micrófonos dobles ES7210 / sonómetro
  sound.c         Salida de audio ES8311 para alarma de CO2
  pmu_axp2101.c   Gestión de energía y batería
  rtc_pcf85063.c  RTC (hora real sin red)
  net.c           WiFi (WPA3/PMF, portal) + SNTP
  ha_mqtt.c       Autodescubrimiento HA (multiidioma) y MQTT
  webcfg.c        Servidor web, ajustes en vivo, API JSON, backup y OTA
  settings.c      Persistencia en NVS
  version.h       Versión de firmware (1.7.2)
  fonts/          Fuentes fallback Montserrat para diéresis (SIL OFL 1.1)
sim/              Simulador SDL2 (reutiliza air.c, history.c, ui.c)
docs/             Flasheador web (index.html, manifest.json), CABLEADO.md, MQTT.md, HOMEBRIDGE.md
```

`air.c`, `history.c` y `ui.c` no dependen de ESP-IDF y se compilan igual en el PC.

**Estado:** Verificado y funcionando en hardware real (**Waveshare ESP32-S3-Touch-AMOLED-1.75** + **Sensirion SEN66**). El firmware **v1.7.2** compila limpio con ESP-IDF 5.5.2 y LVGL 9 **sin warnings**. El historial completo de mejoras está en **[AENDERUNGEN.md](AENDERUNGEN.md)** (alemán).

### Licencia y agradecimientos

**[PolyForm Noncommercial 1.0.0](LICENSE).** Libre para usar, modificar y compartir con **fines no comerciales** (uso personal, investigación, docencia, entidades sin ánimo de lucro). No es un instrumento certificado; se entrega sin garantía.
- Fuentes en `main/fonts/`: [SIL OFL 1.1](main/fonts/NOTICE.md).
- Dependencias (ESP-IDF, LVGL, componentes de Espressif y Waveshare): licencias permisivas propias.
- Carcasa 3D: licencia independiente en MakerWorld.

Gracias a **[PowerDot Air](https://makerworld.com/es/models/3029930-powerdot-air-home-assistant-air-sensor)** (Scoolt96), **Sensirion** ([raspberry-pi-i2c-sen66](https://github.com/Sensirion/raspberry-pi-i2c-sen66)), **Espressif** (ESP-IDF / [es8311](https://components.espressif.com/components/espressif/es8311)) y **Waveshare** ([HARDWARE_REFERENCE.md](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.75) — ¡manda la serigrafía de la placa!).

[⬆ Top](#airring--monitor-sen66) · [Deutsch](#deutsch) · [English](#english) · [Español](#español)
