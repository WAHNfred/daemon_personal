# C15 — System-Tools (CLI)

## Beschreibung

Eine Sammlung von Out-of-Process-CLIs für Hardware-Pflegearbeiten: Motor-Scan, Motor-Setup (IDs, Baudrate, Offset), Reflash der Motor-Firmware und ein vollständiger Kamera-Kalibrierungs-Workflow auf Charuco-Basis. Diese Tools sind separate Entry Points im Python-Paket; sie laufen unabhängig vom Daemon, können aber Daemon-Hilfsfunktionen (z. B. `find_serial_port`) verwenden.

## Quellen

* `tools/scan_motors.py` — `scan_motors.scan`, `find_serial_port (local copy)`, `main`.
* `tools/reflash_motors.py` — `reflash_motors_if_needed`, `reflash_motors`.
* `tools/setup_motor.py` — `setup_motor`, `lookup_for_motor`, `disable_torque`, `change_baudrate`, `change_id`, `change_offset`, `change_angle_limits`, `change_operating_mode`, `change_shutdown_error`, … (16 Funktionen).
* `tools/setup_motor_rpi.py` — `setup_motor_rpi`, `select_channel` (Multiplexer-driven, Wireless).
* `tools/camera_calibration/` — `acquire`, `acquire_crop`, `analyze_crop`, `calibrate`, `scale_calibration`, `test_detection`, `visualize_undistorted`, `README.md`, Charuco-Board-Spec (`DICT_4X4_1000, 11x8, 20.75mm/15.58mm`).
* Graph-Hyperkanten "Camera calibration pipeline", "Motor setup tooling (lite USB vs RPi multiplexer platforms)".

## Tools-Übersicht

| Tool                              | Entry Point                             | Plattform              | Zweck                                                       |
| --------------------------------- | --------------------------------------- | ---------------------- | ----------------------------------------------------------- |
| Motor-Scan                        | `reachy-mini-scan-motors`               | Lite + Wireless        | Baudrate-Sweep über serielle IDs.                            |
| Motor-Setup (USB / Lite)          | `reachy-mini-setup-motor`               | Lite                   | Einzelmotor konfigurieren (ID, Offset, Limits, Baudrate).    |
| Motor-Setup (Wireless / RPi)      | `reachy-mini-setup-motor-rpi`           | Wireless               | Mit I²C-Multiplexer einen einzelnen Motor selektieren.       |
| Motor-Reflash                     | `reachy-mini-reflash-motors`            | Beide                  | Firmware auf alle Motoren schreiben; nur bei Bedarf.         |
| Kamera-Kalibrierung (acquire)     | `python -m reachy_mini.tools.camera_calibration.acquire`        | Beide   | Bilder mit Charuco-Board aufnehmen.                          |
| Kamera-Kalibrierung (analyze)     | `python -m reachy_mini.tools.camera_calibration.analyze_crop`   | Beide   | Crop-/Zoom-Differenzen analysieren.                          |
| Kamera-Kalibrierung (calibrate)   | `python -m reachy_mini.tools.camera_calibration.calibrate`      | Beide   | Intrinsics berechnen und speichern.                          |
| Kamera-Kalibrierung (scale)       | `python -m reachy_mini.tools.camera_calibration.scale_calibration` | Beide | Intrinsics auf andere Auflösungen skalieren.                  |
| Kamera-Kalibrierung (test/viz)    | `test_detection`, `visualize_undistorted`                       | Beide   | Debug / Validierung.                                         |

## Anforderungen

### Motor-Scan

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C15-01    | `scan_motors.scan(baudrate)` MUSS auf dem seriellen Bus für IDs 1–253 (oder konfigurierbarer Range) ID-Pakete senden und gefundene IDs zurückgeben. |
| REQ-C15-02    | `find_serial_port` MUSS VID/PID-Lookup unter Linux/macOS/Windows unterstützen.                                                              |
| REQ-C15-03    | Standard-Baudrate-Liste MUSS umfassen: 57600, 115200, 1000000.                                                                              |
| REQ-C15-04    | Bei keinem gefundenen Motor MUSS das Tool eine klare Fehlermeldung mit Vorschlägen (Kabel, Hub-Power, Baud) ausgeben.                       |

