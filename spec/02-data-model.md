# 02 — Datenmodell

Dieses Dokument fasst die persistenten und Wire-Datenstrukturen des Daemons zusammen. Alle hier aufgeführten Strukturen leben in einem der drei Bereiche:

* **Pydantic-Wire-Modelle** (`daemon/app/models.py`, lokale Router-Files): JSON-Schema der REST-/WS-API.
* **Zenoh-Protokoll-Modelle** (`io/protocol.py`): Wire-Format zwischen SDK und Daemon.
* **Backend-Datenklassen** (`daemon/backend/*/backend.py`, `daemon/backend/abstract.py`): interne Statusobjekte.

Wo zwei Modelle dieselbe physikalische Größe ausdrücken (z. B. Kopfpose), werden sie durch Konvertierungsmethoden (`as_any_pose`, `from_pose_array`, `to_pose_array`) verbunden.

## Pose-Modelle

### `Matrix4x4Pose`

Verwendung: WebSocket- und REST-Endpunkte, bevorzugt für Backend-Output.

| Feld | Typ                         | Bemerkung                                |
| ---- | --------------------------- | ---------------------------------------- |
| `m`  | `list[list[float]]` (4x4)   | Homogene Transformationsmatrix.          |

### `XYZRPYPose`

Verwendung: menschenlesbare Pose-Eingabe.

| Feld    | Typ     | Einheit | Bemerkung                                          |
| ------- | ------- | ------- | -------------------------------------------------- |
| `x`     | `float` | Meter   |                                                    |
| `y`     | `float` | Meter   |                                                    |
| `z`     | `float` | Meter   |                                                    |
| `roll`  | `float` | rad     |                                                    |
| `pitch` | `float` | rad     |                                                    |
| `yaw`   | `float` | rad     |                                                    |

`as_any_pose()` konvertiert in `Matrix4x4Pose` und umgekehrt.

### `FullBodyTarget`

Repräsentiert das Set Zielzustände für Kopf + Antennen + Body-Yaw.

| Feld                 | Typ                                | Bemerkung                                |
| -------------------- | ---------------------------------- | ---------------------------------------- |
| `head_pose`          | `Matrix4x4Pose \| XYZRPYPose \| None` | Optional.                                |
| `body_yaw`           | `float \| None`                    | rad, optional.                            |
| `antenna_joints`     | `tuple[float, float] \| None`      | (left, right) in rad.                    |

### `FullState`

Repräsentiert den vollständigen aktuellen Zustand. WebSocket-Stream über `/api/state/full/ws`.

| Feld                  | Typ                | Bemerkung                                          |
| --------------------- | ------------------ | -------------------------------------------------- |
| `head_pose`           | `Matrix4x4Pose`    | aktuelle Kopfpose                                   |
| `body_yaw`            | `float`            | aktueller Body-Yaw (rad)                            |
| `antenna_joints`      | `tuple[float, float]` | aktuelle Antenna-Positionen                       |
| `joint_positions`     | `list[float]`      | alle Motoren-Joint-Positionen (rad)                |
| `doa`                 | `DoAInfo \| None`  | letzte Direction-of-Arrival-Messung                |
| `timestamp`           | `float`            | UNIX-Timestamp                                      |

## Motor-Modelle

### `MotorControlMode` (Enum, in `backend/abstract.py`)

* `LIMP` — Motoren stromlos / nachgiebig (manueller Modus).
* `STIFF` — Motoren aktiv mit Position-Setpoint.
* `GRAVITY_COMP` — Position halten unter Gravity Compensation.

### `MotorStatus` (Pydantic, `routers/motors.py`)

| Feld   | Typ                  | Bemerkung                                |
| ------ | -------------------- | ---------------------------------------- |
| `mode` | `MotorControlMode`   | aktueller Steuermodus                    |

### `MotorConfig` (Dataclass, `utils/hardware_config/parser.py`)

| Feld     | Typ     | Bemerkung                                |
| -------- | ------- | ---------------------------------------- |
| `id`     | `int`   | Dynamixel-ID (10–18 lt. Default-YAML)    |
| `name`   | `str`   | logischer Name (z. B. `stewart_1`)       |
| `offset` | `float` | Nullpunkt-Offset (rad)                   |

