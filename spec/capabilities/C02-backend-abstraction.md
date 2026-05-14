# C02 — Backend-Abstraktion

## Beschreibung

`Backend` (`daemon/backend/abstract.py`) ist die zentrale Hardware-Abstraktion. Sie bietet eine **synchrone** Schnittstelle für Kopfpose/Motoren/IMU/Sensoren. Drei Implementierungen müssen sich austauschbar verhalten:

1. `RobotBackend` — echte Hardware (Dynamixel XL330 via Rust-Crate `rustypot`, BMI088 IMU).
2. `MujocoBackend` — Physik-Simulation; Sub-Backend `MujocoMockupBackend` als Fallback ohne `mujoco`-Lib.
3. `MockupSimBackend` — leichtgewichtige Mock-Implementation für Unit-Tests.

Der `Backend` ist ein **God Node** im Knowledge Graph: 64 Edges, Betweenness 0.102. Er bündelt das Public-Surface, das alle Router (`state`, `motors`, `move`, `kinematics`) konsumieren.

## Quellen

* `daemon/backend/abstract.py` — `Backend` ABC, `MotorControlMode`.
* `daemon/backend/robot/backend.py` — `RobotBackend`, `RobotBackendStatus`.
* `daemon/backend/mujoco/backend.py`, `mujoco/utils.py` — MuJoCo-Variante.
* `daemon/backend/mockup_sim/backend.py` — Mockup-Variante.
* Graph-Hyperkante "Backend implementations (mockup_sim, mujoco, robot)".
* Graph-Hyperkante "Backend-fronted robot control API surface (state, motors, move, kinematics share Backend dependency)".

## Public-Surface (Pflichtmethoden des ABC)

| Methode                                  | Returns                  | Zweck                                              |
| ---------------------------------------- | ------------------------ | -------------------------------------------------- |
| `get_current_head_pose()`                | `Matrix4x4Pose`          | Aktuell *erreichte* Kopfpose (FK über Joints).      |
| `get_target_head_pose()`                 | `Matrix4x4Pose`          | Zuletzt *gesetzte* Zielpose.                       |
| `get_present_head_joint_positions()`     | `list[float]`            | Joint-Werte der 6 Stewart-Motoren (rad).            |
| `get_present_body_yaw()`                 | `float`                  | Body-Yaw (rad).                                    |
| `get_present_antenna_joint_positions()`  | `tuple[float, float]`    | (left, right).                                     |
| `set_target(target: FullBodyTarget)`     | `None`                   | Zielzustand für Kopf/Body/Antennen.                |
| `set_motor_mode(mode)`                   | `None`                   | `LIMP`/`STIFF`/`GRAVITY_COMP`.                     |
| `get_motor_mode()` / `get_motor_control_mode()` | `MotorControlMode` | Aktueller Modus.                                  |
| `get_status()`                           | `BackendStatus`          | Subklassenspezifisch.                              |
| `is_move_running()` / `is_alive()`       | `bool`                   |                                                   |
| `start_move(move)` / `_end_move()`       | `None`                   | Interner Lifecycle für `Move`-Ausführung.          |
| `get_imu_data()`                         | `IMUData \| None`        | nur Wireless.                                      |
| `close()`                                | `None`                   | Releases Treiber, Threads, USB-Handles.             |

> Die endgültige Liste der ABC-Methoden steht in `abstract.py`. Diese Tabelle bündelt die Methoden, die der Knowledge Graph als zentrale Konnektoren identifiziert hat.

## Anforderungen

### Pflichten der ABC

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C02-01    | `Backend` MUSS abstrakt (Python `abc.ABC`) sein und alle in der Tabelle oben gelisteten Methoden definieren.                                  |
| REQ-C02-02    | Jede Implementierung MUSS alle Methoden überschreiben oder explizit `NotImplementedError` werfen, wenn die Funktion plattformfremd ist.       |
| REQ-C02-03    | Jede Implementierung MUSS `MotorControlMode` (Enum mit `LIMP`, `STIFF`, `GRAVITY_COMP`) unterstützen.                                        |
| REQ-C02-04    | Backend-Methoden MÜSSEN **synchron blockierend** sein. Asynchrone Wrapper leben in der API-Schicht.                                          |
| REQ-C02-05    | Backend-Methoden DÜRFEN keine globalen Effekte außerhalb des Hardware-Zugriffs haben (keine Logik im REST-Layer).                            |
| REQ-C02-06    | Safety Limits MÜSSEN in jeder Implementierung enforced werden (Joint-Clamping auf `hardware_config.yaml`-Limits).                            |

