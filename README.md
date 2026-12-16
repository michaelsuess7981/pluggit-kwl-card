# Pluggit KWL Card für Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/v/release/michaelsuess7981/pluggit-kwl-card?style=for-the-badge&color=green)](https://github.com/michaelsuess7981/pluggit-kwl-card/releases)
[![License](https://img.shields.io/github/license/michaelsuess7981/pluggit-kwl-card?style=for-the-badge)](LICENSE)

Eine maßgeschneiderte, animierte **Lovelace Custom Card** für **Pluggit Wohnraumlüftungsgeräte (KWL)** in Home Assistant über **Modbus TCP**. Die Karte visualisiert alle Luftströme, Temperaturen, Ventilator-Drehzahlen und den Filterstatus in Echtzeit und ermöglicht eine direkte, zuverlässige Steuerung der Lüfterstufen und Betriebsarten.

![Pluggit KWL Card Vorschau](assets/pluggit-kwl-preview.svg)

---

## Inhaltsverzeichnis

- [Funktionsumfang](#funktionsumfang)
- [Voraussetzungen & Modbus-Konfiguration](#voraussetzungen--modbus-konfiguration)
- [Installation via HACS](#installation-via-hacs)
- [Manuelle Installation](#manuelle-installation)
- [Konfiguration & Visueller Editor](#konfiguration--visueller-editor)
- [Technische Details zum Pluggit Modbus-Protokoll](#technische-details-zum-pluggit-modbus-protokoll)
- [Fehlerbehebung (Troubleshooting)](#fehlerbehebung-troubleshooting)
- [Changelog](CHANGELOG.md)

---

## Funktionsumfang

- **Animiertes Kreuzgegenstrom-Flussdiagramm:**
  - Echtzeit-Darstellung der vier Luftkanäle nach DIN/KWL-Farbcodierung: **Außenluft (`T1`, Eisblau)**, **Zuluft (`T2`, Warmes Orange)**, **Abluft (`T3`, Korallenrot)** und **Fortluft (`T4`, Indigoblau)**.
  - Dynamische Luftpartikel-Strömung und zwei animierte Lüfter-Rotoren (`Lüfter 2 IN` & `Lüfter 1 OUT`), deren Drehgeschwindigkeit sich live an die aktuelle Drehzahl (`rpm`) und Lüfterstufe anpasst (inkl. Stillstand bei Stufe `0`).
- **Automatische Berechnung der Wärmerückgewinnung (WRG):**
  - Berechnet live den thermischen Wirkungsgrad in Prozent aus Außen-, Zuluft- und Ablufttemperatur:
    `WRG (%) = (T2 - T1) / (T3 - T1) * 100`
- **Direkte Steuerung über Modbus TCP (`Unit 255` & 32-Bit Arrays):**
  - **Lüfterstufe (`0–4`)** über Register `324` (wechselt auf Wunsch automatisch vorher in den manuellen Modus).
  - **Betriebsmodus** (*Manuell*, *Bedarf*, *Wochenprogramm*, *Abwesend*) über Register `168` mit korrekten Pluggit-Bitmasken.
  - **Filter-Reset** über Register `558` inklusive Sicherheitsabfrage.
  - **Live-Toast-Rückmeldung** am unteren Kartenrand bei jedem gesendeten Befehl oder Modbus-Fehler.
- **Überwachung & Wartung:**
  - Fortschrittsbalken für die verbleibende Filterlaufzeit (in Tagen), Filter-Verschmutzungsgrad, Gesamt-Betriebsstunden und aktive Alarmcodes.
  - Optional einblendbarer **Servo Flow**-Status (`Register 424`) ohne irreführende Bypass-Anzeigen.
- **Visueller Home Assistant UI-Editor:**
  - Alle 16 Sensor-Entity-IDs, der Modbus-Hub, die Write-Unit (`255`) sowie die Registeradressen lassen sich komfortabel per Klick im Lovelace-Editor anpassen.

---

## Voraussetzungen & Modbus-Konfiguration

Damit die Karte alle Messwerte auslesen und Befehle senden kann, muss dein Pluggit-Gerät in der Home Assistant `configuration.yaml` per `modbus` eingebunden sein.

### Beispiel für `configuration.yaml`

```yaml
modbus:
  - name: "pluggit"
    delay: 5
    timeout: 5
    type: tcp
    host: 192.168.2.231   # IP-Adresse deiner Pluggit-Anlage anpassen
    port: 502
    sensors:
      - name: Drehzahl Luefter 1 --> out
        slave: 1
        address: 101
        unit_of_measurement: rpm
        data_type: float32
      - name: Drehzahl Luefter 2 <-- in
        slave: 1
        address: 103
        unit_of_measurement: rpm
        data_type: float32
      - name: Aussentemperatur <-- out _T1
        slave: 1
        address: 133
        unit_of_measurement: °C
        data_type: float32
      - name: Vorlauftemperatur <-- in _T2
        slave: 1
        address: 135
        unit_of_measurement: °C
        data_type: float32
      - name: Ablufttemperatur --> in _T3
        slave: 1
        address: 137
        unit_of_measurement: °C
        data_type: float32
      - name: Ablufttemperatur --> out_T4
        slave: 1
        address: 139
        unit_of_measurement: °C
        data_type: float32
      - name: Pluggit Set Status Mode
        address: 168
        data_type: uint16
        slave: 1
      - name: Luefterstufe
        slave: 1
        address: 324
        unit_of_measurement: Stufe
        data_type: int16
      - name: Servo Flow
        address: 424
        data_type: uint16
        slave: 1
      - name: Pluggit Mode
        address: 472
        data_type: uint16
        slave: 1
      - name: Aktiver Alarm
        address: 516
        data_type: uint16
        slave: 1
      - name: Filterwechsel in
        address: 554
        data_type: uint16
        slave: 1
        unit_of_measurement: Tage(n)
      - name: Filter Lebenszeit
        address: 556
        data_type: uint16
        slave: 1
        unit_of_measurement: Tage(n)
      - name: Filter Verschmutzungsgrad
        address: 612
        data_type: uint16
        slave: 1
        unit_of_measurement: Statuscode
      - name: Filter Reset
        address: 558
        data_type: uint16
        slave: 1
      - name: Arbeitzzeit
        address: 624
        data_type: uint32
        swap: word
        slave: 1
        unit_of_measurement: h
```

---

## Installation via HACS

1. Öffne in Home Assistant **HACS**.
2. Klicke oben rechts auf das Drei-Punkte-Menü (`⋮`) und wähle **Benutzerdefinierte Repositories** (*Custom repositories*).
3. Trage folgende URL ein:
   ```text
   https://github.com/michaelsuess7981/pluggit-kwl-card
   ```
4. Wähle als Kategorie **Dashboard** (bzw. *Lovelace*) und klicke auf **Hinzufügen**.
5. Suche in HACS nach **Pluggit KWL Card**, klicke auf **Herunterladen** und lade anschließend dein Browser-Fenster neu (`Strg + F5`).

---

## Manuelle Installation

1. Lade die Datei `pluggit-kwl-card.js` aus dem [aktuellsten Release](https://github.com/michaelsuess7981/pluggit-kwl-card/releases) herunter.
2. Kopiere die Datei in deinen Home Assistant Konfigurationsordner unter `/config/www/pluggit-kwl-card.js`.
3. Gehe in Home Assistant zu **Einstellungen → Dashboards → oben rechts `⋮` → Ressourcen**.
4. Füge eine neue Ressource hinzu:
   - **URL:** `/local/pluggit-kwl-card.js`
   - **Ressourcentyp:** `JavaScript-Modul`
5. Leere den Browser-Cache (`Strg + F5`).

---

## Konfiguration & Visueller Editor

Du kannst die Karte bequem über die Home Assistant Oberfläche hinzufügen (**Dashboard bearbeiten → Karte hinzufügen → Pluggit KWL Card**) und alle Einstellungen im grafischen Editor vornehmen, oder die folgende YAML-Konfiguration verwenden:

```yaml
type: custom:pluggit-kwl-card
title: Pluggit Wohnraumlüftung
modbus_hub: pluggit
modbus_slave: 255
use_32bit_array: true
reg_fan_speed: 324
reg_set_mode: 168
reg_filter_reset: 558
reg_alarm_clear: 515
use_bitmask_mode: true
auto_manual_on_speed: true
show_servo_flow: false
show_work_hours: true
entities:
  fan_out: sensor.drehzahl_luefter_1_out
  fan_in: sensor.drehzahl_luefter_2_in
  temp_t1: sensor.aussentemperatur_out_t1
  temp_t2: sensor.vorlauftemperatur_in_t2
  temp_t3: sensor.ablufttemperatur_in_t3
  temp_t4: sensor.ablufttemperatur_out_t4
  set_mode: sensor.pluggit_set_status_mode
  fan_speed: sensor.luefterstufe
  servo_flow: sensor.servo_flow
  pluggit_mode: sensor.pluggit_mode
  alarm: sensor.aktiver_alarm
  filter_remaining: sensor.filterwechsel_in
  filter_lifetime: sensor.filter_lebenszeit
  filter_dirt: sensor.filter_verschmutzungsgrad
  filter_reset: sensor.filter_reset
  work_hours: sensor.arbeitzzeit
```

### Konfigurationsoptionen im Überblick

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `title` | `string` | `Pluggit Wohnraumlüftung` | Überschrift im Header der Karte |
| `modbus_hub` | `string` | `pluggit` | Name des Modbus-Hubs aus der `configuration.yaml` |
| `modbus_slave` | `number` | `255` | Unit- / Slave-ID für Schreibbefehle (bei Pluggit TCP zwingend `255`) |
| `use_32bit_array` | `boolean` | `true` | Sendet Werte als 2-Register-Array `[wert, 0]` (Modbus Function Code `0x10`) |
| `use_bitmask_mode` | `boolean` | `true` | Nutzt Pluggit-Bitmasken (`4`, `2`, `8`, `128`) statt fortlaufender Nummern |
| `auto_manual_on_speed` | `boolean` | `true` | Aktiviert vor dem Ändern der Lüfterstufe automatisch den manuellen Modus (`[4, 0]`) |
| `reg_fan_speed` | `number` | `324` | Zielregister für die Lüfterstufe (`0–4`) |
| `reg_set_mode` | `number` | `168` | Zielregister für den Betriebsmodus |
| `reg_filter_reset` | `number` | `558` | Zielregister für den Filter-Reset |
| `reg_alarm_clear` | `number` | `515` | Zielregister zum Quittieren aktiver Alarme (`40515` / `prmSetAlarmNum`) |
| `show_servo_flow` | `boolean` | `false` | Blendet das Badge für *Servo Flow* (`Reg 424`) im Header ein oder aus |
| `show_work_hours` | `boolean` | `true` | Zeigt die Gesamtbetriebsstunden (`Reg 624`) im Footer an |

---

## Technische Details zum Pluggit Modbus-Protokoll

Pluggit-Steuerungen (z. B. Avent P190 / P310 / P460) weisen beim Schreiben per Modbus TCP drei Besonderheiten auf, die in dieser Karte bereits ab Werk berücksichtigt sind:

1. **Write Unit / Slave ID `255` (`0xFF`):** Während Sensoren über `slave: 1` ausgelesen werden können, akzeptiert das Pluggit-Gateway Schreibbefehle nur über Unit `255`.
2. **32-Bit Little-Endian Register-Paare (`[wert, 0]`):** Alle Steuerregister sind intern 32-Bit breit (2 × 16-Bit-Register). Home Assistant verwendet den Modbus-Funktionscode `0x10` (*Write Multiple Registers*), sobald eine Liste mit zwei Werten übergeben wird:
   - **Manuell:** `address: 168`, `unit/slave: 255`, `value: [4, 0]`
   - **Bedarf (Demand):** `address: 168`, `unit/slave: 255`, `value: [2, 0]`
   - **Wochenprogramm:** `address: 168`, `unit/slave: 255`, `value: [8, 0]`
   - **Abwesend (Away):** `address: 168`, `unit/slave: 255`, `value: [128, 0]`
   - **Lüfterstufe `0–4`:** `address: 324`, `unit/slave: 255`, `value: [stufe, 0]`
   - **Filter-Reset:** `address: 558`, `unit/slave: 255`, `value: [1, 0]`
3. **Priorität des Manuellen Modus:** Solange sich die Lüftungsanlage im Wochenprogramm oder im Bedarfsbetrieb befindet, ignoriert die Firmware manuelle Änderungen der Lüfterstufe. Daher wechselt die Karte vor dem Senden einer neuen Lüfterstufe automatisch in den manuellen Modus (`[4, 0]`).

---

---

## Alarm-Codes (`Register 516` / `40517`)

| Code | Klartext in der Karte | Englische Bezeichnung (Pluggit Doku) |
| :--- | :--- | :--- |
| `0` | Kein Alarm | None |
| `1` | Abluftventilator-Alarm | Exhaust FAN Alarm |
| `2` | Zuluftventilator-Alarm | Supply FAN Alarm |
| `3` | Bypass-Alarm | Bypass Alarm |
| `4` | Temperaturfühler-Alarm T1 | T1 Alarm |
| `5` | Temperaturfühler-Alarm T2 | T2 Alarm |
| `6` | Temperaturfühler-Alarm T3 | T3 Alarm |
| `7` | Temperaturfühler-Alarm T4 | T4 Alarm |
| `8` | Temperaturfühler-Alarm T5 | T5 Alarm |
| `9` | Feuchtesensor-Alarm (RH) | RH Alarm |
| `10` | Alarm Outdoor 13 | Outdoor13 Alarm |
| `11` | Alarm Supply 5 | Supply5 Alarm |
| `12` | Feueralarm | Fire Alarm |
| `13` | Kommunikationsalarm | Communication Alarm |
| `14` | Feuerthermostat-Alarm | Fire Termostat Alarm |
| `15` | Hochwasser- / Kondensatstand-Alarm | High waterlevel Alarm |

## Fehlerbehebung (Troubleshooting)

- **Befehle zeigen keine Wirkung:**
  - Prüfe im visuellen Karteneditor, ob `Modbus Write Unit / Slave ID` auf **`255`** steht und beide Haken für **32-Bit Array `[wert, 0]`** sowie **Pluggit Bitmasken** gesetzt sind.
  - Achte auf die Toast-Meldung am unteren Kartenrand direkt nach dem Klick auf einen Button – dort wird eine eventuelle Fehlermeldung von Home Assistant im Klartext angezeigt.
- **Werte aktualisieren sich nach einem Klick verzögert:**
  - Die Karte löst nach jedem Schreibbefehl automatisch ein `homeassistant.update_entity` aus. Je nach eingestelltem `scan_interval` und `delay` deiner Modbus-Konfiguration kann die Rückmeldung der Pluggit-Steuerung 1–5 Sekunden dauern.
- **Alte Version nach Update sichtbar:**
  - Leere nach einem HACS-Update einmal den Browser-Cache mit `Strg + F5` (Windows/Linux) bzw. `Cmd + Shift + R` (macOS).

---

## Changelog

Alle Änderungen und Versionshinweise findest du in der Datei [CHANGELOG.md](CHANGELOG.md).
