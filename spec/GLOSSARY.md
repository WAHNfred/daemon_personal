# Reachy Mini Daemon — Domain Glossary

> **Kanonisches Begriffsmodell der Daemon-Spezifikation.** Diese Datei ist die Single Source of Truth für Wording, Begriffsbeziehungen und Synonyme.
> Verwendung mit dem Skill `grill-me-with-docs`: jeder Plan, jedes Requirement, jeder Code-Review-Kommentar wird gegen dieses Glossar geprüft. Begriffe in Spalte **„Kanonisch"** sind verbindlich; Begriffe in **„NICHT verwenden"** sind durch die kanonische Form zu ersetzen.

| Feld                  | Inhalt                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------- |
| Form                  | kanonische Schreibweise + Plural (wenn sinnvoll)                                              |
| Definition            | präzise, ≤ 2 Sätze                                                                            |
| Quelle (Code)         | Pfad unter `src/reachy_mini/` oder externes System                                            |
| Spec-Anker            | Capability-IDs / REQ-IDs / Querschnitts-Dokumente                                            |
| Verwandt              | Begriffe in diesem Glossar, die typisch zusammen auftreten                                    |
| NICHT verwenden       | Synonyme, falsche Übersetzungen, paraphrasierte Formen — durch „Kanonisch" zu ersetzen        |

Die alphabetische Quick-Reference liegt in [`04-glossary.md`](04-glossary.md). **Dieses Dokument** ist die thematisch geordnete Master-Quelle. Im Konfliktfall gilt `GLOSSARY.md`.

---

## Inhalts­verzeichnis

