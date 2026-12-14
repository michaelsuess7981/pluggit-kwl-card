# Pluggit KWL Card für Home Assistant (HACS)

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/v/release/michaelsuess7981/pluggit-kwl-card?style=for-the-badge&color=green)](https://github.com/michaelsuess7981/pluggit-kwl-card/releases)
[![License](https://img.shields.io/github/license/michaelsuess7981/pluggit-kwl-card?style=for-the-badge)](LICENSE)

Eine speziell für **Pluggit Wohnraumlüftungsgeräte (Modbus TCP)** entwickelte Custom Lovelace Card für Home Assistant mit Echtzeit-Luftstromanimationen, rotierenden Ventilatoren, automatischer Berechnung der Wärmerückgewinnung (WRG), Filterüberwachung und direkter Steuerung – inklusive **visuellem UI-Editor** zum individuellen Anpassen aller 16 Messpunkte.

---

## Features

- **Animiertes Kreuzgegenstrom-Flussdiagramm:** Zeigt Außenluft (`T1`), Zuluft (`T2`), Abluft (`T3`) und Fortluft (`T4`) mit dynamischer Strömungsgeschwindigkeit und animierten Rotoren (`Lüfter 1 OUT` & `Lüfter 2 IN`).
- **Automatische WRG-Berechnung:** Berechnet live die thermische Wärmerückgewinnung in Prozent.
- **Direkte Modbus-Steuerung:**
  - **Lüfterstufe (0–4)** über Register `324`
  - **Betriebsmodus** (Manuell, Bedarf, Woche, Abwesend) über Register `168`
  - **Filter Reset** mit Sicherheitsabfrage über Register `558`
- **Visueller Karteneditor:** Alle 16 Sensor-Entity-IDs sowie Modbus-Hub, Slave-ID und optionale Anzeigen (`Servo Flow`, `Betriebszeit`) lassen sich direkt über die Home Assistant UI anpassen.

---

## Installation über HACS (Benutzerdefiniertes Repository)

1. Erstelle auf GitHub ein neues öffentliches Repository (z. B. `pluggit-kwl-card`) und lade die Dateien aus diesem Archiv hoch (`pluggit-kwl-card.js`, `hacs.json`, `README.md`, `info.md`, `LICENSE`).
2. Erstelle auf GitHub unter **Releases → Draft a new release** ein erstes Release mit dem Tag `v1.0.0`.
3. Öffne in Home Assistant **HACS** → oben rechts auf die drei Punkte (`⋮`) klicken → **Benutzerdefinierte Repositories**.
4. Füge die URL deines GitHub-Repositories ein und wähle als Kategorie **Dashboard** (bzw. *Lovelace*).
5. Installiere **Pluggit KWL Card** über HACS und lade das Browser-Fenster neu.

---

## Dashboard-Konfiguration (YAML-Beispiel)

Nach der Installation kannst du die Karte über **Karte hinzufügen → Pluggit KWL Card** direkt im visuellen Editor einrichten oder per YAML einfügen:

```yaml
type: custom:pluggit-kwl-card
title: Pluggit Wohnraumlüftung
modbus_hub: pluggit
modbus_slave: 1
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
