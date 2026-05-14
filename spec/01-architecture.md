# 01 — Architektur

## Systemkontext

```
                        ┌──────────────────────┐
                        │ HuggingFace Spaces   │
                        │   (App-Katalog)      │
                        └──────────┬───────────┘
                                   │ HTTPS (Spaces API, OAuth PKCE)
                                   ▼
   ┌────────┐   REST/WS   ┌─────────────────────────────────────────┐   Zenoh   ┌────────┐
   │ Client │ ◄──────────►│           Reachy Mini Daemon            │ ◄────────►│  SDK   │
   │ (App,  │   WebRTC    │ (FastAPI + Backend + Media + IO + BLE)  │  Pub/Sub  │ Apps   │
   │ Dash)  │ ◄──────────►│                                         │           └────────┘
   └────────┘             └───────┬────────────┬────────────────┬───┘
                                  │            │                │
                                  ▼            ▼                ▼
                          ┌────────────┐ ┌──────────┐  ┌────────────────┐
                          │ Motors via │ │ ReSpeaker│  │ Arducam /      │
                          │ Dynamixel  │ │ Audio    │  │ Picamera /     │
                          │ XL330      │ │ Card     │  │ USB-Webcam     │
                          └────────────┘ └──────────┘  └────────────────┘
                                  ▲
                                  │ GPIO24 (Shutdown), BLE (Provisioning)
                                  ▼
                          ┌────────────────────────────┐
                          │  Smartphone (BLE Wizard)   │
                          └────────────────────────────┘
```

## Komponenten-Sicht

Die zentralen Komponenten und ihre Verantwortlichkeiten:

| Komponente              | Verantwortung                                                                                          | Quelle                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| **Daemon**              | Lifecycle des Backend-Prozesses, Restart, Watchdog, zentrales WebRTC-Relay-Bootstrapping.              | `daemon/daemon.py`                                  |
| **Backend (abstract)**  | Synchrone Hardware-API: Kopfpose lesen/setzen, Motoren steuern, Sensoren auslesen, Status berichten.   | `daemon/backend/abstract.py`                        |
| **Real Backend**        | Ansteuerung echter Motoren (Rust-Binding `Xl330PyController`), BMI088 IMU, ReSpeaker.                  | `daemon/backend/robot/backend.py`                   |
| **MuJoCo Backend**      | Physiksimulation über MuJoCo MJCF; sendet/empfängt Frames im Sim-Loop.                                  | `daemon/backend/mujoco/backend.py`                  |
| **Mockup Sim Backend**  | Reiner In-Memory-Backend ohne Physics für Tests/Schreibtischentwicklung.                                | `daemon/backend/mockup_sim/backend.py`              |
| **Kinematics**          | FK/IK für Stewart-Plattform + Antennen. Auswahl analytisch / NN / Placo.                                | `kinematics/`                                       |
| **Motion**              | Goto-Interpolation, abgespielte Aufnahmen (RecordedMove), Move-ABC.                                    | `motion/`                                            |
| **Media Manager**       | Initialisiert Audio (GStreamer / sounddevice), Kamera (GStreamer / OpenCV / UDP), WebRTC-Stack.        | `media/media_manager.py`                            |
| **WebRTC**              | Lokaler WebRTC-Daemon, GstWebRTC-Client, zentrales Signaling-Relay (SSE).                              | `media/webrtc_daemon.py`, `media/central_signaling_relay.py` |
| **Apps Manager**        | App-Discovery (HF Spaces), Installation (venv), Lifecycle (start/stop/status), Updates.                | `apps/manager.py`                                   |
| **Apps Sources**        | HF Space Lister, Update-Checker, HF Auth (PKCE), Common-venv-Installer.                                | `apps/sources/`                                     |
| **REST API**            | FastAPI-Router pro Domäne (apps, daemon, kinematics, motors, move, state, update, volume, wifi_config, hf_auth, cache, first_wake_up, logs). | `daemon/app/routers/`                               |
| **WebSocket Streams**   | Move-Updates, Apps-Manager, Logs (journalctl), Full-State, Background-Jobs.                            | `daemon/app/routers/*.py`                            |
| **Background Jobs**     | Registry + run_command + WebSocket-Log-Polling für lange Operationen.                                  | `daemon/app/bg_job_register.py`                     |
| **Zenoh IO**            | Pub/Sub mit Topic-Schema in `protocol.py`; Client (lokal) und Server (im Daemon) für SDK-Verbindung.   | `io/zenoh_client.py`, `io/zenoh_server.py`          |
| **Bluetooth Service**   | GATT-Server via D-Bus/BlueZ: Network-Config-, Status-, Command-, Device-Info-Service.                  | `daemon/app/services/bluetooth/bluetooth_service.py` |
| **GPIO Shutdown**       | GPIO24-Pin als „Power-off"-Trigger.                                                                    | `daemon/app/services/gpio_shutdown/`                |
| **Volume Control**      | Per-OS-Implementation (Linux pulsectl/alsa, macOS CoreAudio, Windows PyCAW).                           | `daemon/app/routers/volume_control*.py`             |
| **Update System**       | Wireless-Update via PyPI/Git/Editable; Branch- und Tag-Updates; Startup-Checks.                        | `utils/wireless_version/`, `daemon/app/routers/update.py` |
| **Dashboard**           | Jinja2-Templates + Vanilla-JS, served at `/`. Sections: Daemon, Apps, AppStore, Update, WiFi, Cache, MovePlayer, Notification, Logs. | `daemon/app/dashboard/`                              |
| **System Tools (CLI)**  | `scan_motors`, `reflash_motors`, `setup_motor`, Kamera-Kalibrierungspipeline.                          | `tools/`                                             |
| **Hardware Config**     | YAML-Parser für `hardware_config.yaml` (Motor-IDs, Baudrate).                                          | `utils/hardware_config/`, `assets/config/hardware_config.yaml` |

