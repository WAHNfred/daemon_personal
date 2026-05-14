# 03 — Schnittstellen

Der Daemon exponiert **vier Hauptkanäle**:

1. **REST/HTTP** — FastAPI auf Port 8000 (Default).
2. **WebSocket** — Sub-Pfade für Live-Streams (Logs, State, Job-Logs, Apps, Move-Updates).
3. **Zenoh Pub/Sub** — primärer Kanal für SDK ↔ Daemon (niedrige Latenz, LAN-Discovery).
4. **Bluetooth GATT** — nur Wireless, für Provisioning vor erstem WLAN-Login.

Plus zwei „Outbound"-Kanäle:

5. **WebRTC** — peer-to-peer Audio/Video an Clients (Browser/Apps).
6. **HTTP-Clients zu HF/CentralRelay** — OAuth, Spaces-API, Signaling.

## 3.1 REST-API

Basis-URL: `http://<host>:8000/api`. Alle Endpunkte liefern JSON, sofern nicht anders dokumentiert. Detail siehe [capabilities/C07-rest-api.md](capabilities/C07-rest-api.md).

### Router-Übersicht

| Router            | Mountpoint              | Verantwortung                                                                                     |
| ----------------- | ----------------------- | ------------------------------------------------------------------------------------------------- |
| `apps`            | `/api/apps`             | Auflistung, Installation, Updates, Start/Stop von Apps.                                            |
| `cache`           | `/api/cache`            | HF-Cache leeren, Apps-venv leeren.                                                                |
| `daemon`          | `/api/daemon`           | `start`/`stop`/`restart`/`status` des Daemons.                                                    |
| `first_wake_up`   | `/api/first-wake-up`    | Get/Set des First-Wake-Up-Flags.                                                                  |
| `hf_auth`         | `/api/hf-auth`          | OAuth-Start, Callback, Token-Verwaltung, Relay-Status.                                            |
| `kinematics`      | `/api/kinematics`       | Info, URDF-Download, STL-Asset-Download.                                                          |
| `logs`            | `/api/logs`             | WebSocket-Stream von `journalctl -u reachy-mini-daemon`.                                          |
| `motors`          | `/api/motors`           | `MotorStatus` lesen, `MotorControlMode` setzen.                                                   |
| `move`            | `/api/move`             | Goto, Wake-up, Sleep, Recorded-Move-Play, Move-Stop.                                              |
| `state`           | `/api/state`            | Aktuelle Pose, Joints, DoA, Full-State (REST + WS).                                               |
| `update`          | `/api/update`           | Wireless-Update-Workflow (PyPI, Git, Editable).                                                   |
| `volume`          | `/api/volume`           | Audio-Volume (Output, Mikrofon).                                                                  |
| `wifi_config`     | `/api/wifi`             | Scan, Connect, Disconnect, Hotspot-Mode, Error-Reset.                                             |

### Beispiel-Endpoints

