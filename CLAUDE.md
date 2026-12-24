# Regenzisterne – Hinweise für Claude Code

ESPHome-Firmware für einen ESP8266: Füllstand der Zisterne (HC-SR04) und Heizungsdruck (XDB401, I2C), per MQTT
an Home Assistant. Überblick: `README.md`, Betrieb und Kalibrierung: `docs/betrieb.md`.

## Prüfen

    cp secrets.yaml.example secrets.yaml      # Platzhalter genügen zum Prüfen
    esphome config regenzisterne.yaml

In der Vorlage fehlen derzeit `mqtt_username`, `mqtt_password` und `regenzisterne__ota_password`. Ohne diese drei
Einträge bricht der Befehl ab.

Eine CI gibt es nicht. `esphome config` prüft nur die Konfiguration, Messwerte zeigt erst das Gerät.

## Regeln

- **Dieser Klon ist nicht die laufende Konfiguration.** Das ESPHome-Dashboard arbeitet mit einer eigenen Arbeitskopie.
  Änderungen wirken erst, wenn sie dort geholt und auf das Gerät geflasht sind.
- **Flashen nur auf ausdrückliche Ansage.** Nach einem Fehlschlag hilft oft nur noch USB vor Ort.
- **Node- und Sensornamen nicht ändern** (`regenzisterne`, `Liter`, `Abstand`, `Fullstand`). Daraus entstehen die
  Entity-IDs in Home Assistant.
- Kalibrierwerte (Abstände, Liter, Druck-Offset) stammen vom echten Gerät und werden nicht nebenbei „aufgeräumt“.
- **Nie ins Repo:** `secrets.yaml`, Sicherungen davon und Firmware-Dateien (`*.bin` enthält das WLAN-Passwort).
- Andere ESPHome-Geräte gehören in eigene Repos.
- Ausführliche Anleitungen stehen im GitHub-Wiki, einem eigenen Git-Repo. Bei geänderter Bedienung dort mitpflegen.
- Code-Kommentare, Commits und Doku auf Deutsch. Keine privaten Daten, das Repo ist öffentlich.