1. [Roboter & Hardware](#1-roboter--hardware)
2. [Daemon & Lifecycle](#2-daemon--lifecycle)
3. [Backend-Abstraktion](#3-backend-abstraktion)
4. [Kinematik](#4-kinematik)
5. [Motion & Tasks](#5-motion--tasks)
6. [Media & Streaming](#6-media--streaming)
7. [Apps & Ökosystem](#7-apps--ökosystem)
8. [Authentifizierung & Sicherheit](#8-authentifizierung--sicherheit)
9. [Netzwerk & IO](#9-netzwerk--io)
10. [API & Schnittstellen](#10-api--schnittstellen)
11. [Datenmodelle](#11-datenmodelle)
12. [Plattform & Deployment](#12-plattform--deployment)
13. [Tools, Kalibrierung, Wartung](#13-tools-kalibrierung-wartung)
14. [Konventionen der Spezifikation](#14-konventionen-der-spezifikation)

---

## 1. Roboter & Hardware

### Reachy Mini
* **Form:** `Reachy Mini`
* **Definition:** Open-Source-Desktop-Roboter, existiert in zwei Hardware-Varianten (Wireless, Lite) plus Simulation.
* **Quelle:** Produktname (Pollen Robotics).
* **Spec-Anker:** [`00-overview.md`](00-overview.md) Kontext.
* **Verwandt:** Reachy Mini Wireless, Reachy Mini Lite, Simulation.
* **NICHT verwenden:** „Reachy" (mehrdeutig — gibt es auch als anderer Roboter), „Mini Robot".

### Reachy Mini Wireless
* **Form:** `Reachy Mini Wireless` · alternativ kurz: `Wireless-Variante`
* **Definition:** Eigenständige Variante mit Raspberry Pi 5, Akku, ReSpeaker-Audio-Card, Arducam, WiFi/BLE.
* **Spec-Anker:** [`01-architecture.md`](01-architecture.md) Plattform-Profile.
* **Verwandt:** Raspberry Pi OS, ReSpeaker, Arducam, BLE, Hotspot Mode.
* **NICHT verwenden:** „Standalone-Reachy", „Reachy Pro".

### Reachy Mini Lite
* **Form:** `Reachy Mini Lite` · alternativ kurz: `Lite-Variante`
* **Definition:** Kabelgebundene Variante, betrieben über externen Host (Linux/macOS/Windows); USB-Webcam und USB-Mikrofon, kein BLE/WiFi.
* **Spec-Anker:** [`01-architecture.md`](01-architecture.md) Plattform-Profile.
* **Verwandt:** sounddevice, OpenCVCamera, USB.
* **NICHT verwenden:** „Reachy Mini Wired", „Tethered Reachy".

### Simulation
* **Form:** `Simulation` · technisch: `MuJoCo Backend`
* **Definition:** Physikalische Simulation des Roboters in MuJoCo (MJCF-Modell `reachy_mini.xml`).
* **Spec-Anker:** C02 (REQ-C02-20..23).
* **Verwandt:** MuJoCo, MJCF, MujocoBackend, MujocoMockupBackend.
* **NICHT verwenden:** „Sim-Mode", „Mock" (Mock ist etwas anderes — siehe Mockup Backend).

### Mockup / Mockup Backend
* **Form:** `Mockup` · technisch: `MockupSimBackend`
* **Definition:** Leichtgewichtige In-Memory-Variante ohne Physik, für Unit-Tests und Schreibtisch-Entwicklung. Keine Hardware-/Sim-Library nötig.
* **Spec-Anker:** C02 (REQ-C02-30..33), NFR-15.
* **Verwandt:** Backend, MuJoCo.
* **NICHT verwenden:** „Fake-Backend", „Stub-Mode" (Mockup ist offiziell).

### Stewart-Plattform
* **Form:** `Stewart-Plattform` · 6-DoF-Parallelmechanik
* **Definition:** Sechs parallele Aktuatoren (`stewart_1..stewart_6`, Motor-IDs 11–16), die den Kopf in 6 Freiheitsgraden bewegen.
* **Quelle:** `assets/config/hardware_config.yaml`, `kinematics/`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md), C03.
* **Verwandt:** Body Yaw, Antennen, Kinematik, MotorConfig.
* **NICHT verwenden:** „Hexapod", „Plattform-6DoF", „Stewart Platform" (in deutschen Texten dt. Schreibweise).

### Body Yaw
* **Form:** `Body Yaw` · Motor: `body_rotation` (ID 10)
* **Definition:** Drehung des Roboterkörpers um die vertikale Achse, ein eigener Motor.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md) `FullBodyTarget.body_yaw`, REQ-C04-13.
* **Verwandt:** FullBodyTarget, FullState, Auto-Yaw (`set_automatic_body_yaw`).
* **NICHT verwenden:** „Körperdrehung", „Base Rotation", „Pan".

### Antennen
* **Form:** `Antennen` · technisch: `antenna_joints` (Tuple `(left, right)`)
* **Definition:** Zwei serielle Antennen am Kopf des Roboters; Motor-IDs `right_antenna=17`, `left_antenna=18`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md).
* **Verwandt:** FullBodyTarget, FullState.
* **NICHT verwenden:** „Ohren", „Hörner", „Tentakel".

### Motor
* **Form:** `Motor` · Plural `Motoren` · Hardware: Dynamixel XL330-M288-T
* **Definition:** Einzelaktuator des Roboters. Gesamt 9: Body Yaw + 6 Stewart + 2 Antennen.
* **Quelle:** `tools/setup_motor.py`, `utils/hardware_config/`.
* **Spec-Anker:** C15.
* **Verwandt:** MotorConfig, MotorControlMode, MotorStatus, Dynamixel, rustypot, Xl330PyController.
* **NICHT verwenden:** „Servo", „Aktor" (außer im Kinematik-Kontext), „Joint" (Joint = Joint-Wert in rad, nicht der Motor selbst).

### MotorControlMode
* **Form:** `MotorControlMode` (Enum) · Werte `LIMP`, `STIFF`, `GRAVITY_COMP`
* **Definition:** Steuermodus aller Motoren: stromlos / aktiv mit Position-Setpoint / Position halten unter Gravity Compensation.
* **Quelle:** `daemon/backend/abstract.py`.
* **Spec-Anker:** C02, REQ-C02-03; NFR-13.
* **Verwandt:** MotorStatus, Backend.set_motor_mode.
* **NICHT verwenden:** „MotorMode" (immer mit `Control`), „Stiffness", „Compliance Mode".

### Dynamixel
* **Form:** `Dynamixel XL330-M288-T`
* **Definition:** Stewart-Motoren-Hardware; angesteuert via Rust-Crate `rustypot` (Klasse `Xl330PyController`).
* **Spec-Anker:** C02 (REQ-C02-10), C15.
* **Verwandt:** rustypot, Xl330PyController, Reflash, Motor-Scan.

### ReSpeaker
* **Form:** `ReSpeaker` · spezifisch: `XMOS XVF3800`
* **Definition:** USB-Audio-Karte des Reachy Mini Wireless mit AEC, DoA und Mehrkanal-Mikrofon.
* **Quelle:** `media/audio_control_utils.py`, `media/audio_utils.py`.
* **Spec-Anker:** C05 (REQ-C05-20..25, REQ-C05-40..42).
* **Verwandt:** AEC, DoA, asoundrc, PARAMETERS-Tabelle.
* **NICHT verwenden:** „Speaker Hat", „Mic Array" (technisch, aber unspezifisch).

### Arducam
* **Form:** `Arducam` · konkret: Arducam IMX708 (CSI)
* **Definition:** Standard-Kamera der Wireless-Variante.
* **Spec-Anker:** C05 (REQ-C05-60), [`02-data-model.md`](02-data-model.md) `ArducamSpecs`.
* **Verwandt:** Picamera, GStreamerCamera, ReachyMiniWirelessCamSpecs.

### Picamera
* **Form:** `Picamera` (libcamera-basierte Wrapper)
* **Definition:** Raspberry-Pi-Standard-Pipeline für CSI-Kameras; im Daemon über GStreamer konsumiert.
* **Spec-Anker:** C05.

### IMU
* **Form:** `IMU` · Hardware: `BMI088`
* **Definition:** Inertialsensor (Accel + Gyro), nur in der Wireless-Variante verfügbar.
* **Quelle:** `daemon/backend/robot/backend.py`.
* **Spec-Anker:** C02 (REQ-C02-15).
* **Verwandt:** RobotBackend, RobotBackendStatus.
* **NICHT verwenden:** „Gyro-Sensor" (zu eng), „Beschleunigungsmesser" (zu eng).

### GPIO24
* **Form:** `GPIO24`
* **Definition:** Raspberry-Pi-Pin, der als Hardware-Power-Off-Knopf verwendet wird (Pull-Up, Falling Edge).
* **Quelle:** `daemon/app/services/gpio_shutdown/shutdown_monitor.py`.
* **Spec-Anker:** C01 (REQ-C01-40..43), NFR-27.
* **Verwandt:** Shutdown Monitor, Sleep-Mode.

### Hardware Config (YAML)
* **Form:** `hardware_config.yaml`
* **Definition:** Single Source of Truth für Motor-Layout (IDs, Offsets, Limits) und Serial-Parameter (Baudrate 1000000).
* **Quelle:** `src/reachy_mini/assets/config/hardware_config.yaml`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md) `ReachyMiniConfig`.
* **Verwandt:** MotorConfig, SerialConfig, Setup-Tool.
* **NICHT verwenden:** „Motor Config File", „Robot Config".

---

## 2. Daemon & Lifecycle

### Daemon
* **Form:** `Daemon` (immer großgeschrieben, auf den hier spezifizierten Prozess bezogen) · Systemd-Unit: `reachy-mini-daemon.service`
* **Definition:** Der Backend-Prozess `reachy-mini-daemon`. Einzige Komponente, die Hardware direkt berührt; exponiert REST/WS/Zenoh/BLE.
* **Quelle:** `daemon/daemon.py`, `daemon/app/main.py`.
* **Spec-Anker:** C01, [`01-architecture.md`](01-architecture.md).
* **Verwandt:** DaemonState, DaemonStatus, Subsysteme.
* **NICHT verwenden:** „Server" (zu generisch), „Backend-Service" (überlappt mit Backend-ABC), „Reachy-Service".

### DaemonState
* **Form:** `DaemonState` (Enum) · Werte `STARTING`, `RUNNING`, `STOPPING`, `STOPPED`, `FAILED`
* **Definition:** Zustand des Daemon-Lifecycles als Statemachine.
* **Spec-Anker:** C01, [`02-data-model.md`](02-data-model.md).
* **Verwandt:** DaemonStatus.
* **NICHT verwenden:** „Daemon Status" (Status = Datenobjekt, State = Enum-Wert).

### DaemonStatus
* **Form:** `DaemonStatus` (Dataclass)
* **Definition:** Aggregiertes Status-Objekt: `state`, `backend_status`, `pid`, `uptime_s`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md).

### First Wake-Up
* **Form:** `First Wake-Up` · technisch: persistenter Filesystem-Flag
* **Definition:** Markiert die erste Inbetriebnahme; löst Setup-Wizard-Modus aus, solange nicht gesetzt.
* **Spec-Anker:** C01 (REQ-C01-50..52), C09 (REQ-C09-40), C10 (REQ-C10-41).
* **Verwandt:** Hotspot Mode, BLE Provisioning.
* **NICHT verwenden:** „Erstkonfiguration", „Onboarding-Flag".

### Subsystem
* **Form:** `Subsystem` (generisch)
* **Definition:** Eines der vom Daemon orchestrierten Module: Backend, MediaManager, Kinematics, ZenohServer, AppManager, BLE.
* **Spec-Anker:** C01 (REQ-C01-04..06).
* **Verwandt:** Init-Reihenfolge, degraded-running.

### Watchdog
* **Form:** `Watchdog` · konkret: systemd `Restart=on-failure`
* **Definition:** Mechanik, die den Daemon-Prozess bei Crash neustartet.
* **Spec-Anker:** C01 (REQ-C01-20..22).
* **NICHT verwenden:** „Auto-Restart" (in dieser Spec nur als Marker, nicht als Konzept).

---

## 3. Backend-Abstraktion

### Backend
* **Form:** `Backend` (ABC; oft als "Backend-Abstraktion" bezeichnet)
* **Definition:** Abstrakte Hardware-Schnittstelle (`daemon/backend/abstract.py`); zentrale Abstraktion (God Node, 64 Edges) mit drei austauschbaren Implementierungen.
* **Spec-Anker:** C02 (alle), [`01-architecture.md`](01-architecture.md) ADR-01.
* **Verwandt:** RobotBackend, MujocoBackend, MockupSimBackend, MotorControlMode, BackendStatus.
* **NICHT verwenden:** „Treiber" (zu eng), „Driver Layer", „Hardware Interface" (im Glossar reserviert für externe Doku-Begriffe).

### RobotBackend
* **Form:** `RobotBackend`
* **Definition:** Backend-Implementierung für echte Hardware; nutzt rustypot/Xl330PyController, BMI088, ReSpeaker.
* **Quelle:** `daemon/backend/robot/backend.py`.
* **Spec-Anker:** C02 (REQ-C02-10..15).
* **Verwandt:** RobotBackendStatus.
* **NICHT verwenden:** „Real Backend" (informell akzeptiert; in Spec-Texten aber `RobotBackend` bevorzugt).

### MujocoBackend
* **Form:** `MujocoBackend`
* **Definition:** Backend-Implementierung für die MuJoCo-Simulation; Sub-Backend `MujocoMockupBackend` als Fallback ohne `mujoco`-Library.
* **Quelle:** `daemon/backend/mujoco/backend.py`.
* **Spec-Anker:** C02 (REQ-C02-20..23).
* **Verwandt:** Simulation, MJCF, MujocoMockupBackend.
* **NICHT verwenden:** „MuJoCoBackend" (Bindestrichlose Form), „Mujoco-Sim-Backend".

### MockupSimBackend
* **Form:** `MockupSimBackend`
* **Definition:** Backend-Implementierung ohne externe Sim-Library; In-Memory-Pose-Tracking, deterministisch.
* **Quelle:** `daemon/backend/mockup_sim/backend.py`.
* **Spec-Anker:** C02 (REQ-C02-30..33), NFR-15.
* **Verwandt:** Mockup, Tests.

### BackendStatus
* **Form:** `BackendStatus` (Sammelbegriff) · konkrete Klassen: `RobotBackendStatus`, `MujocoBackendStatus`, `MockupSimBackendStatus`
* **Definition:** Variantenspezifisches Status-Objekt mit `is_alive`, `last_error`, `motor_mode`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md).

---

## 4. Kinematik

### Kinematik
* **Form:** `Kinematik`
* **Definition:** Schicht für Vorwärts- (FK) und Inversefunktionen (IK) der Stewart-Plattform.
* **Spec-Anker:** C03.
* **Verwandt:** FK, IK, AnyKinematics, Stewart-Plattform.
* **NICHT verwenden:** „Kinematics Engine" (englisch; in Spec-Texten deutsche Form).

### FK · Forward Kinematics
* **Form:** `FK` · `Forward Kinematics`
* **Definition:** Berechnung der Kopfpose aus gegebenen Joint-Positionen.
* **Spec-Anker:** C03 (REQ-C03-01).
* **NICHT verwenden:** „Vorwärtskinematik" (in Spec englische Abkürzung etabliert).

### IK · Inverse Kinematics
* **Form:** `IK` · `Inverse Kinematics`
* **Definition:** Berechnung der Joint-Positionen aus einer gewünschten Kopfpose.
* **Spec-Anker:** C03 (REQ-C03-01..04).
* **Verwandt:** OutOfWorkspaceError.

### AnyKinematics
* **Form:** `AnyKinematics` (Type-Alias)
* **Definition:** Union der drei Kinematik-Engines (`AnalyticalKinematics`, `NNKinematics`, `PlacoKinematics`) plus deren Mockups.
* **Quelle:** `kinematics/__init__.py`.
* **Spec-Anker:** C03.

### AnalyticalKinematics
* **Form:** `AnalyticalKinematics`
* **Definition:** Closed-form-Lösung in Rust über `ReachyMiniRustKinematics`; schnell, deterministisch, keine Constraints.
* **Spec-Anker:** C03 (REQ-C03-10..12).
* **Verwandt:** ReachyMiniRustKinematics, Auto-Yaw.

### NNKinematics
* **Form:** `NNKinematics`
* **Definition:** Neuronale Approximation auf ONNX-Basis (`OnnxInfer`).
* **Spec-Anker:** C03 (REQ-C03-20..22).
* **Verwandt:** ONNX, OnnxInfer, MockupNNKinematics.
* **NICHT verwenden:** „Neural Kinematics", „ML-IK".

### PlacoKinematics
* **Form:** `PlacoKinematics`
* **Definition:** Optimierungsbasierte IK über das `placo`-Framework; unterstützt Closed-Loop-Constraints, Collision-Model, Jacobian, Gravity Torque.
* **Spec-Anker:** C03 (REQ-C03-30..34).
* **Verwandt:** placo, KinematicsSolver, RobotWrapper, MockupPlacoKinematics.

### URDF · MJCF
* **Form:** `URDF` (Unified Robot Description Format), `MJCF` (MuJoCo XML Format)
* **Definition:** Roboterbeschreibungen — MJCF für die MuJoCo-Simulation, URDF für Kinematik/Visualisierung. URDF wird aus MJCF abgeleitet.
* **Spec-Anker:** C03 (REQ-C03-40..42), [`02-data-model.md`](02-data-model.md).
* **Verwandt:** parse_urdf_for_kinematics, /api/kinematics/urdf.

---

## 5. Motion & Tasks

### Move
* **Form:** `Move` (ABC) · Plural `Moves`
* **Definition:** Abstrakte Basisklasse jeder ausführbaren Roboterbewegung; evaluierbar an Zeit `t` mit Output `FullBodyTarget`.
* **Quelle:** `motion/move.py`.
* **Spec-Anker:** C04 (REQ-C04-01..03).
* **Verwandt:** GotoMove, RecordedMove, FullBodyTarget, Task.
* **NICHT verwenden:** „Bewegung" (zu generisch), „Animation", „Trajektorie".

### GotoMove
* **Form:** `GotoMove`
* **Definition:** Move, der von aktueller Pose zu Zielpose mit gegebener Dauer und Interpolationstechnik interpoliert.
* **Quelle:** `motion/goto.py`.
* **Spec-Anker:** C04 (REQ-C04-10..16).
* **Verwandt:** InterpolationTechnique, FullBodyTarget.

### RecordedMove · RecordedMoves
* **Form:** `RecordedMove` (Klasse) · `RecordedMoves` (Registry)
* **Definition:** Vorgespeicherte Frame-Sequenz, geladen aus einem HuggingFace-Dataset; `RecordedMoves` cached und lookup'd alle bekannten Datasets.
* **Quelle:** `motion/recorded_move.py`.
* **Spec-Anker:** C04 (REQ-C04-30..35).
* **Verwandt:** HF Dataset, DEFAULT_DATASETS, snapshot_download.
* **NICHT verwenden:** „Animation", „Pre-Recorded Sequence" (paraphrasiert).

### Wake-Up
* **Form:** `Wake-Up` (Bindestrich-Form) · auch als Verb: `wake up` (REST `POST /api/move/wake-up`)
* **Definition:** Aus `SLEEP_HEAD_POSE` zur `INIT_HEAD_POSE` fahren, parallel `wake_up.wav` abspielen.
* **Spec-Anker:** C04 (REQ-C04-20..23).
* **Verwandt:** INIT_HEAD_POSE, SLEEP_HEAD_POSE, Sleep, First Wake-Up.
* **NICHT verwenden:** „Boot-Move", „Aufwach-Bewegung".

### Sleep
* **Form:** `Sleep`
* **Definition:** Inverse Operation zu Wake-Up: zur `SLEEP_HEAD_POSE` fahren, `go_sleep.wav` abspielen.
* **Spec-Anker:** C04 (REQ-C04-21..23).

### Goto
* **Form:** `Goto` · REST: `POST /api/move/goto`
* **Definition:** Interpolierende Bewegung zu Zielpose. Implementiert als `GotoMove`.
* **Spec-Anker:** C04.

### Set-Target
* **Form:** `Set-Target` · REST: `POST /api/move/set-target` · Backend: `Backend.set_target`
* **Definition:** Low-Level-Direkt-Kommando, das das aktuelle Goto cancelt und sofort einen neuen `FullBodyTarget` übergibt.
* **Spec-Anker:** C04 (REQ-C04-50..52).
* **NICHT verwenden:** „SetPose", „SetGoal".

### InterpolationTechnique
* **Form:** `InterpolationTechnique` (Enum) · Werte `LINEAR`, `MINIMUM_JERK`
* **Definition:** Interpolationsstrategie für Goto und Move-Evaluierung. Default `MINIMUM_JERK`.
* **Quelle:** `utils/interpolation.py`.
* **Spec-Anker:** C04 (REQ-C04-12).

### Task
* **Form:** `Task` · Plural `Tasks`
* **Definition:** Asynchrone, identifizierbare Operation (Goto/Play-Move/etc.) mit `task_id` und Lifecycle. Lebt auf Zenoh-Layer und REST.
* **Quelle:** `io/protocol.py`.
* **Spec-Anker:** C04, C08.
* **Verwandt:** TaskState, TaskProgress, TaskRequest, MoveUUID.
* **NICHT verwenden:** „Job" (Job ist OS-Operation, siehe Background Job).

### TaskState
* **Form:** `TaskState` (Enum) · Werte `PENDING`, `RUNNING`, `DONE`, `CANCELED`, `ERROR`
* **Definition:** Statuswerte einer Task. Statemachine in [`02-data-model.md`](02-data-model.md).
* **Spec-Anker:** C04, C08.

### TaskProgress
* **Form:** `TaskProgress`
* **Definition:** Wire-Update einer Task: `task_id`, `state`, `progress` (0..1), optional `message`.
* **Quelle:** `io/protocol.py`.
* **Spec-Anker:** C04 (REQ-C04-43), C08 (REQ-C08-31).

### MoveUUID
* **Form:** `MoveUUID` (Wire-Wrapper) · Wert: `move_uuid` (UUID)
* **Definition:** Eindeutige ID, mit der ein REST-Aufrufer einen Move-Task-Lifecycle verfolgen oder stoppen kann.
* **Quelle:** `daemon/app/routers/move.py`.
* **Spec-Anker:** C04 (REQ-C04-15).

---

## 6. Media & Streaming

### MediaManager
* **Form:** `MediaManager`
* **Definition:** Aggregator für Audio (Backend), Kamera (Backend), WebRTC und DoA. Wählt Variante (`MediaBackend`) beim Init.
* **Quelle:** `media/media_manager.py`.
* **Spec-Anker:** C05 (REQ-C05-01..06).
* **Verwandt:** AudioBase, CameraBase, MediaBackend, WebRTC.

### MediaBackend
* **Form:** `MediaBackend` (Enum) · Werte `DEFAULT`, `GSTREAMER`, `WEBRTC`, `SOUNDDEVICE_OPENCV`, `SOUNDDEVICE_NO_VIDEO`, `NO_MEDIA`
* **Definition:** Konfiguriert, welche konkrete Audio/Kamera/WebRTC-Variante der `MediaManager` startet.
* **Spec-Anker:** C05 (REQ-C05-01), [`02-data-model.md`](02-data-model.md).
* **NICHT verwenden:** „Media Mode" (Mode ist generisch, hier `Backend`).

### AudioBase · Audio Backend
* **Form:** `AudioBase` (ABC) · Subklassen `GStreamerAudio`, `SoundDeviceAudio`
* **Definition:** Abstrakte Audio-Schicht (`media/audio_base.py`). Plattform-spezifisch durch GStreamer (Wireless) oder sounddevice (Lite) ersetzt.
* **Spec-Anker:** C05 (REQ-C05-10..32).
* **Verwandt:** DoA, ReSpeaker, ASoundRC.
* **NICHT verwenden:** „Audio Driver", „Sound Driver".

### CameraBase · Camera Backend
* **Form:** `CameraBase` (ABC) · Subklassen `GStreamerCamera`, `OpenCVCamera`, `GStreamerUDPCamera`
* **Definition:** Abstrakte Kamera-Schicht (`media/camera_base.py`).
* **Spec-Anker:** C05 (REQ-C05-50..71).
* **Verwandt:** CameraSpecs, CameraResolution, Arducam.

### CameraResolution · CameraSpecs
* **Form:** `CameraResolution` (Enum), `CameraSpecs` (Dataclass-Basis)
* **Definition:** Auflösungs-Profile pro Hardware-Variante; Specs-Subklassen: `ArducamSpecs`, `ReachyMiniLiteCamSpecs`, `ReachyMiniWirelessCamSpecs`, `OlderRPiCamSpecs`, `MujocoCameraSpecs`, `GenericWebcamSpecs`.
* **Quelle:** `media/camera_constants.py`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md), C05.

### DoA · Direction of Arrival
* **Form:** `DoA` · auch ausgeschrieben „Direction of Arrival"
* **Definition:** Winkel der dominanten Schallquelle relativ zum Mikrofonarray. Aus ReSpeaker.
* **Spec-Anker:** C05 (REQ-C05-04), [`02-data-model.md`](02-data-model.md) `DoAInfo`.
* **NICHT verwenden:** „Schallrichtung" (informell), „Sound Direction".

### AEC · Acoustic Echo Cancellation
* **Form:** `AEC`
* **Definition:** Echounterdrückung; in der ReSpeaker-Firmware (XMOS XVF3800) eingebaut.
* **Spec-Anker:** C05.

### WebRTC
* **Form:** `WebRTC`
* **Definition:** Real-Time-Audio/Video-Protokoll. Im Daemon über GStreamer `gstwebrtc-api` realisiert.
* **Spec-Anker:** C05 (REQ-C05-80..85), [`03-interfaces.md`](03-interfaces.md) §3.5.
* **Verwandt:** GstWebRTCClient, GstWebRTC, Signaling Relay.

### Signaling Relay · CentralSignalingRelay
* **Form:** `Signaling Relay` (allgemein) · `CentralSignalingRelay` (Klasse)
* **Definition:** Zentraler Server für WebRTC-Signaling, der via SSE als Fallback für NAT-Traversal verwendet wird. Authentifiziert via HF-Token.
* **Quelle:** `media/central_signaling_relay.py`.
* **Spec-Anker:** C05 (REQ-C05-82..85), C13 (REQ-C13-30).
* **Verwandt:** HF-Token, RelayState, SSE.

### ASoundRC
* **Form:** `ASoundRC` · konkret: `~/.asoundrc` mit `reachymini_audio_src`/`reachymini_audio_sink`
* **Definition:** ALSA-User-Config, die Multi-App-Audio-Routing für die ReSpeaker-Karte ermöglicht.
* **Spec-Anker:** C05 (REQ-C05-24..25).
* **Verwandt:** check_reachymini_asoundrc, write_asoundrc_to_home.

---

## 7. Apps & Ökosystem

### App
* **Form:** `App` · Plural `Apps`
* **Definition:** Nutzerinstalliertes Funktions-Bundle, meist als HuggingFace Space veröffentlicht. Verwendet das SDK; nicht Teil des Daemon-Codes.
* **Spec-Anker:** C06, [`00-overview.md`](00-overview.md) Stakeholder.
* **Verwandt:** HF Space, AppInfo, ReachyMiniApp, AppManager.
* **NICHT verwenden:** „Plugin" (Plugin impliziert In-Process-Load — Apps sind eigene Prozesse).

### AppInfo
* **Form:** `AppInfo` (Dataclass)
* **Definition:** Metadaten einer installierten App (`id`, `name`, `description`, `source`, `source_url`, `local_path`, `version`).
* **Quelle:** `apps/__init__.py`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md).

### SourceKind
* **Form:** `SourceKind` (Enum) · Werte `HF_SPACE_PUBLIC`, `HF_SPACE_PRIVATE`, `LOCAL`
* **Definition:** Herkunft einer App.

### AppManager
* **Form:** `AppManager`
* **Definition:** Singleton, das App-Lifecycle (Install/Update/Run/Stop) verwaltet. Garantiert „nur eine App gleichzeitig läuft".
* **Quelle:** `apps/manager.py`.
* **Spec-Anker:** C06 (alle).

### RunningApp · AppState
* **Form:** `RunningApp` (Dataclass), `AppState` (Enum: `STARTING`, `RUNNING`, `STOPPING`, `STOPPED`, `CRASHED`)
* **Definition:** Laufzustand der einen aktuell laufenden App.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md), C06 (REQ-C06-30..35).

### ReachyMiniApp
* **Form:** `ReachyMiniApp` (Base Class)
* **Definition:** Base-Klasse, die App-Entwickler subclassen: Hooks `on_start`, `on_stop`, `run`, optional `on_error`. Erhält einen `ReachyMini`-Client im `ConnectionMode.auto`.
* **Quelle:** `apps/app.py`.
* **Spec-Anker:** C06 (REQ-C06-40..42).
* **Verwandt:** ReachyMini (SDK).

### HF Space
* **Form:** `HF Space` · auch: `HuggingFace Space` (lang)
* **Definition:** Repository auf HuggingFace mit App-Code; durch Tag `reachy-mini-app` als Reachy-Mini-App qualifiziert.
* **Spec-Anker:** C06.
* **Verwandt:** HF, App Store.

### App Store
* **Form:** `App Store`
* **Definition:** Dashboard-Section, die qualifizierte HF Spaces auflistet (öffentlich + privat sofern eingeloggt).
* **Spec-Anker:** C14, C06 (REQ-C06-01..03).

### App venv
* **Form:** `App venv` (Plural `App-venvs`)
* **Definition:** Dediziertes Python-venv unter `~/.cache/reachy_mini/apps/<id>/venv/` für eine installierte App.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md) Persistenz, C06, ADR-07, NFR-17.
* **Verwandt:** local_common_venv, install_package.

### HfInstallInfo · AppUpdateInfo · AppUpdateStatus
* **Form:** `HfInstallInfo`, `AppUpdateInfo`, `AppUpdateStatus`
* **Definition:** Wire-Modelle für Installations- und Update-Informationen einer App.
* **Quelle:** `apps/sources/app_update_checker.py`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md), C06 (REQ-C06-20..22).

### Developer-CLI
* **Form:** `reachy-mini-make-app` (CLI-Entry-Point) · Subbefehle `create`, `check`, `publish`, `request-app-addition`
* **Definition:** CLI für App-Entwickler zum Erzeugen/Validieren/Publishen einer App.
* **Spec-Anker:** C06 (REQ-C06-50..54).
* **Verwandt:** apps/assistant.py.

---

## 8. Authentifizierung & Sicherheit

### HF · HuggingFace
* **Form:** `HF` (Kurzform) · `HuggingFace` (Volltext)
* **Definition:** Plattform für App-Hosting (Spaces), Modell-/Dataset-Hosting (Datasets) und OAuth-Authentifizierung.
* **Spec-Anker:** C06, C13.

### HF OAuth · PKCE
* **Form:** `HF OAuth` · genauer: `HF OAuth 2.0 mit PKCE` (RFC 7636)
* **Definition:** Authorization-Code-Flow mit Code-Verifier; kein Client Secret erforderlich. Public-Client-Konvention.
* **Spec-Anker:** C13, ADR-09, NFR-11.
* **Verwandt:** OAuthSession, code_verifier, state.

### OAuthSession
* **Form:** `OAuthSession` (Dataclass)
* **Definition:** In-Memory-Session während eines laufenden OAuth-Flows (`state`, `code_verifier`, `redirect_uri`, `expires_at`).
* **Quelle:** `apps/sources/hf_auth.py`.
* **Spec-Anker:** C13.

### HF Token
* **Form:** `HF Token`
* **Definition:** Bearer Token, das nach erfolgreichem OAuth-Flow erhalten und gespeichert wird. Storage bevorzugt OS-Keychain (`keyring`), Fallback Filesystem (0600).
* **Spec-Anker:** C13 (REQ-C13-10..13), NFR-10.
* **NICHT verwenden:** „API Key", „Access Token" (zu generisch).

### Safety Limits
* **Form:** `Safety Limits`
* **Definition:** Hardware-/Software-Begrenzungen für Joint-Bereiche, Body-Yaw-Range u. ä. — durch jede Backend-Implementierung enforced.
* **Spec-Anker:** NFR-14, C02 (REQ-C02-06), C04 (REQ-C04-52).
* **NICHT verwenden:** „Joint Limits" (Teilmenge), „Bounds".

---

## 9. Netzwerk & IO

### Zenoh
* **Form:** `Zenoh`
* **Definition:** Pub/Sub-Middleware, Default-Kanal für SDK ↔ Daemon-Kommunikation. LAN-Discovery, kein Broker, niedrige Latenz.
* **Spec-Anker:** ADR-03, C08, [`03-interfaces.md`](03-interfaces.md) §3.3.

### ZenohClient · ZenohServer
* **Form:** `ZenohClient` (SDK-seitig), `ZenohServer` (im Daemon)
* **Definition:** Implementationen des `AbstractClient`/`AbstractServer`. ZenohClient bedient sowohl synchrone als auch asynchrone APIs.
* **Quelle:** `io/zenoh_client.py`, `io/zenoh_server.py`.
* **Spec-Anker:** C08.
* **Verwandt:** AbstractClient, AbstractServer, ConnectionMode.

### ConnectionMode
* **Form:** `ConnectionMode` · Werte `localhost`, `network`, `auto`
* **Definition:** Verbindungsstrategie des SDK-Clients zum Daemon. `auto` versucht localhost und fällt auf network zurück.
* **Quelle:** `reachy_mini.py`.
* **Spec-Anker:** [`01-architecture.md`](01-architecture.md), C08 (REQ-C08-02).
* **NICHT verwenden:** „Connection Type", „Transport Mode".

### Topic
* **Form:** `Topic` (Zenoh) · Präfix `reachy_mini/`
* **Definition:** Schlüsselbasierte Pub/Sub-Ressource in Zenoh; Schema in `io/protocol.py`.
* **Spec-Anker:** C08, [`03-interfaces.md`](03-interfaces.md) §3.3.

### WifiMode · WifiStatus
* **Form:** `WifiMode` (Enum: `STATION`, `HOTSPOT`, `OFFLINE`), `WifiStatus` (Pydantic)
* **Definition:** WiFi-Stack-Zustände und aggregierter Status mit `mode`, `ssid`, `ip_address`, `signal_strength`, `last_error`.
* **Spec-Anker:** C10, [`02-data-model.md`](02-data-model.md).

### Hotspot Mode
* **Form:** `Hotspot Mode` · SSID typischerweise `reachy-mini-ap`
* **Definition:** Der Roboter agiert als WiFi-Access-Point für initiales Onboarding.
* **Spec-Anker:** C10 (REQ-C10-30..33), C09 (`CMD_HOTSPOT`).

### STA · Station Mode
* **Form:** `STA` · `Station Mode`
* **Definition:** WiFi-Client-Modus, verbunden mit externem AP.
* **Spec-Anker:** C10.

### NetworkManager
* **Form:** `NetworkManager` · CLI `nmcli`
* **Definition:** systemd-bezogener Linux-Network-Daemon; vom WiFi-Router des Daemons gesteuert.
* **Spec-Anker:** C10 (REQ-C10-50..51).

### BLE · GATT · GAP · BlueZ
* **Form:** `BLE` (Bluetooth Low Energy), `GATT` (Generic Attribute Profile), `GAP` (Generic Access Profile), `BlueZ` (Linux-Stack)
* **Definition:** BLE-Stack der Wireless-Variante. Daemon ist GATT-Server über D-Bus an BlueZ.
* **Spec-Anker:** C09.
* **Verwandt:** NoInputAgent, Advertisement, Characteristic, Service.

### Command Service · CommandCharacteristic
* **Form:** `BluetoothCommandService` (Service-Klasse), `CommandCharacteristic`
* **Definition:** Custom-Service, der Reset-/Setup-Befehle wie `CMD_HOTSPOT`, `CMD_SOFTWARE_RESET`, `CMD_FORGET_WIFI`, `CMD_RESET_HF_TOKEN` entgegennimmt.
* **Quelle:** `daemon/app/services/bluetooth/bluetooth_service.py`.
* **Spec-Anker:** C09 (REQ-C09-30..33).

---

## 10. API & Schnittstellen

### REST-API
* **Form:** `REST-API` · `FastAPI`-basiert
* **Definition:** HTTP-Schnittstelle des Daemons unter Default-Port 8000, OpenAPI 3.1 unter `/openapi.json`.
* **Spec-Anker:** C07, [`03-interfaces.md`](03-interfaces.md) §3.1, NFR-19.

### Router
* **Form:** `Router` (FastAPI-Konzept) · konkrete Beispiele: `apps`, `state`, `motors`, `move`, `wifi_config`, …
* **Definition:** Pro-Domäne-Endpoint-Gruppe in `daemon/app/routers/*.py`.
* **Spec-Anker:** C07 (REQ-C07-01).

### WebSocket Stream
* **Form:** `WebSocket Stream` · auch kurz `WS-Stream`
* **Definition:** Pfad, der zeilenweise JSON-Frames pusht (z. B. `/api/state/full_state/ws`, `/api/move/updates`, `/api/logs/journal`).
* **Spec-Anker:** [`03-interfaces.md`](03-interfaces.md) §3.2.

### Background Job · JobInfo · JobStatus
* **Form:** `Background Job` · technisch: `JobInfo` (Dataclass), `JobStatus` (Enum: `PENDING`, `RUNNING`, `DONE`, `FAILED`)
* **Definition:** Eine lange OS-Operation (pip install, git pull, Daemon-Restart), verfolgt über `bg_job_register`. Logs streambar via WebSocket.
* **Quelle:** `daemon/app/bg_job_register.py`.
* **Spec-Anker:** C07 (REQ-C07-30..33), C06, C11.
* **NICHT verwenden:** „Async Job", „Task" (Task ist Move-Lifecycle, nicht OS-Operation).

### Dependency
* **Form:** `Dependency` (FastAPI-Konzept) · konkret `get_daemon`, `get_app_manager`, `get_backend`
* **Definition:** Inversion-of-Control-Pattern in FastAPI, das Daemon-Subsysteme in Router-Funktionen injiziert.
* **Quelle:** `daemon/app/dependencies.py`.
* **Spec-Anker:** C07 (REQ-C07-10..12).

### OpenAPI
* **Form:** `OpenAPI 3.1`
* **Definition:** FastAPI-generiertes API-Schema unter `/openapi.json`; Single Source of Truth für SDK-Stub-Generation.
* **Spec-Anker:** NFR-19.

---

## 11. Datenmodelle

### Pydantic · Dataclass
* **Form:** `Pydantic-Modell` (Wire-Modell, leitet von `BaseModel` ab), `Dataclass` (Python `@dataclass`)
* **Definition:** Pydantic für REST/WS-Schemas; Dataclass für interne Statusobjekte.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md).
* **NICHT verwenden:** „DTO" (zu OO-lastig), „Schema" (zu generisch).

### Pose-Modelle
* **Matrix4x4Pose** — Homogene 4×4-Transformationsmatrix.
* **XYZRPYPose** — `x,y,z` (Meter), `roll,pitch,yaw` (rad). Menschenlesbare Eingabe.
* Konvertierung über `as_any_pose`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md).
* **NICHT verwenden:** „Pose-Matrix" (verwende `Matrix4x4Pose`), „RPY-Pose" (verwende `XYZRPYPose`).

### FullBodyTarget · FullState
* **FullBodyTarget** — Zielzustand: optional `head_pose`, `body_yaw`, `antenna_joints`.
* **FullState** — Aktueller Gesamtzustand mit `head_pose`, `body_yaw`, `antenna_joints`, `joint_positions`, `doa`, `timestamp`.
* **Spec-Anker:** [`02-data-model.md`](02-data-model.md), C04.

### MotorStatus
* **Form:** `MotorStatus` (Pydantic)
* **Definition:** Wire-Repräsentation `{ mode: MotorControlMode }`.
* **Quelle:** `daemon/app/routers/motors.py`.

### AudioDevice · AudioDeviceType
* **Form:** `AudioDevice` (Dataclass), `AudioDeviceType` (Enum: `INPUT`, `OUTPUT`)
* **Definition:** OS-Audio-Device-Repräsentation für Volume-API.
* **Spec-Anker:** C12.

### CameraSpecs Subklassen
* Bereits in [§6](#6-media--streaming) referenziert; vollständige Liste in [`02-data-model.md`](02-data-model.md).

---

## 12. Plattform & Deployment

### Plattform-Profil
* **Form:** `Plattform-Profil`
* **Definition:** Kombination aus Hardware-Variante + OS + Backend-Auswahl + Media-Stack. Sechs in der Spec definiert (Wireless, Lite-Linux, Lite-macOS, Lite-Windows, Simulation, Mockup).
* **Spec-Anker:** [`01-architecture.md`](01-architecture.md) Plattform-Profile.

### Raspberry Pi OS
* **Form:** `Raspberry Pi OS` (Pi-OS-Bookworm/Bullseye)
* **Definition:** Default-OS der Wireless-Variante.
* **Spec-Anker:** [`00-overview.md`](00-overview.md) Annahmen.

### systemd
* **Form:** `systemd` · Service-Unit `reachy-mini-daemon.service`
* **Definition:** Init- und Service-Manager der Wireless-Variante; ist für Auto-Start und Restart-Policy zuständig.
* **Spec-Anker:** C01 (REQ-C01-20).

### Editable / PyPI / Git Install Source
* **Form:** `Install Source` mit Werten `pypi`, `git`, `editable`
* **Definition:** Wie das Daemon-Paket installiert wurde — bestimmt das Update-Verhalten.
* **Quelle:** `daemon/app/routers/update.py:install_source`.
* **Spec-Anker:** C11.

---

## 13. Tools, Kalibrierung, Wartung

### Motor-Scan · Motor-Setup · Motor-Reflash
* **Form:** Tool-Namen: `scan_motors`, `setup_motor`, `setup_motor_rpi`, `reflash_motors`
* **Definition:** CLI-Tools für Hardware-Pflegearbeiten (Diagnose, Konfiguration, Firmware-Update der Dynamixel-Motoren).
* **Spec-Anker:** C15.

### Charuco Board
* **Form:** `Charuco Board` · Spezifikation: `DICT_4X4_1000`, 11×8, `20.75 mm` / `15.58 mm`
* **Definition:** Kombiniertes Schach- + Aruco-Muster für Kamera-Kalibrierung.
* **Spec-Anker:** C15 (REQ-C15-44).
* **NICHT verwenden:** „Checkerboard" (verwende Charuco — anders).

### Camera Calibration Pipeline
* **Form:** `Camera Calibration Pipeline`
* **Definition:** Sequenz `acquire → analyze → calibrate → scale → visualize`. Erzeugt Intrinsics-YAML pro `CameraResolution`.
* **Spec-Anker:** C15 (REQ-C15-40..45), Hyperedge im Knowledge Graph.

### Rerun
* **Form:** `Rerun` (rerun.io)
* **Definition:** Optionales Visualisierungs-/Debug-Tool für Live-Trajektorien und URDF-Logging.
* **Quelle:** `utils/rerun.py`.
* **Spec-Anker:** NFR-26.

---

## 14. Konventionen der Spezifikation

### Modalverben
* **Verbindlich (MUST / MUST NOT):** `MUSS`, `DARF NICHT`
* **Stark empfohlen (SHOULD / SHOULD NOT):** `SOLL`, `SOLL NICHT`
* **Optional (MAY):** `KANN`
* **Spec-Anker:** [`README.md`](README.md) Konventionen.
* **NICHT verwenden:** „sollte" / „muss eventuell" — unspezifisch; immer eines der drei Modalverben wählen.

### REQ-IDs
* **Form:** `REQ-C<NN>-<NN>` (z. B. `REQ-C04-12`)
* **Definition:** Stabile Anforderungs-IDs pro Capability. Werden nicht recycelt; bei Abkündigung mit `[DEPRECATED]` markiert.
* **Spec-Anker:** [`README.md`](README.md) Pflege.

### NFR-IDs
* **Form:** `NFR-<NN>` (z. B. `NFR-14`)
* **Definition:** Stabile Querschnittsanforderungen in [`99-non-functional.md`](99-non-functional.md).

### Capability-ID
* **Form:** `C<NN>` (z. B. `C05`)
* **Definition:** Eine Datei in `capabilities/`. Pflicht-Sections: Beschreibung, Akteure, Quellen, Anforderungen, Akzeptanzkriterien, Nicht-Ziele, Risiken.

### Knowledge Graph
* **Form:** `Knowledge Graph`
* **Definition:** `graphify-out/graph.json` mit AST + LLM-Extraktion. Audit-Trail-Marker: `EXTRACTED`, `INFERRED`, `AMBIGUOUS`.
* **Spec-Anker:** [`CLAUDE.md`](../CLAUDE.md) Knowledge Graph First.
* **NICHT verwenden:** „Code Graph" (zu eng), „Knowledge Base" (zu generisch).

### Hyperedge
* **Form:** `Hyperedge`
* **Definition:** Kante mit ≥ 3 Knoten im Knowledge Graph; repräsentiert ein Gruppen-Muster (z. B. „Backend implementations"). In der Spec als „Hyperkante" oder „Gruppen-Muster" referenziert.
* **Spec-Anker:** [`01-architecture.md`](01-architecture.md), Capability-Quellenangaben.

---

## Verwendung mit `grill-me-with-docs`

Dieses Glossar ist der **Domain-Anker** für den Skill `grill-with-docs`. Beim Grillen eines Plans / Requirements:

1. **Begriffs-Check** — jedes verwendete Substantiv gegen dieses Glossar prüfen; nicht-kanonische Formen ersetzen.
2. **Beziehungs-Check** — sind alle „Verwandt"-Begriffe im Plan korrekt abgedeckt (z. B. wenn von `Move` die Rede ist, müssen `Task`, `TaskState`, `FullBodyTarget` mitgedacht werden)?
3. **NICHT-verwenden-Check** — verboten gelistete Synonyme müssen vor Implementierung umgeschrieben werden.
4. **Spec-Anker-Check** — der Plan referenziert die Capability-/REQ-IDs aus diesem Glossar.

Findet der Grilling-Skill einen Begriff, der nicht im Glossar ist, gilt das als Lücke. Optionen:

* Begriff durch existierenden kanonischen Begriff ersetzen.
* Wenn der Begriff legitim neu ist: Glossar-Eintrag vorschlagen (Kanonisch, Definition, Quelle, Spec-Anker), zur Aufnahme freigeben.

Konflikt zwischen `04-glossary.md` (alphabetisches Quick-Lookup) und diesem Dokument: **`GLOSSARY.md` gilt**.
