# 04 — Glossar (alphabetisches Quick-Lookup)

> Dieses Dokument ist ein **alphabetisches Quick-Lookup** der wichtigsten Begriffe.
> **Master-Quelle** für Domain-Wording, Beziehungen, Synonyme und `grill-with-docs` ist [`GLOSSARY.md`](GLOSSARY.md). Bei Abweichungen gilt `GLOSSARY.md`.

| Begriff                    | Definition                                                                                                                          |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Daemon**                 | Der hier spezifizierte Backend-Prozess `reachy-mini-daemon`. Einzige Komponente, die Hardware direkt berührt.                       |
| **Backend**                | Abstrakte Schnittstelle (`daemon/backend/abstract.py`), die der Daemon zur Hardware-Steuerung verwendet. Drei Implementierungen.    |
| **Real Backend**           | `RobotBackend` — steuert echte Motoren, Mikrofon, Kamera.                                                                            |
| **MuJoCo Backend**         | `MujocoBackend` — Physiksimulation mit MJCF-Modell.                                                                                  |
| **Mockup Backend**         | `MockupSimBackend` — leichtgewichtige In-Memory-Variante ohne Physik.                                                                |
| **SDK**                    | `reachy_mini` Python-Package mit Klasse `ReachyMini`, das Apps und Tests verwenden.                                                  |
| **App**                    | Eine vom Nutzer installierte Funktionalität, meist als HuggingFace Space veröffentlicht. Eine App nutzt das SDK.                    |
| **App Source**             | Herkunft einer App (`SourceKind`): HF-Space-Public, HF-Space-Private, Local.                                                         |
| **App Manager**            | `AppManager` (`apps/manager.py`) — Lifecycle aller Apps (Install/Update/Run/Stop).                                                  |
| **App Store**              | Dashboard-Section, die HF-Spaces mit `reachy-mini-app`-Tag auflistet.                                                                |
| **Move**                   | Abstrakte Klasse `Move` (`motion/move.py`) — jede ausführbare Roboterbewegung, evaluierbar an `t`.                                  |
| **Goto**                   | `GotoMove` — interpoliert von aktueller Pose zu Zielpose mit gegebener Dauer/Technik.                                                |
| **Recorded Move**          | Vorgespeicherte Sequenz von Frame-Vektoren, geladen aus einem HF-Dataset.                                                            |
| **Wake-up**                | Aus `SLEEP_HEAD_POSE` zur `INIT_HEAD_POSE` fahren plus Wake-Up-Sound.                                                                |
| **Sleep**                  | Inverse Operation, fährt in `SLEEP_HEAD_POSE`.                                                                                       |
| **Kinematics**             | FK/IK-Engine für die Stewart-Plattform-Kinematik.                                                                                    |
| **Analytical Kinematics**  | Closed-form-Lösung in Rust (`ReachyMiniRustKinematics`).                                                                            |
| **NN Kinematics**          | ONNX-basierte neuronale Approximation (`OnnxInfer`).                                                                                 |
| **Placo Kinematics**       | Optimierungsbasierte IK über das `placo`-Framework (mit Closed-Loop Constraints, Collision Model, Jacobian etc.).                   |
| **Stewart-Plattform**      | 6-DoF parallele Mechanik, die den Kopf bewegt. Sechs Motoren `stewart_1..stewart_6` (IDs 11–16).                                    |
| **Body Yaw**               | Drehung des Roboterkörpers um die vertikale Achse; ein eigener Motor (ID 10).                                                       |
| **Antennen**               | Zwei serielle Antennen am Kopf: `left_antenna` (ID 18), `right_antenna` (ID 17).                                                    |
| **Motor Mode**             | `MotorControlMode` ∈ {`LIMP`, `STIFF`, `GRAVITY_COMP`}.                                                                              |
| **DoA**                    | Direction of Arrival — Winkel der Schallquelle vom Mikrofonarray.                                                                    |
| **Media Manager**          | `MediaManager` — Aggregator für Audio, Kamera, WebRTC und DoA.                                                                       |
| **Audio Backend**          | `AudioBase`-Subklasse: `GStreamerAudio` (Wireless) oder `SoundDeviceAudio` (Lite).                                                  |
| **Camera Backend**         | `CameraBase`-Subklasse: `GStreamerCamera`, `OpenCVCamera`, `GStreamerUDPCamera`.                                                    |
| **ReSpeaker**              | XMOS-basierte USB-Audio-Karte mit AEC, DoA, Mehrkanalmikrofon.                                                                       |
| **Arducam**                | Wireless-Kamera (CSI-Kamera über Picamera/GStreamer).                                                                                |
| **WebRTC**                 | Real-Time-Audio/Video-Protokoll. Im Daemon via GStreamer `gstwebrtc-api`.                                                            |
| **Signaling Relay**        | Zentraler Server für WebRTC-Signaling-Fallback. Erforderlich für NAT-Traversal.                                                      |
| **Zenoh**                  | Pub/Sub-Middleware, Default für SDK ↔ Daemon-Kommunikation.                                                                          |
| **Task**                   | Eine via Zenoh oder REST ausgelöste Operation mit `task_id` und Lifecycle (`PENDING/RUNNING/DONE/CANCELED/ERROR`).                  |
| **Job / Background Job**   | Eine lange OS-Operation (pip install, git pull, …), verfolgt über `bg_job_register`.                                                |
| **HF**                     | HuggingFace. Wird für App-Hosting (Spaces), Modell- und Dataset-Hosting (Datasets) sowie OAuth-Authentifizierung verwendet.         |
| **HF Spaces**              | Hosting-Plattform für App-Code mit eingebautem CI/CD.                                                                                |
| **HF OAuth (PKCE)**        | Authorization-Code-Flow mit PKCE-Verifier — kein Client Secret nötig.                                                                |
| **HF Token**               | Personal Access Token (Bearer), erhalten nach OAuth-Login.                                                                            |
| **BLE / Bluetooth**        | Bluetooth Low Energy via BlueZ und D-Bus auf der Wireless-Plattform.                                                                 |
| **GATT**                   | Generic Attribute Profile (BLE).                                                                                                     |
| **GAP**                    | Generic Access Profile — für Advertising und Pairing.                                                                                |
| **NetworkManager**         | systemd-bezogener Linux-Network-Daemon. Vom WiFi-Router angesteuert.                                                                 |
| **PulseAudio / PipeWire**  | Audio-Daemon auf Linux. Wir verwenden `pulsectl`-Library für Steuerung.                                                              |
| **ALSA**                   | Lowlevel-Linux-Audio-API. Wir verwenden `amixer` als Fallback wenn pulsectl nicht ausreicht.                                         |
| **CoreAudio**              | macOS-Audio-API.                                                                                                                     |
| **PyCAW / CoreAudio (Win)**| Windows-Audio-API.                                                                                                                   |
| **First Wake-Up**          | Persistenter Flag, der erste Inbetriebnahme markiert; löst den Setup-Wizard aus.                                                     |
| **Hotspot Mode**           | WiFi-AP-Modus des Roboters für initiales Onboarding, SSID i. d. R. `reachy-mini-ap`.                                                |
| **STA / Station Mode**     | WiFi-Client-Modus, verbunden mit externem AP.                                                                                        |
| **GPIO24**                 | Raspberry-Pi-Pin für Hardware-Power-Off-Knopf.                                                                                       |
| **Hardware Config**        | YAML-Datei mit Motor-Layout und Serial-Parametern (`assets/config/hardware_config.yaml`).                                            |
| **Charuco Board**          | Kalibriermuster (Schach + Aruco), 11×8, DICT_4X4_1000. Verwendung für Kamerakalibrierung.                                          |
| **MJCF**                   | MuJoCo XML Format — Roboter- und Szenenbeschreibung für die Simulation.                                                              |
| **URDF**                   | Unified Robot Description Format — kinematische Beschreibung; aus MJCF abgeleitet.                                                   |
| **Rerun**                  | Visualisierungs- und Debug-Tool (rerun.io); optional vom Daemon angesteuert.                                                         |
| **Dashboard**              | Web-UI unter `/` (Port 8000), HTML/JS/CSS in `daemon/app/dashboard/`.                                                                |
| **Connection Mode**        | `ReachyMini.ConnectionMode` ∈ {`localhost`, `network`, `auto`}.                                                                      |
| **Hyperedge**              | Graph-Theorie-Konstrukt: Kante mit 3+ Knoten. In dieser Spec als „Gruppen-Muster" referenziert.                                      |
| **Knowledge Graph**        | `graphify-out/graph.json` — semantisch-strukturelle Repräsentation des Code-Modells, Grundlage dieser Spec.                          |