| Methode | Pfad                                  | Body / Query                              | Response                                |
| ------- | ------------------------------------- | ----------------------------------------- | --------------------------------------- |
| GET     | `/api/state/head_pose`                | `use_pose_matrix=bool`                    | `Matrix4x4Pose` oder `XYZRPYPose`       |
| GET     | `/api/state/body_yaw`                 |                                           | `{"body_yaw": float}`                   |
| GET     | `/api/state/antenna_joint_positions`  |                                           | `[left, right]`                         |
| GET     | `/api/state/doa`                      |                                           | `DoAInfo` oder 204                      |
| GET     | `/api/state/full_state`               | `include_doa=bool`                        | `FullState`                             |
| WS      | `/api/state/full_state/ws`            | —                                         | Stream `FullState` (10–50 Hz)           |
| POST    | `/api/move/goto`                      | `GotoModelRequest`                        | `{"move_uuid": str}`                    |
| POST    | `/api/move/wake-up`                   |                                           | `{"move_uuid": str}`                    |
| POST    | `/api/move/sleep`                     |                                           | `{"move_uuid": str}`                    |
| POST    | `/api/move/play-dataset`              | `dataset_name, speed`                     | `{"move_uuid": str}`                    |
| POST    | `/api/move/stop`                      | `move_uuid?`                              | `{}`                                    |
| GET     | `/api/move/list-datasets`             |                                           | `list[str]`                             |
| WS      | `/api/move/updates`                   | —                                         | Stream `TaskProgress`                   |
| GET     | `/api/motors/status`                  |                                           | `MotorStatus`                           |
| POST    | `/api/motors/mode`                    | `{"mode": "STIFF" \| "LIMP" \| "GRAVITY_COMP"}` | `MotorStatus`                       |
| POST    | `/api/apps/install`                   | `{"id": str}`                             | `{"job_id": UUID}`                      |
| GET     | `/api/apps/jobs/{job_id}/status`      |                                           | `JobInfo`                               |
| WS      | `/api/apps/jobs/{job_id}/logs`        | —                                         | Stream Lines                            |
| POST    | `/api/apps/{id}/start`                |                                           | `{"app_id": str, "pid": int}`           |
| POST    | `/api/apps/{id}/stop`                 |                                           | `{}`                                    |
| GET     | `/api/apps/current/status`            |                                           | `RunningApp \| null`                    |
| GET     | `/api/hf-auth/status`                 |                                           | `{"is_logged_in": bool, "user": str?}`  |
| POST    | `/api/hf-auth/oauth/start`            |                                           | `302 → HF authorize URL`                |
| GET     | `/api/hf-auth/oauth/callback`         | `code, state`                             | HTML success page                       |
| DELETE  | `/api/hf-auth/token`                  |                                           | `{}`                                    |
| GET     | `/api/kinematics/info`                |                                           | aktuelle Engine + URDF-Pfad             |
| GET     | `/api/kinematics/urdf`                |                                           | `text/xml` URDF                         |
| GET     | `/api/kinematics/stl/{name}`          |                                           | `application/octet-stream`              |
| GET     | `/api/wifi/status`                    |                                           | `WifiStatus`                            |
| GET     | `/api/wifi/scan`                      |                                           | `list[ScanResult]`                      |
| POST    | `/api/wifi/connect`                   | `{"ssid": str, "password": str?}`         | `{}` + async status update              |
| POST    | `/api/wifi/hotspot/setup`             |                                           | `{}`                                    |
| POST    | `/api/wifi/forget/{ssid}`             |                                           | `{}`                                    |
| GET     | `/api/volume/output`                  | `device_id?`                              | `VolumeResponse`                        |
| POST    | `/api/volume/output`                  | `VolumeRequest`                           | `VolumeResponse`                        |
| GET     | `/api/volume/input`                   |                                           | `VolumeResponse`                        |
| POST    | `/api/volume/input`                   | `VolumeRequest`                           | `VolumeResponse`                        |
| POST    | `/api/volume/test-sound`              |                                           | `TestSoundResponse`                     |
| POST    | `/api/update/start`                   |                                           | `{"job_id": UUID}`                      |
| POST    | `/api/update/start-from-ref`          | `{"ref": str}`                            | `{"job_id": UUID}`                      |
| GET     | `/api/update/available`               |                                           | `{"available": bool, "latest": str?}`   |
| GET     | `/api/update/source`                  |                                           | `{"type": "pypi"\|"git"\|"editable", "ref": str?}` |
| WS      | `/api/update/jobs/{job_id}/logs`      | —                                         | Stream Lines                            |
| POST    | `/api/cache/clear-huggingface`        |                                           | `{}`                                    |
| POST    | `/api/cache/reset-apps`               |                                           | `{}`                                    |
| GET     | `/api/first-wake-up/status`           |                                           | `{"done": bool}`                        |
| POST    | `/api/first-wake-up/status`           | `{"done": bool}`                          | `{}`                                    |
| WS      | `/api/logs/journal`                   | —                                         | Stream `journalctl` lines               |

