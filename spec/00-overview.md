# 00 — Übersicht

## Kontext

Reachy Mini ist ein open-source, programmierbarer Schreibtisch-Roboter von Pollen Robotics. Er existiert in zwei Hardware-Varianten:

* **Reachy Mini Wireless** — eigenständige Variante mit Raspberry Pi 5, Akku, ReSpeaker-Audio-Card, Arducam-Kamera, WiFi/BLE.
* **Reachy Mini Lite** — kabelgebundene Variante, an einen externen Host (Mac/Linux/Windows) angeschlossen, mit reduzierter Hardware (USB-Webcam, USB-Mic).

Beide Varianten werden zusätzlich in der **Simulation** (MuJoCo) unterstützt. Der hier spezifizierte **Reachy Mini Daemon** ist der Backend-Service, der

1. die Hardware (oder Simulation) ansteuert,
2. eine REST-/WebSocket-API für lokale & remote Clients exponiert,
3. ein Web-Dashboard ausliefert,
4. WebRTC-Streams für Audio/Video bereitstellt (Wireless-Variante),
5. ein App-Ökosystem aus HuggingFace Spaces installiert und verwaltet,
6. ein BLE-Pairing- und Provisioning-Interface für Setup-Workflows zur Verfügung stellt.

## Vision

> Der Daemon ist die einzige Software-Komponente, die Hardware direkt berührt. Alle Clients (SDK, Apps, Dashboard, externe Tools) interagieren ausschließlich über stabile, dokumentierte Schnittstellen mit dem Daemon und nicht direkt mit Motoren, Kamera oder Mikrofon.

## Geschäftliche Ziele

| ID    | Ziel                                                                                                                                |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------- |
| G-01  | **Hardware-Abstraktion**: Apps können dieselbe API benutzen, ob sie auf echter Hardware, in MuJoCo-Simulation oder im Mockup laufen. |
| G-02  | **Plattform-Portabilität**: Reachy Mini Lite läuft auf Linux, macOS und Windows; Wireless läuft headless auf Raspberry Pi OS.        |
| G-03  | **App-Ökosystem**: Entwickler veröffentlichen Apps via HuggingFace Spaces. Nutzer installieren mit einem Klick aus dem App Store.    |
| G-04  | **First-Wake-Up-Erlebnis**: Out-of-the-Box-Setup über BLE-Pairing und Web-Wizard ohne Tastatur/Monitor am Roboter.                  |
| G-05  | **Sicherheit & Stabilität**: Safety Limits werden hardwareseitig durchgesetzt; lange Operationen laufen als überwachte Background Jobs. |
| G-06  | **Beobachtbarkeit**: Log-Streaming, Job-Status und Rerun-Visualisierung sind aus dem Daemon heraus zugänglich.                       |

## Stakeholder

| Stakeholder              | Interesse                                                                       |
| ------------------------ | ------------------------------------------------------------------------------- |
| Roboter-Endnutzer        | Stabile Wake-up/Sleep-Sequenz, App-Store, einfache Erstinbetriebnahme.           |
| App-Entwickler           | Stabile Python-SDK + REST-API, Mockup-Modus für Entwicklung ohne Roboter.        |
| Plattform-Entwickler     | Klare Backend-Schnittstelle (`Backend`-ABC) und Erweiterbarkeit der Backends.    |
| Hardware-Techniker       | CLI-Tools zur Motor-Reflashing/-Diagnose und Kamera-Kalibrierung.                |
| Operations / Field-Tech  | Update-Mechanik, Logs, GPIO-Shutdown, Bluetooth-Reset.                           |

## Scope

### In Scope

* Daemon-Prozess `reachy-mini-daemon` (Entry: `daemon/app/main.py`, ASGI/Uvicorn).
* REST/WebSocket-API unter Default-Port 8000 (FastAPI).
* Zenoh Client/Server für SDK-Kommunikation (Default-Topics in `io/protocol.py`).
* Hardware-Backends (real, mujoco, mockup_sim) hinter abstraktem `Backend`.
* Media-Subsystem: Kamera, Audio, WebRTC, Signaling-Relay.
* Motion-Subsystem: Goto, RecordedMoves, Move-Abstraktion.
* Kinematik (Analytical, NN, Placo).
* App-Management (Installation, Update, Run, Stop).
* Bluetooth-Provisioning-Stack (nur Wireless).
* WiFi-Konfiguration (NetworkManager-basiert, nur Wireless).
* Volume-Steuerung (per-OS).
* HF-OAuth-Integration.
* Dashboard-UI.
* Update-Pipeline (Wireless).