## Schicht-Architektur

```
   ┌────────────────────────────────────────────────────────────────────┐
   │ Presentation Layer:  Dashboard (HTML+JS) · CLI · BLE GATT          │
   ├────────────────────────────────────────────────────────────────────┤
   │ Edge Layer:          FastAPI Routers · WebSocket · Zenoh Server    │
   ├────────────────────────────────────────────────────────────────────┤
   │ Domain Layer:        AppManager · MediaManager · MotionPlayer      │
   ├────────────────────────────────────────────────────────────────────┤
   │ Abstraction Layer:   Backend (ABC) · AudioBase · CameraBase ·      │
   │                      VolumeControl · Move · Kinematics             │
   ├────────────────────────────────────────────────────────────────────┤
   │ Adapter Layer:       Real-/MuJoCo-/Mockup-Backend · GStreamer ·    │
   │                      sounddevice · OpenCV · BlueZ · pulsectl       │
   ├────────────────────────────────────────────────────────────────────┤
   │ Hardware/External:   Dynamixel · BMI088 · ReSpeaker · GPIO ·        │
   │                      Raspberry Pi OS · MuJoCo · HF Spaces           │
   └────────────────────────────────────────────────────────────────────┘
```

## Verbindungsmodi (`ConnectionMode`)

Das SDK (`ReachyMini` in `reachy_mini.py`) kann sich auf drei Arten mit dem Daemon verbinden:

| Mode        | Beschreibung                                                                 | Anwendungsfall                                |
| ----------- | ---------------------------------------------------------------------------- | --------------------------------------------- |
| `localhost` | Lokaler Zenoh-Endpoint, keine Tunnels.                                       | App läuft auf demselben Host wie der Daemon. |
| `network`   | Zenoh über LAN (Discovery oder explizite Endpoint-Liste).                    | App läuft auf einem anderen Host im LAN.     |
| `auto`      | Versucht `localhost`, fällt bei Fehlschlag auf `network` zurück.             | Default für Apps, die portabel sein sollen.  |

Quelle: `reachy_mini.py` Knoten `reachy_mini_reachy_mini_connectionmode_auto_localhost_network`.

## Kommunikationsflüsse (Wireless-Variante)

### Robot-Control-Flow

