# C03 — Kinematik (FK/IK)

## Beschreibung

Reachy Mini besitzt eine **Stewart-Plattform** (6 parallele Aktuatoren) plus Body-Yaw plus zwei Antennen. Die Kinematik-Schicht stellt für die Stewart-Plattform Vorwärts- (FK) und Inversefunktionen (IK) bereit, in drei austauschbaren Engines.

Die `AnyKinematics`-Auswahl wird beim Daemon-Start vorgenommen; Apps können ihre bevorzugte Engine nicht zur Laufzeit umschalten — Engines sind globale Singletons.

## Quellen

* `kinematics/__init__.py` — `AnyKinematics`, Mockup-Fallbacks.
* `kinematics/analytical_kinematics.py` — `AnalyticalKinematics` (Rust-binding via `ReachyMiniRustKinematics`).
* `kinematics/nn_kinematics.py` — `NNKinematics` (ONNX-basiert).
* `kinematics/placo_kinematics.py` — `PlacoKinematics` (Optimierungsbasiert, Closed-loop).
* `utils/parse_urdf_for_kinematics.py` — URDF-Parser.
* `daemon/app/routers/kinematics.py` — REST-Endpoints.
* Graph-Hyperkante "Kinematics implementations (IK/FK)".

## Implementations-Tradeoffs

| Engine        | Pros                                                         | Cons                                                                |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------------- |
| Analytical    | Sehr schnell, kein Solver-Setup, deterministisch.            | Closed-form für genau diese Stewart; keine Constraints.             |
| NN            | Sehr schnell, glatte Lösungen.                               | Approximation, Trainingsdaten-abhängig, kein Self-Collision-Check.  |
| Placo         | Berücksichtigt Closed-Loop-Constraints, Collisions, Jacobian, Gravity-Compensation. | Langsamer; benötigt `placo`-Lib.                  |

## Anforderungen

### Allgemein

| ID            | Anforderung                                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| REQ-C03-01    | Jede Engine MUSS mindestens `ik(target_pose) -> joints` und `fk(joints) -> pose` exponieren.                                                          |
| REQ-C03-02    | `ik` MUSS ein Ergebnis innerhalb von ≤ 5 ms (Analytical / NN) bzw. ≤ 50 ms (Placo) auf Lite-Hardware liefern.                                          |
| REQ-C03-03    | Fehlt die zugehörige Library (`onnxruntime` für NN, `placo` für Placo), MUSS die zugehörige Mockup-Klasse (`MockupNNKinematics`, `MockupPlacoKinematics`) aktiv sein und beim Instanzieren `ImportError` werfen. |
| REQ-C03-04    | Engines MÜSSEN Pose-Targets außerhalb des Workspace mit einer typed Exception `OutOfWorkspaceError` ablehnen.                                          |
| REQ-C03-05    | Body-Yaw und Antennen sind NICHT Teil dieser Kinematik-Schicht; sie werden direkt im Backend gesteuert.                                                |

### Analytical Kinematics

| ID            | Anforderung                                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| REQ-C03-10    | `AnalyticalKinematics` MUSS das Rust-Crate `ReachyMiniRustKinematics` verwenden.                                                                       |
| REQ-C03-11    | `set_automatic_body_yaw(bool)` MUSS den Auto-Yaw-Mode aktivieren/deaktivieren; im Auto-Mode wird Body-Yaw passend zur Kopf-Zielpose interpoliert.       |
| REQ-C03-12    | Die `SLEEP_HEAD_POSE`-Konstante MUSS in jeder Engine zu derselben Joint-Konfiguration auflösen (Cross-Engine-Konsistenz).                              |

### NN Kinematics

| ID            | Anforderung                                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| REQ-C03-20    | `NNKinematics` MUSS ONNX-Modelle für FK und IK aus dem Paket bzw. einer konfigurierten Datei laden.                                                    |
| REQ-C03-21    | `OnnxInfer.infer` MUSS thread-safe sein; bei parallelem Aufruf MUSS die InferenceSession seriellisiert oder kopiert werden.                            |
| REQ-C03-22    | Nicht-finite Eingaben MÜSSEN abgelehnt werden (Validierung).                                                                                            |

### Placo Kinematics

| ID            | Anforderung                                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| REQ-C03-30    | `PlacoKinematics` MUSS aus der URDF-Datei initialisieren und `KinematicsSolver` + `RobotWrapper` konfigurieren.                                       |
| REQ-C03-31    | `compute_collision()` MUSS Self-Collisions detektieren und liefert eine Liste betroffener Links.                                                       |
| REQ-C03-32    | `compute_gravity_torque()` MUSS für eine gegebene Pose die Gegen-Drehmomente liefern (zur Gravity-Comp-Steuerung).                                     |
| REQ-C03-33    | `_closed_loop_constraints_valid()` MUSS für die Stewart-Plattform die geschlossenen kinematischen Schleifen prüfen.                                    |
| REQ-C03-34    | Das Collision-Model MUSS via `config_collision_model()` konfigurierbar sein (Auswahl der zu prüfenden Geometrien).                                     |

### REST-Surface (vereinfacht)

| ID            | Anforderung                                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| REQ-C03-40    | `GET /api/kinematics/info` MUSS aktuelle Engine und Pfad zur URDF zurückliefern.                                                                       |
| REQ-C03-41    | `GET /api/kinematics/urdf` MUSS das URDF-XML ausliefern (Content-Type `text/xml`).                                                                     |
| REQ-C03-42    | `GET /api/kinematics/stl/{name}` MUSS das angeforderte STL-Asset ausliefern; nicht-vorhandene Namen liefern 404.                                       |

## Akzeptanzkriterien

* AC-C03-A: Für eine in allen Engines unterstützte Pose stimmen die `ik`-Ergebnisse innerhalb 1° pro Joint überein.
* AC-C03-B: Nicht-vorhandenes ONNX-Modell fällt sauber in `MockupNNKinematics` zurück; der Daemon läuft weiter mit aktiver Engine = Analytical.
* AC-C03-C: `compute_collision` erkennt eine Self-Collision-Pose, die in der MJCF-Simulation visuell verifizierbar ist.

## Nicht-Ziele

* Keine dynamische Trajektorienoptimierung (Trajectory Planning). Goto-Interpolation lebt in C04.
* Kein Multi-Limb-IK (Reachy Mini hat keine Arme).

## Risiken

* **R-C03-1**: Engines liefern leicht unterschiedliche Lösungen; Apps die direkt FK/IK aufrufen können inkonsistent wirken. Mitigation: Engine-Selection bewusst exponiert; Default für SDK.
* **R-C03-2**: `placo` ist optional, kann fehlen oder veraltet sein. Mitigation: Mockup-Fallback + klares Fehlerverhalten.