### `ReachyMiniConfig` (Dataclass)

| Feld       | Typ                | Bemerkung                                |
| ---------- | ------------------ | ---------------------------------------- |
| `serial`   | `SerialConfig`     | Baudrate, Port-Hints                     |
| `motors`   | `list[MotorConfig]`| 9 Motoren (Body-Yaw + 6 Stewart + 2 Antennen) |

Quelle: `assets/config/hardware_config.yaml`.

## Move-Modelle

### `Move` (ABC, `motion/move.py`)

Abstrakte Basisklasse mit `evaluate(t: float) -> FullBodyTarget` und `duration() -> float`.

### `GotoMove` (`motion/goto.py`)

| Feld              | Typ                        | Bemerkung                                            |
| ----------------- | -------------------------- | ---------------------------------------------------- |
| `start`           | `FullBodyTarget`           | Startzustand                                         |
| `target`          | `FullBodyTarget`           | Zielzustand                                          |
| `duration`        | `float`                    | Dauer in Sekunden                                    |
| `interpolation`   | `InterpolationTechnique`   | Lineare/Minimum-Jerk-Interpolation (`utils/interpolation.py`) |

### `RecordedMove` (`motion/recorded_move.py`)

| Feld              | Typ                  | Bemerkung                                |
| ----------------- | -------------------- | ---------------------------------------- |
| `frames`          | `np.ndarray`         | Shape `(N, joint_count)`                 |
| `frame_period`    | `float`              | Sekunden pro Frame                       |
| `name`            | `str`                | Dataset-Name                             |
| `metadata`        | `dict`               | optionale HF-Metadaten                   |

`RecordedMoves` (registry) verwaltet preload + lookup; HF-Datasets aus `DEFAULT_DATASETS` werden über `huggingface_hub.snapshot_download` geladen.

## Task-/Job-Modelle

### `TaskRequest` (Zenoh, `io/protocol.py`)

Basis für alle SDK-Anfragen.

| Feld        | Typ      | Bemerkung                                |
| ----------- | -------- | ---------------------------------------- |
| `task_id`   | `UUID`   |                                          |
| `type`      | `str`    | Diskriminator (`goto`, `play_move`, …)   |
| `payload`   | `bytes`  | Subclass-spezifisch (CBOR/JSON)          |

### `GotoTaskRequest`

| Feld           | Typ                  | Bemerkung                                |
| -------------- | -------------------- | ---------------------------------------- |
| `task_id`      | `UUID`               |                                          |
| `target`       | `FullBodyTarget`     |                                          |
| `duration`     | `float`              |                                          |
| `interpolation`| `InterpolationTechnique` |                                      |

### `PlayMoveTaskRequest`

| Feld            | Typ      | Bemerkung                                |
| --------------- | -------- | ---------------------------------------- |
| `task_id`       | `UUID`   |                                          |
| `dataset_name`  | `str`    | HF-Dataset-Name                          |
| `speed`         | `float`  | 1.0 = normal                             |

### `TaskProgress` (Wire-Update)

| Feld         | Typ            | Bemerkung                                |
| ------------ | -------------- | ---------------------------------------- |
| `task_id`    | `UUID`         |                                          |
| `state`      | `TaskState`    | s.u.                                     |
| `progress`   | `float`        | 0..1                                     |
| `message`    | `str \| None`  | Fehlermeldung wenn vorhanden             |

### `TaskState` (Enum)

* `PENDING`
* `RUNNING`
* `DONE`
* `CANCELED`
* `ERROR`

### `MoveUUID` (in `routers/move.py`)

| Feld    | Typ            | Bemerkung                                |
| ------- | -------------- | ---------------------------------------- |
| `uuid`  | `UUID`         | clientseitig generierbar                 |

### `JobInfo` (`daemon/app/bg_job_register.py`)

| Feld          | Typ              | Bemerkung                                  |
| ------------- | ---------------- | ------------------------------------------ |
| `id`          | `UUID`           |                                            |
| `status`      | `JobStatus`      | `PENDING`, `RUNNING`, `DONE`, `FAILED`     |
| `created_at`  | `datetime`       |                                            |
| `finished_at` | `datetime \| None` |                                          |
| `exit_code`   | `int \| None`    |                                            |
| `command`     | `str`            | mit `shlex` zusammengesetzt                |