```
   App                      Daemon                       Backend                    Motors
    │ ZenohClient.goto()      │                            │                          │
    ├────────────────────────►│ goto() router               │                          │
    │                         ├──► AppManager / MediaMgr ──►│ set_target(joints)       │
    │                         │                            ├─────────────────────────►│ Dynamixel write
    │                         │                            │◄─────────────────────────┤ position feedback
    │                         │◄── full_state ─────────────┤                          │
    │ ZenohSubscribe(state) ◄─┤                            │                          │
```

### App-Install-Flow (Hyperedge "App lifecycle (install/list/run)")

```
   Dashboard                  apps router                AppManager              local_common_venv
        │ POST /api/apps/install                              │                       │
        ├────────────────────────────►│ install_app(job)       │                       │
        │                              ├──── bg_job_register ─►│ run_command(uv pip)   │
        │                              │                       ├──────────────────────►│ pip install in /venvs/apps
        │ WS /api/apps/jobs/{id}/logs ◄┤                       │                       │
```

### HF OAuth Flow (Hyperedge "HuggingFace OAuth PKCE flow")

```
   Browser                       Daemon                     HF
      │ GET /api/hf-auth/oauth/start  │                       │
      ├──────────────────────────────►│ create_oauth_session  │
      │                               │  (PKCE verifier)      │
      │ 302 → HF authorize URL ◄──────┤                       │
      │──────────────────────────────────────────────────────►│
      │ ◄── redirect ?code= ───────────────────────────────── │
      │ GET /api/hf-auth/oauth/callback                       │
      ├──────────────────────────────►│ exchange_code_for_token
      │                               ├──────────────────────►│ POST /oauth/token
      │                               │                       │
      │                               │ save_hf_token         │
      │                               │ notify_token_change ──┤ to CentralSignalingRelay
      │ HTML "auth complete" page ◄───┤                       │
```

## Plattform-Profile

| Profil                       | OS              | Backend          | Audio                 | Kamera                  | BLE | WiFi   |
| ---------------------------- | --------------- | ---------------- | --------------------- | ----------------------- | --- | ------ |
| Reachy Mini Wireless          | Raspberry Pi OS | `robot`          | GStreamer + ReSpeaker | GStreamer + Arducam     | ✅   | ✅      |
| Reachy Mini Lite (Linux)     | Ubuntu/Debian   | `robot`          | sounddevice           | OpenCV USB              | ❌   | n/a    |
| Reachy Mini Lite (macOS)     | macOS           | `robot`          | sounddevice           | OpenCV USB              | ❌   | n/a    |
| Reachy Mini Lite (Windows)   | Windows         | `robot`          | sounddevice           | OpenCV USB              | ❌   | n/a    |
| Simulation                   | beliebig        | `mujoco`         | sounddevice (Mock)    | MuJoCo synthetic camera | ❌   | n/a    |
| Mockup                       | beliebig        | `mockup_sim`     | dummy                 | dummy                   | ❌   | n/a    |

## Wesentliche Cross-Cutting Concerns

* **Background Jobs** (`bg_job_register`): Einheitliches Pattern für lange Operationen (install, update, daemon-restart). API: `register_job` + `run_command` + WebSocket-Log-Stream + REST-Status.
* **Hyperkante "Background-job-driven long operations"**: koppelt Router `apps`, `update`, `daemon` mit `bg_job_register`.
* **Job-IDs sind UUIDs**, Logs werden als zeilenweise gepufferte JSON-Frames (`timestamp`, `level`, `line`) gestreamt.
* **FastAPI-Dependencies** (`get_daemon`, `get_app_manager`, `get_backend`): zentrale Inverse Inversion of Control für die Router. Hyperkante "FastAPI daemon assembly".
* **Pydantic-Models** (`Matrix4x4Pose`, `XYZRPYPose`, `FullState`, `FullBodyTarget`, `MotorStatus`, `WifiStatus`, `AppInfo`, …): einheitliches Wire-Schema. Detail in [02-data-model.md](02-data-model.md).
* **Logging**: Standard-Python-Logging; auf Wireless wird per `journalctl` per WebSocket-Endpoint (`/api/logs/journal`) gestreamt.
* **Beobachtbarkeit**: optionale **Rerun-Integration** (`utils/rerun.py`) für Replay/Debug.

## Deployment

