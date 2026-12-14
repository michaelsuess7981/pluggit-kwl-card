# Pluggit KWL Card

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/v/release/michaelsuess7981/pluggit-kwl-card?style=for-the-badge&color=green)](https://github.com/michaelsuess7981/pluggit-kwl-card/releases)
[![License](https://img.shields.io/github/license/michaelsuess7981/pluggit-kwl-card?style=for-the-badge)](LICENSE)

Interaktives Lovelace Dashboard-Widget für Pluggit Wohnraumlüftungsgeräte (Modbus TCP).
- **Echtzeit-Animationen:** Kreuzgegenstrom-Wärmetauscher mit dynamischen Luftpartikeln und rotierenden Ventilatoren.
- **Zuverlässige Steuerung:** Nutzt Pluggit `Unit 255` und 32-Bit Register-Arrays `[wert, 0]` für Lüfterstufen (`Reg 324`), Betriebsmodi (`Reg 168`) und Filter-Reset (`Reg 558`).
- **Visueller UI-Editor:** Alle 16 Sensor-Entitäten direkt in Home Assistant anpassbar.