### Out of Scope

* Hardware-Treiber-Implementierungen (Dynamixel, BMI088 IMU usw.) — werden über externe Crates/Module konsumiert.
* Cloud-Dienste außerhalb von HF Spaces & dem zentralen WebRTC-Signaling-Relay.
* Mobile Companion-App (außer als BLE/REST-Client).
* Robot-Schwarmkoordination / Multi-Roboter-Orchestrierung.
* End-User-Apps selbst (sie werden installiert und verwaltet, aber inhaltlich nicht spezifiziert).

## Use Cases (verdichtet)

| UC-ID | Titel                                              | Akteur               | Auslöser                                | Ergebnis                                                                                  |
| ----- | -------------------------------------------------- | -------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------- |
| UC-01 | Roboter aufwachen lassen                           | App / Dashboard      | POST `/api/move/wake-up`                | Roboter führt Wake-up-Sequenz aus und positioniert Kopf in `INIT_HEAD_POSE`.              |
| UC-02 | Zielpose ansteuern                                 | App                  | POST `/api/move/goto`                   | Hintergrund-Move interpoliert Kopf/Antennen zu Ziel; Status via WebSocket abrufbar.       |
| UC-03 | Aktuellen Roboterzustand abrufen                   | Client/Dashboard     | GET `/api/state/full`                   | Pydantic-`FullState` mit Pose, Joints, DoA.                                               |
| UC-04 | Erstinbetriebnahme via BLE                         | Endnutzer            | Smartphone scannt BLE-Service           | Roboter erscheint in BLE-Liste, Nutzer setzt WiFi-Creds und HF-Token via GATT.            |
| UC-05 | App aus dem HF-Space-Katalog installieren          | Dashboard-Nutzer     | POST `/api/apps/install`                | Hintergrund-Job klonet Space, legt venv an, registriert App. WebSocket streamt Logs.      |
| UC-06 | App starten                                        | Dashboard-Nutzer     | POST `/api/apps/{id}/start`             | AppManager spawnt Subprozess im venv mit `ReachyMini`-Client; Status verfolgbar.          |
| UC-07 | Recorded Move abspielen                            | App                  | POST `/api/move/play-dataset`           | HF-Dataset wird (cached) geladen, Move-Frames interpoliert und abgespielt.                |
| UC-08 | Kamera-Frame holen                                 | App                  | `media.get_frame()` via SDK             | Frame als numpy-Array; via WebRTC ggf. peer-to-peer gestreamt.                            |
| UC-09 | Roboter zurücksetzen                               | Operator             | BLE Reset-Command oder Web-Dashboard    | Restart Daemon / Reset HF-Token / Reset Apps-venv.                                        |
| UC-10 | Daemon updaten                                     | Operator             | POST `/api/update/start`                | Hintergrund-Job zieht neue Version (PyPI/Git/Editable) und startet Daemon neu.            |
| UC-11 | Motor reflashen                                    | Hardware-Techniker   | CLI `reachy-mini-reflash-motors`        | Schreibt korrekte IDs/Baudrates auf alle Motoren, abgleichend mit `hardware_config.yaml`. |

Detaillierte Anforderungen pro Use Case sind in den jeweiligen Capability-Dokumenten unter `capabilities/` zu finden.

## Annahmen

* Auf der Wireless-Variante läuft Raspberry Pi OS (64-bit) mit systemd, NetworkManager, BlueZ und PulseAudio/PipeWire.
* Auf Lite-Plattformen ist Python ≥ 3.10 verfügbar und der Nutzer hat USB-Zugriff (z. B. dialout-Gruppe unter Linux).
* MuJoCo wird als optionale Dependency installiert; Mockup-Variante existiert als Fallback ohne externe Hardware-Library.
* GStreamer (mit `gstwebrtc`-Plugins) ist auf Wireless verfügbar; Lite kann optional GStreamer oder OpenCV/sounddevice verwenden.

## Glossar-Hinweis

Domänenbegriffe wie *Backend*, *Hyperedge*, *Move*, *AppSource*, *DoA*, *Stewart-Plattform* werden zentral in [04-glossary.md](04-glossary.md) definiert.