## App-Modelle

### `AppInfo` (Dataclass, `apps/__init__.py`)

| Feld              | Typ                  | Bemerkung                                |
| ----------------- | -------------------- | ---------------------------------------- |
| `id`              | `str`                | meist HF-Space-Slug                      |
| `name`            | `str`                |                                          |
| `description`     | `str`                |                                          |
| `source`          | `SourceKind`         | s.u.                                     |
| `source_url`      | `str \| None`        | HF Space URL                             |
| `local_path`      | `Path \| None`       | venv-/Code-Pfad                          |
| `version`         | `str \| None`        |                                          |

### `SourceKind` (Enum)

* `HF_SPACE_PUBLIC`
* `HF_SPACE_PRIVATE`
* `LOCAL`

### `RunningApp` (Dataclass)

| Feld            | Typ                | Bemerkung                                |
| --------------- | ------------------ | ---------------------------------------- |
| `app_id`        | `str`              |                                          |
| `pid`           | `int`              |                                          |
| `started_at`    | `datetime`         |                                          |
| `state`         | `AppState`         | s.u.                                     |

### `AppState` (Enum)

* `STARTING`
* `RUNNING`
* `STOPPING`
* `STOPPED`
* `CRASHED`

### `HfInstallInfo` (`apps/sources/app_update_checker.py`)

| Feld           | Typ            | Bemerkung                                |
| -------------- | -------------- | ---------------------------------------- |
| `repo_id`      | `str`          | HF-Repo                                  |
| `revision`     | `str`          | committed Hash                            |
| `installed_at` | `datetime`     |                                          |

### `AppUpdateInfo` / `AppUpdateStatus`

Repräsentiert ob für eine installierte App eine neuere Revision auf HF verfügbar ist.

### `OAuthSession` (`apps/sources/hf_auth.py`)

| Feld           | Typ        | Bemerkung                                 |
| -------------- | ---------- | ----------------------------------------- |
| `state`        | `str`      | CSRF/State-Token                          |
| `code_verifier`| `str`      | PKCE-Verifier                              |
| `redirect_uri` | `str`      |                                            |
| `expires_at`   | `datetime` | Sessions werden TTL-basiert bereinigt.    |

## Daemon-Modelle

### `Daemon` Status

`Daemon` (`daemon/daemon.py`) liefert `DaemonStatus`:

| Feld              | Typ                 | Bemerkung                                |
| ----------------- | ------------------- | ---------------------------------------- |
| `state`           | `DaemonState`       | `STARTING`, `RUNNING`, `STOPPING`, `STOPPED` |
| `backend_status`  | `BackendStatus`     | siehe unten                              |
| `pid`             | `int`               |                                          |
| `uptime_s`        | `float`             |                                          |

### Backend-Status (variantenspezifisch)

| Klasse                       | Verwendung           |
| ---------------------------- | -------------------- |
| `RobotBackendStatus`         | echte Hardware       |
| `MujocoBackendStatus`        | MuJoCo-Sim           |
| `MockupSimBackendStatus`     | Mockup-Sim           |

Alle drei haben mindestens `is_alive`, `last_error`, `motor_mode`.

## WiFi-Modelle

### `WifiMode` (Enum, `routers/wifi_config.py`)

* `STATION` — verbunden mit einem AP.
* `HOTSPOT` — Roboter ist Access Point.
* `OFFLINE` — kein WiFi.

### `WifiStatus`

| Feld              | Typ                          | Bemerkung                                |
| ----------------- | ---------------------------- | ---------------------------------------- |
| `mode`            | `WifiMode`                   |                                          |
| `ssid`            | `str \| None`                | nur in STATION                           |
| `ip_address`      | `str \| None`                |                                          |
| `signal_strength` | `int \| None`                | dBm                                      |
| `last_error`      | `WifiError \| None`          |                                          |

## Audio-Modelle

### `AudioDevice` (`routers/volume_control.py`)

| Feld    | Typ                | Bemerkung                                |
| ------- | ------------------ | ---------------------------------------- |
| `id`    | `str \| int`       | OS-spezifisch                            |
| `name`  | `str`              |                                          |
| `type`  | `AudioDeviceType`  | `INPUT` \| `OUTPUT`                      |

