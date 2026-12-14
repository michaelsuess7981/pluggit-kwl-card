# Pluggit KWL Card für Home Assistant (HACS)

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/v/release/michaelsuess7981/pluggit-kwl-card?style=for-the-badge&color=green)](https://github.com/michaelsuess7981/pluggit-kwl-card/releases)
[![License](https://img.shields.io/github/license/michaelsuess7981/pluggit-kwl-card?style=for-the-badge)](LICENSE)

Eine speziell für **Pluggit Wohnraumlüftungsgeräte (Modbus TCP)** entwickelte Custom Lovelace Card für Home Assistant mit Echtzeit-Luftstromanimationen, rotierenden Ventilatoren, automatischer Berechnung der Wärmerückgewinnung (WRG), Filterüberwachung und direkter Modbus-Steuerung.

## Wichtiger Hinweis zur Pluggit Modbus-Steuerung (v1.1.0)
- **Betriebsmodus (Register 168):** Pluggit verwendet zum Schreiben der Betriebsart Bitmasken (`4` = Manuell, `2` = Bedarf, `8` = Wochenprogramm, `128` = Abwesend). Dies ist in der Karte standardmäßig aktiviert (`use_bitmask_mode: true`).
- **Lüfterstufe (Register 324):** Pluggit akzeptiert manuelle Lüfterstufen nur, wenn das Gerät im **Manuellen Modus** läuft. Beim Klick auf eine Lüfterstufe sendet die Karte daher automatisch zuerst Bitmaske `4` an Register `168` und anschließend die gewünschte Stufe (`0–4`) an Register `324`.
- **Schreib-Register:** Falls deine Pluggit-Firmware anstelle von `168` / `324` die Offset-Adressen `169` / `325` oder Holding-Adressen benötigt, kannst du diese direkt im visuellen UI-Editor anpassen.