### Motor-Setup (USB)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C15-10    | `setup_motor` MUSS in einer einzigen Konfig-Sequenz: Torque deaktivieren → Operating Mode prüfen → Baudrate setzen → ID setzen → Offset/Limits → Shutdown Errors. |
| REQ-C15-11    | Jeder Schritt MUSS bei Fehler abbrechen und mit detailierter Meldung exit-code ≠ 0 setzen.                                                  |
| REQ-C15-12    | Die Zielwerte MÜSSEN aus `hardware_config.yaml` für die gewählte logische Motor-Rolle (z. B. `stewart_1`) abgeleitet werden.                |
| REQ-C15-13    | Lookup `lookup_for_motor` MUSS bei ambiger Lage (mehrere Motoren am Bus) Klartextfehler ausgeben.                                           |

### Motor-Setup (RPi/Multiplexer)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C15-20    | `setup_motor_rpi` MUSS denselben Setup-Workflow wie USB-Variante ausführen, aber I²C-Multiplexer-Kanal pro Motor selektieren (`select_channel`). |
| REQ-C15-21    | Multiplexer-Adresse / Kanäle MÜSSEN konfigurierbar sein (Default aus `hardware_config.yaml`).                                                |

### Motor-Reflash

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C15-30    | `reflash_motors_if_needed` MUSS Motor-Firmware-Version lesen und nur bei Mismatch reflashen.                                                |
| REQ-C15-31    | Reflash MUSS atomar pro Motor sein; ein Fehler in der Mitte MUSS klar reporten welcher Motor unfertig ist.                                   |
| REQ-C15-32    | Power-Loss-Recovery: bei abgebrochenem Reflash MUSS ein Wiederaufruf den unfertigen Motor erkennen und vollenden.                            |

### Kamera-Kalibrierung

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C15-40    | `acquire` MUSS Bilder über das aktive Camera-Backend aufnehmen und Charuco-Erkennung pro Bild bestätigen.                                   |
| REQ-C15-41    | `analyze_crop` MUSS Crop-/Zoom-Differenzen zwischen Auflösungen anhand Aruco-Marker quantifizieren.                                          |
| REQ-C15-42    | `calibrate` MUSS Intrinsics (K, D, RMS-Reprojection-Error) berechnen und als YAML in `assets/calibration/` speichern.                       |
| REQ-C15-43    | `scale_calibration` MUSS für jede `CameraResolution`-Variante eine skalierte Kalibrierungsdatei erzeugen.                                  |
| REQ-C15-44    | Charuco-Board MUSS dem dokumentierten Specifications-Knoten entsprechen: `DICT_4X4_1000, 11x8, 20.75 mm/15.58 mm`.                          |
| REQ-C15-45    | `test_detection` MUSS Live-Vorschau mit Marker-Overlay liefern für Debugging.                                                                |

## Akzeptanzkriterien

* AC-C15-A: `scan_motors` findet auf einem korrekt verkabelten Reachy Mini alle 9 Motoren bei 1 Mbaud.
* AC-C15-B: `setup_motor` für `stewart_1` konfiguriert die korrekte ID 11, Offset und Limits aus YAML.
* AC-C15-C: `reflash_motors_if_needed` ist idempotent — zweiter Aufruf ist no-op.
* AC-C15-D: `calibrate` liefert RMS < 0.5 px auf einem sauberen 30-Bild-Datensatz.

## Nicht-Ziele

* Kein Online-Kalibrierungs-Workflow (Daemon-integriert).
* Keine PID-Tuning-Tools im Repo.

## Risiken

* **R-C15-1**: USB-Hub-Power kann die Erkennung der Motoren beeinträchtigen. Mitigation: Doku im README + klare Fehlermeldungen.
* **R-C15-2**: Reflash mit falscher Firmware-Datei kann Motor unbrauchbar machen. Mitigation: Firmware-Version-Check + Signatur.