### Real Backend

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C02-10    | `RobotBackend` MUSS die Motoren über `Xl330PyController` (Rust-Binding `rustypot`) ansteuern.                                                |
| REQ-C02-11    | `RobotBackend` MUSS den seriellen Port automatisch über `find_serial_port` (VID/PID-basiert) ermitteln.                                      |
| REQ-C02-12    | Bei Read/Write-Timeouts MUSS der Backend retry-mechanismen besitzen (≥ 3 Versuche, exponentielles Backoff) und nach Erschöpfung den Fehler im Status reporten. |
| REQ-C02-13    | Eine Control-Loop-Thread MUSS bei ≥ 50 Hz laufen und Targets in Motor-Commands überführen (`run_control_loop`).                              |
| REQ-C02-14    | Bei `close()` MÜSSEN der serielle Port und alle Threads sauber freigegeben werden.                                                          |
| REQ-C02-15    | `RobotBackend` MUSS optional die BMI088 IMU lesen (nur Wireless) und im `get_imu_data()` zurückgeben.                                       |

### MuJoCo Backend

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C02-20    | `MujocoBackend` MUSS aus der MJCF-Datei `descriptions/reachy_mini/mjcf/reachy_mini.xml` initialisieren.                                      |
| REQ-C02-21    | Der Sim-Loop MUSS ≥ 50 Hz laufen, mit `mj_step` und Joint-Position-Servo.                                                                    |
| REQ-C02-22    | Fehlt `mujoco` als Dep, MUSS `MujocoMockupBackend` aktiv werden (genauso wie Mockup, aber unter dem Mujoco-Namen registrierbar).             |
| REQ-C02-23    | Der MuJoCo-Backend MUSS optional eine synthetische Kamera (Mujoco-Renderer) anbieten, die `MediaManager` konsumieren kann.                   |

### Mockup Sim Backend

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C02-30    | `MockupSimBackend` MUSS ohne externe Hardware-/Sim-Libraries lauffähig sein.                                                                 |
| REQ-C02-31    | Posen werden In-Memory aktualisiert; `get_*`-Methoden MÜSSEN konsistente Werte liefern (zuletzt gesetzte Targets oder Defaults).             |
| REQ-C02-32    | Mockup MUSS deterministisch sein und keine Threads zur Geschwindigkeitsregelung erfordern.                                                   |
| REQ-C02-33    | Mockup KANN eine optionale `tick_rate` exponieren (z. B. 0 = manual tick), um Tests deterministisch zu treiben.                              |

### Auswahl-Logik

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C02-40    | Die Wahl der Implementierung MUSS aus den CLI-Args ableitbar sein: `--sim` → MuJoCo, Default → Real, optional Konfig-Override für Mockup.    |
| REQ-C02-41    | Die Fabrik-Funktion MUSS bei Backend-Init-Fehlschlag einen klar typisierten Exception werfen; Caller (Daemon) MUSS `state=FAILED` setzen.    |
| REQ-C02-42    | Tests SOLLEN über Fixtures die Backend-Selection erzwingen können (Mockup als Default für CI).                                               |

## Akzeptanzkriterien

* AC-C02-A: Die Test-Suite muss gegen jede der drei Implementierungen denselben Contract-Test bestehen (`set_target` → `get_target_head_pose` matched).
* AC-C02-B: Bei abgezogenem USB-Bus startet der Real-Backend mit `last_error` gesetzt; `MotorStatus` ist nicht lesbar (HTTP 503).
* AC-C02-C: Im Mockup ist `set_target(...)` gefolgt von `get_current_head_pose()` ≤ 1 ms (NFR-15).
* AC-C02-D: MuJoCo-Backend reagiert auf `set_target` mit physikalisch sinnvoller Trajektorie (visuell überprüfbar).

## Nicht-Ziele

* Kein Live-Switch zwischen Backends ohne Daemon-Restart.
* Keine ROS-Bridge.

## Risiken

* **R-C02-1**: Drift zwischen Implementationen führt zu unterschiedlichem App-Verhalten zwischen Sim/Real. Mitigation: Contract-Tests.
* **R-C02-2**: Rust-Binding-Fehler liefern Python-Stacktraces ohne Hardware-Kontext. Mitigation: Diagnostik im `RobotBackendStatus.last_error`.