* **Wireless**: `reachy-mini-daemon.service` (systemd), `WorkingDirectory=/home/pi`, läuft als User `pi`.
* **Lite**: Nutzer startet `reachy-mini-daemon` (oder `--sim`) manuell, Hot-Reload erwünscht.
* **Default-Port**: 8000 (FastAPI). Konfigurierbar über CLI-Flag (siehe `daemon/app/main.py:Args`).
* **Default-Zenoh-Endpoints**: aus Konfiguration; LAN-Discovery aktiv.
* **App-venvs**: unter `~/.cache/reachy_mini/apps/<id>/venv/` (Quelle: `apps/sources/local_common_venv.py`).
* **HF-Cache**: Standardpfad `~/.cache/huggingface/` (löschbar via `/api/cache/clear-huggingface`).

## Architektur-Treiber

| Treiber                     | Lösung                                                                                                            |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Plattformunabhängige Apps   | `Backend`-ABC mit drei austauschbaren Implementierungen.                                                          |
| Multi-Variante Audio        | `AudioBase`-ABC mit `GStreamerAudio` und `SoundDeviceAudio`.                                                      |
| Multi-Variante Kamera       | `CameraBase`-ABC mit `GStreamerCamera`, `OpenCVCamera`, `GStreamerUDPCamera`.                                     |
| Plattformabhängiges Volume  | Strategy-Pattern: `VolumeControl` mit Linux-/macOS-/Windows-Implementations, gewählt per `create_volume_control()`. |
| Geringer Latenz für Video   | WebRTC peer-to-peer via lokales Signaling oder zentrales Relay (für NAT-Traversal).                                |
| Stabilität langer Operationen| Background-Job-Register mit Watchdog und Resume-fähigen Logs.                                                     |
| Reset/Recovery              | Bluetooth-Reset-Befehle (`CMD_HOTSPOT`, `CMD_SOFTWARE_RESET`), Cache-Clear, HF-Token-Reset.                        |

## Architekturentscheidungen (ADR-light)

| ID         | Entscheidung                                                                              | Begründung                                                                |
| ---------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| ADR-01     | Backend ist synchron und blocking; asynchrone Aufrufe geschehen oberhalb (FastAPI/asyncio). | Klare Trennung „Hardware-Treiber-Schicht" und „API-Schicht".              |
| ADR-02     | Drei Backend-Implementierungen statt eines Adapters auf MuJoCo.                            | MuJoCo ist eine schwere Dep; Mockup erlaubt Tests ohne `mujoco`.          |
| ADR-03     | Zenoh statt MQTT/ROS für SDK↔Daemon-Kommunikation.                                         | Niedrige Latenz, LAN-Discovery, kein Broker erforderlich.                 |
| ADR-04     | FastAPI + Uvicorn statt Flask.                                                            | Async-Native, Pydantic-Integration, OpenAPI-Generation eingebaut.         |
| ADR-05     | BlueZ via D-Bus statt Custom-BLE-Stack.                                                   | Standard-Linux-Stack; GAP/GATT vollständig abgedeckt.                     |
| ADR-06     | Per-OS-Volume-Strategie statt OS-übergreifender Library.                                  | Native APIs (CoreAudio, PyCAW, pulsectl) liefern korrekte Default-Devices. |
| ADR-07     | Apps installieren in **dedizierte venvs**.                                                | Vermeidet Dep-Konflikte zwischen Apps und Daemon.                         |
| ADR-08     | App-Source = HuggingFace Spaces.                                                          | Vorhandenes Ökosystem, Hosting + Versionierung + Discovery durch HF.       |
| ADR-09     | OAuth-PKCE statt klassischer Token-Eingabe.                                               | Sicherheit (kein Token-Hard-Coding), Browser-Flow ohne Secret.            |

## Abhängigkeitsbeziehungen — Beispiel `Backend`

Der Knowledge Graph weist `Backend` als zentrale Abstraktion aus: 64 Edges, Betweenness 0.102 (höchste). Direkte Nachbarn enthalten u. a.: `MotorStatus`, `GotoModelRequest`, `RecordedMoves`, `MediaManager`, `MotorControlMode`, alle Router (`state`, `motors`, `move`, `kinematics`). Diese Liste konstituiert die effektive Public Surface von `Backend` und ist in `C02-backend-abstraction.md` formal verankert.