> Die exakte Liste ergibt sich aus den Router-Files unter `daemon/app/routers/`. Endpoint-Stabilität wird in jedem Capability-Dokument festgehalten.

### Status-Codes

| Code | Bedeutung                                                                |
| ---- | ------------------------------------------------------------------------ |
| 200  | OK                                                                       |
| 201  | Created (für POST mit erzeugter Ressource — vermieden, wir verwenden 200) |
| 204  | No Content (z. B. DoA noch nicht verfügbar)                              |
| 400  | Bad Request (Validation, Domain-Constraint verletzt)                     |
| 401  | Unauthorized (HF-Auth fehlt für gated Operationen)                       |
| 404  | Resource not found                                                       |
| 409  | Conflict (z. B. App läuft bereits)                                       |
| 422  | Unprocessable Entity (Pydantic-Fehler)                                   |
| 500  | Internal Server Error                                                    |
| 503  | Service Unavailable (Backend nicht bereit, Update läuft)                 |

### Auth

* Standardmäßig **kein** Auth-Header — der Daemon vertraut dem lokalen Netzwerk.
* Optionaler localhost-Bind möglich (CLI-Flag), siehe `Args`.
* HF-Operationen erfordern intern, dass ein HF-Token gespeichert ist.

## 3.2 WebSocket-Streams

Alle WebSocket-Endpoints senden JSON-Frames (eine Zeile = ein Frame). Bei Disconnect endet der Stream sauber; der Client SOLL reconnecten.

| Pfad                                    | Frame-Typ           | Frequenz                          |
| --------------------------------------- | ------------------- | --------------------------------- |
| `/api/state/full_state/ws`              | `FullState`         | 30–50 Hz (Backend-abhängig)       |
| `/api/move/updates`                     | `TaskProgress`      | bei Statuswechsel + Heartbeat 1 Hz |
| `/api/apps/manager/ws`                  | `RunningApp` deltas | bei Statuswechsel                 |
| `/api/apps/jobs/{job_id}/logs`          | Log-Line            | je Zeile                          |
| `/api/update/jobs/{job_id}/logs`        | Log-Line            | je Zeile                          |
| `/api/logs/journal`                     | journalctl-Line     | je Zeile (live)                   |

## 3.3 Zenoh-Protokoll

Topic-Schema in `io/protocol.py`. Default-Resource-Präfix: `reachy_mini/`.

### Topic-Übersicht

| Topic                                    | Richtung          | Payload-Schema           | Bemerkung                              |
| ---------------------------------------- | ----------------- | ------------------------ | -------------------------------------- |
| `reachy_mini/state/head_pose`            | Daemon → SDK      | `Matrix4x4Pose`          | Hot-Topic, hohe Frequenz               |
| `reachy_mini/state/body_yaw`             | Daemon → SDK      | `float`                  |                                        |
| `reachy_mini/state/antenna_joints`       | Daemon → SDK      | `(float, float)`         |                                        |
| `reachy_mini/state/full_state`           | Daemon → SDK      | `FullState`              | aggregiertes Update                    |
| `reachy_mini/state/doa`                  | Daemon → SDK      | `DoAInfo`                | nur wenn verfügbar                     |
| `reachy_mini/cmd/set_target`             | SDK → Daemon      | `FullBodyTarget`         | low-latency direct cmd                 |
| `reachy_mini/task/request`               | SDK → Daemon      | `TaskRequest`            | Goto/Play-Move/etc.                    |
| `reachy_mini/task/progress`              | Daemon → SDK      | `TaskProgress`           | per task_id                            |
| `reachy_mini/motors/mode`                | SDK ↔ Daemon      | `MotorControlMode`       | settable                               |
| `reachy_mini/media/frame`                | Daemon → SDK      | encoded image            | optional, hochpreislich                |
| `reachy_mini/media/audio_sample`         | bidi              | PCM-Frames                |                                        |