### `DoAInfo` (`routers/state.py`)

| Feld              | Typ        | Bemerkung                                |
| ----------------- | ---------- | ---------------------------------------- |
| `angle_deg`       | `float`    | 0..360                                   |
| `confidence`      | `float`    | 0..1                                     |
| `timestamp`       | `float`    | UNIX-Sekunden                            |

## Media-Modelle

### `MediaBackend` (Enum)

* `DEFAULT`
* `GSTREAMER`
* `WEBRTC`
* `SOUNDDEVICE_OPENCV`
* `SOUNDDEVICE_NO_VIDEO`
* `NO_MEDIA`

### `CameraResolution` (Enum)

Vordefinierte Kamera-Auflösungs-Profile (Wireless: vier Modes für Arducam; Lite: USB-Standardmodi). Quelle: `media/camera_constants.py`.

### `CameraSpecs` (Dataclass, mit Subklassen)

| Feld       | Typ                | Bemerkung                                |
| ---------- | ------------------ | ---------------------------------------- |
| `name`     | `str`              |                                          |
| `resolutions` | `list[CameraResolution]` |                                  |
| `intrinsics_path` | `Path \| None`  | Kalibrierungsdatei                      |

Subklassen: `ArducamSpecs`, `ReachyMiniLiteCamSpecs`, `ReachyMiniWirelessCamSpecs`, `OlderRPiCamSpecs`, `MujocoCameraSpecs`, `GenericWebcamSpecs`.

## Zustandsmaschinen

### Daemon-Statemachine

```
   ┌──────────┐   start    ┌──────────┐  setup ok   ┌─────────┐
   │ STOPPED  │ ─────────► │ STARTING │ ──────────► │ RUNNING │
   └──────────┘            └──────────┘             └────┬────┘
        ▲                                               │ stop
        │                                               ▼
        │                ┌──────────────────────┐  ┌──────────┐
        └────────────────│        FAILED        │◄─│ STOPPING │
                         └──────────────────────┘  └──────────┘
```

### App-Lifecycle

```
   STARTING ──► RUNNING ──► STOPPING ──► STOPPED
                   │                       ▲
                   ▼                       │
                 CRASHED ───────── manual restart
```

### Move-Tasks

```
   PENDING ──► RUNNING ──► DONE
                  │
                  ├──► CANCELED  (Stop-API)
                  └──► ERROR     (Backend-Fehler)
```

### WiFi-Mode-Machine

```
   OFFLINE ◄──► STATION
       ▲          │
       └──► HOTSPOT
```

## Persistenz

| Bereich         | Speicherort                                              | Lebensdauer                |
| --------------- | -------------------------------------------------------- | -------------------------- |
| HF-Token        | OS-Keychain (`keyring`) bzw. Filesystem-Fallback         | Bis Logout/Reset           |
| App-Codes       | `~/.cache/reachy_mini/apps/<id>/`                        | Bis Uninstall              |
| App-venvs       | `~/.cache/reachy_mini/apps/<id>/venv/`                   | Bis Uninstall / Reset      |
| HF-Cache        | `~/.cache/huggingface/`                                  | Bis manueller Cache-Clear  |
| Recorded Moves  | `~/.cache/huggingface/datasets/`                         | Bis Cache-Clear            |
| First-Wake-Up-Flag | `~/.config/reachy_mini/first_wake_up_done`            | persistent                 |
| Hardware-Config | `src/reachy_mini/assets/config/hardware_config.yaml`     | Im Package                 |
| Camera-Intrinsics| `src/reachy_mini/assets/calibration/`                   | Im Package; pro Auflösung  |

## Validierungsregeln (zusammengefasst)

* Posenwerte müssen finite Floats sein; NaN/Inf führen zu HTTP 422.
* Joint-Positionen werden vor `set_target` clampt durch `SafetyLimits` (s. C04).
* `body_yaw` ist auf das Stewart-Soft-Limit (Implementation-spezifisch, mechanisch < ±π) begrenzt.
* `duration` für Goto MUSS positiv sein.
* Datset-Namen MÜSSEN dem HF-Schema `<user>/<repo>` entsprechen oder in `DEFAULT_DATASETS` aufgelistet sein.
