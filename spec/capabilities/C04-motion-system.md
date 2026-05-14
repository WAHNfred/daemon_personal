# C04 — Motion System

## Beschreibung

Das Motion-System orchestriert alle Bewegungen des Roboters: einmalige Zielfahrten (Goto), abgespielte Aufnahmen (RecordedMove), Wake-Up- und Sleep-Sequenzen, sowie ad-hoc Targets via `set_target`. Es sitzt zwischen `Backend` (Hardware-Kontrakt) und `routers/move.py` (REST/WS).

## Quellen

* `motion/move.py` — `Move` ABC, `evaluate`.
* `motion/goto.py` — `GotoMove`, `linear_pose_interpolation`, `time_trajectory`.
* `motion/recorded_move.py` — `RecordedMove`, `RecordedMoves`, `preload_dataset`, `preload_default_datasets`, `DEFAULT_DATASETS`.
* `utils/interpolation.py` — `InterpolationTechnique`, `minimum_jerk`, `distance_between_poses`, `compose_world_offset`.
* `daemon/app/routers/move.py` — REST/WS-Endpoints.
* `reachy_mini.py` — `INIT_HEAD_POSE`, `SLEEP_HEAD_POSE`.
* Graph-Hyperkante "Backend-fronted robot control API surface".

## Anforderungen

### Move-Abstraktion

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C04-01    | `Move` MUSS ein ABC sein mit Methoden `evaluate(t: float) -> FullBodyTarget` und `duration() -> float`.                                       |
| REQ-C04-02    | `evaluate(0)` MUSS den Start-Target liefern; `evaluate(duration())` MUSS den End-Target liefern.                                              |
| REQ-C04-03    | Moves MÜSSEN reentrant sein: dasselbe Move-Objekt mehrfach starten ist erlaubt.                                                              |

### Goto

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C04-10    | `GotoMove` MUSS Start aus dem aktuellen Backend-Zustand übernehmen, Ziel aus dem Request.                                                    |
| REQ-C04-11    | `duration` MUSS positiv sein, sonst HTTP 422.                                                                                                |
| REQ-C04-12    | Interpolation MUSS `InterpolationTechnique` ∈ {`LINEAR`, `MINIMUM_JERK`} unterstützen; Default ist `MINIMUM_JERK`.                          |
| REQ-C04-13    | `evaluate(t)` MUSS Pose, Body-Yaw und Antennen unabhängig voneinander interpolieren, sofern im Target gesetzt.                                |
| REQ-C04-14    | Bei Goto MUSS der Backend `set_target` mit dem evaluierten `FullBodyTarget` pro Tick (`run_control_loop`-Frequenz) erhalten.                  |
| REQ-C04-15    | `POST /api/move/goto` MUSS einen `move_uuid` zurückgeben; Fortschritt via `/api/move/updates` (WebSocket).                                   |
| REQ-C04-16    | Während eines laufenden Goto MUSS ein neues Goto den alten cancelen (`TaskState=CANCELED`) und übernehmen.                                  |

### Wake-Up / Sleep

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C04-20    | `POST /api/move/wake-up` MUSS aus `SLEEP_HEAD_POSE` zur `INIT_HEAD_POSE` interpolieren und parallel den Wake-Up-Sound abspielen.             |
| REQ-C04-21    | `POST /api/move/sleep` MUSS zur `SLEEP_HEAD_POSE` interpolieren und den Sleep-Sound abspielen.                                               |
| REQ-C04-22    | Die Wake-Up-/Sleep-Sounds MÜSSEN aus `src/reachy_mini/assets/*.wav` stammen (`wake_up.wav`, `go_sleep.wav`).                                |
| REQ-C04-23    | Beide MÜSSEN die Motoren vorab in `STIFF`-Mode setzen.                                                                                       |

### Recorded Moves

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C04-30    | `RecordedMoves` MUSS HF-Datasets via `huggingface_hub.snapshot_download` laden und in einem In-Memory-Cache halten.                          |
| REQ-C04-31    | `DEFAULT_DATASETS` MUSS eine Liste von HF-Dataset-Namen sein, die der Daemon beim Startup vorlädt (`preload_default_datasets`).               |
| REQ-C04-32    | `POST /api/move/play-dataset` MUSS Felder `dataset_name` und optional `speed` (Default 1.0) entgegennehmen.                                  |
| REQ-C04-33    | Speed MUSS ∈ [0.1, 5.0] sein; außerhalb → HTTP 422.                                                                                          |
| REQ-C04-34    | Bei unbekanntem Dataset-Name → HTTP 404 mit klarem Fehlertext.                                                                               |
| REQ-C04-35    | `GET /api/move/list-datasets` MUSS Default + zur Laufzeit nachgeladene Datasets auflisten.                                                  |

### Stop & Status

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C04-40    | `POST /api/move/stop` ohne Body MUSS alle laufenden Moves canceln und Motoren in `STIFF` (Holdmodus) belassen.                              |
| REQ-C04-41    | `POST /api/move/stop` mit `{ "move_uuid": ... }` MUSS NUR diesen Move canceln.                                                              |
| REQ-C04-42    | `GET /api/move/running` MUSS die Liste laufender Move-UUIDs zurückgeben.                                                                    |
| REQ-C04-43    | `WS /api/move/updates` MUSS für jeden Statuswechsel ein `TaskProgress`-Frame senden.                                                        |

### Set-Target (Low-Level)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C04-50    | `POST /api/move/set-target` (bzw. `POST /api/state/set-target`) MUSS `FullBodyTarget` annehmen und direkt an den Backend weiterreichen.       |
| REQ-C04-51    | Set-Target MUSS sofort einen laufenden Goto canceln (es ist ein konkurrierender Commander).                                                  |
| REQ-C04-52    | Joint-Bereiche MÜSSEN clampt werden (Safety Limits, siehe NFR-14).                                                                            |

## Akzeptanzkriterien

* AC-C04-A: Goto von INIT → SLEEP mit `duration=2.0` schließt nach ≈ 2 s mit `TaskState=DONE`.
* AC-C04-B: Ein zweites Goto während des ersten cancelt das erste mit klarer Meldung.
* AC-C04-C: `play-dataset` mit gültigem HF-Namen lädt das Dataset (falls nötig) und beginnt Abspielen binnen 5 s nach erstem Zugriff.
* AC-C04-D: `move/stop` während play-dataset bringt Motoren in einen sicheren Halt (NFR-13).

## Nicht-Ziele

* Keine Online-Trajektorienreplanung mit Collision-Avoidance (Placo wäre Voraussetzung, ist aber nicht im Goto-Pfad).
* Keine Force-Control-Modi.

## Risiken

* **R-C04-1**: HF-Dataset-Download bei schlechter Verbindung blockiert den Player. Mitigation: Pre-Load beim Daemon-Start + async fetch.
* **R-C04-2**: `set_target` kann durch parallele Aufrufer in Race-Condition geraten. Mitigation: einziger Commander (Goto/RecordedMove/Set-Target) — letzter gewinnt mit explicit cancellation.