### Discovery

* **localhost**-Mode: Daemon hört auf Loopback-Endpunkt, Client verbindet ohne Discovery.
* **network**-Mode: Standard-Zenoh-Multicast-Discovery, plus Fallback auf konfigurierte Peer-IPs.

### Failure-Modi

* **Backend nicht bereit**: Daemon antwortet auf `task/request` mit `TaskProgress { state=ERROR, message="backend unavailable" }`.
* **Client-Disconnect**: laufende Tasks fahren weiter, da sie an `task_id` und nicht an die Session gebunden sind.
* **Backend-Crash**: Daemon meldet alle laufenden Tasks als `ERROR` und versucht Recovery.

## 3.4 Bluetooth GATT (nur Wireless)

D-Bus/BlueZ-Server. Quelle: `daemon/app/services/bluetooth/bluetooth_service.py`.

### Services

| Service                       | UUID-Klasse           | Charakteristiken                                                                     |
| ----------------------------- | --------------------- | ------------------------------------------------------------------------------------ |
| Device Information Service    | Standard SIG          | Manufacturer Name, Model Number, Firmware Revision (read).                            |
| Network Configuration Service | Custom (`Reachy …`)   | WiFi-Status, scan, connect, hotspot (read/write/notify).                              |
| Status Service                | Custom                | IP-Adresse, Daemon-Status, Battery (read/notify).                                     |
| Command Service               | Custom                | `CMD_HOTSPOT`, `CMD_SOFTWARE_RESET`, … (write).                                       |

### Pairing

* `NoInputAgent` als BlueZ-Agent registriert (keine Tastatur am Roboter).
* PIN/Passkey wird über `DisplayPasskey`/`DisplayPinCode` an den Daemon publiziert; nicht-Wireless-OS UI handhabt es.

### Reset-Flow

Schreibt ein Client `CMD_SOFTWARE_RESET` an die Command-Characteristic, triggert der Daemon einen kontrollierten Restart.

## 3.5 WebRTC

* **Lokales Signaling** über GStreamer `gstwebrtc-api` (gst-plugins-rs).
* **Zentrales Relay**: optional, für NAT-Traversal über `CentralSignalingRelay`. Authentifiziert via HF-Token.
* **Tracks**:
  * Video: Kamera-Stream (H264 oder VP8, je nach Browser).
  * Audio: ReSpeaker-Output (Opus).
  * Data Channel: optional für Steuerbefehle (UI Dashboard nutzt es nicht primär, REST bevorzugt).
* **Producer-ID**: pro Daemon eindeutig (UUID + Robot-Name).

## 3.6 Outbound HTTP-Clients

| Ziel                | Genutzt für                                            | Auth-Modus                                |
| ------------------- | ------------------------------------------------------ | ----------------------------------------- |
| `huggingface.co`    | App-Discovery, App-Install, Token-Issue (OAuth), HF-Datasets-Download | OAuth Bearer Token nach Login            |
| Zentraler Relay     | WebRTC-Signaling-Fallback                              | HF Bearer Token                           |
| GitHub API          | Update-Workflow: ref-Validierung über git ls-remote/HEAD-Lookup        | Anonym (Public-Repos)                     |

## 3.7 Versionierungsstrategie

* REST-API: implizite Versionierung; Breaking Changes werden in Release Notes vermerkt. Eine künftige `/v1/`-Mountstruktur ist nicht ausgeschlossen, aber NICHT Teil dieser Spec.
* Zenoh: Schema-Felder dürfen rückwärtskompatibel hinzukommen (Pydantic erlaubt Default-Felder). Inkompatible Änderungen erfordern eine neue Topic-Generation `reachy_mini/v2/...`.
