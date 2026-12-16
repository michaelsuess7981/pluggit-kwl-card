# Changelog

Alle nennenswerten Änderungen an der **Pluggit KWL Card** für Home Assistant werden in dieser Datei dokumentiert.

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/) und verwendet [Semantic Versioning](https://semver.org/lang/de/).

---

## [1.4.0] - 2026-12-16

### Hinzugefügt
- **Alarm-Quittierung direkt in der Karte:** Sobald ein aktiver Alarm (`> 0`) gemeldet wird, erscheint neben dem Alarm-Badge im Header ein **Quittieren**-Button.
- **Modbus-Schreibbefehl für Alarm-Reset (`Register 515` / `40515`):** Sendet nach Sicherheitsabfrage `[alarmCode, 0]` an `prmSetAlarmNum` (Unit `255`) und aktualisiert anschließend die Entitäten.
- **Konfigurierbares Quittier-Register:** Das Zielregister (`reg_alarm_clear`, Standard `515`) lässt sich im visuellen UI-Editor und per YAML anpassen.
- **Dokumentation:** Automation-Beispiel zum Quittieren von Alarmen in Home Assistant sowie neue YAML-Option in der `README.md` ergänzt.

---

## [1.3.0] - 2026-12-16

### Hinzugefügt
- **Vollständiges Alarm-Mapping (`0–15`):** Alle 15 definierten Pluggit-Alarmcodes aus `Register 516` (`40517` / `prmLastActiveAlarm`) werden im Header-Badge mit deutschem Klartext angezeigt (z. B. *Abluftventilator-Alarm*, *Zuluftventilator-Alarm*, *Feueralarm*, *Hochwasser- / Kondensatstand-Alarm*).
- **Alarm-Referenztabelle:** Übersicht aller Alarmcodes (`0` bis `15`) inklusive englischer Pluggit-Originalbezeichnungen in der `README.md` hinzugefügt.

---

## [1.2.2] - 2026-12-16

### Hinzugefügt
- **Vorschaubild für HACS-Validierung:** SVG-Grafik `assets/pluggit-kwl-preview.svg` erstellt und in die `README.md` eingebunden, um den HACS-Check `images` für die Aufnahme in `hacs/default` zu bestehen.

---

## [1.2.1] - 2026-12-16

### Geändert
- **Ausführliche Dokumentation:** `README.md` und `info.md` um HACS-/Release-/Lizenz-Badges, Inhaltsverzeichnis, komplette `configuration.yaml`-Vorlage, Konfigurations-Tabelle, Protokoll-Details und Troubleshooting-Abschnitt erweitert.

---

## [1.2.0] - 2026-12-16

### Behoben
- **Pluggit Modbus TCP Schreib-Protokoll:**
  - Standard-Write-Unit / Slave-ID auf **`255`** (`0xFF`) umgestellt (statt `1`).
  - Werte werden als **32-Bit Little-Endian Register-Paare (`[wert, 0]`)** über Modbus Function Code `0x10` (*Write Multiple Registers*) gesendet (`use_32bit_array: true`).
  - Automatischer Fallback zwischen `slave` und `unit` im `modbus.write_register`-Dienstaufruf integriert, um verschiedene Home-Assistant-Versionen abzudecken.

---

## [1.1.0] - 2026-12-16

### Behoben & Hinzugefügt
- **Bitmasken-Steuerung für Betriebsmodi (`Register 168` / `40169`):** Sendet korrekte Pluggit-Bitmasken (`[4, 0]` = Manuell, `[2, 0]` = Bedarf, `[8, 0]` = Wochenprogramm, `[128, 0]` = Abwesend) statt fortlaufender Statuscodes.
- **Automatischer Wechsel in Manuellen Modus:** Aktiviert vor dem Ändern der Lüfterstufe (`Register 324` / `40325`) automatisch den manuellen Modus (`auto_manual_on_speed: true`), damit die neue Lüfterstufe von der Steuerung übernommen wird.
- **Live-Toast-Meldungen & Sofort-Refresh:** Rückmeldungen und eventuelle Modbus-Fehlermeldungen erscheinen direkt unten in der Karte; nach Befehlen wird automatisch `homeassistant.update_entity` ausgelöst.

---

## [1.0.0] - 2026-12-16

### Hinzugefügt
- **Erstveröffentlichung (HACS-fähig):**
  - Animiertes Kreuzgegenstrom-Flussdiagramm für Außenluft (`T1`), Zuluft (`T2`), Abluft (`T3`) und Fortluft (`T4`) mit DIN/KWL-Farbcodierung, strömenden Luftpartikeln und drehzahlabhängigen Lüfter-Rotoren (`Lüfter 1 OUT` & `Lüfter 2 IN`).
  - Live-Berechnung der thermischen Wärmerückgewinnung (`WRG %`).
  - Steuerung von Lüfterstufen (`0–4`), Betriebsmodi und Filter-Reset (`Register 558`).
  - Optional einblendbarer *Servo Flow*-Status (`Register 424`) ohne falsche Bypass-Anzeigen.
  - Visueller Home Assistant UI-Editor (`pluggit-kwl-card-editor`) zur individuellen Anpassung aller 16 Messpunkte.
  - GitHub-Actions-Workflow (`.github/workflows/validate.yml`), `hacs.json`, `info.md` und `LICENSE` (MIT).
