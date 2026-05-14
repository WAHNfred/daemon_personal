# C08 — Zenoh IO

## Beschreibung

Zenoh ist der primäre Pub/Sub-Kanal zwischen SDK (`ReachyMini`-Client in Apps) und Daemon. Vorteile gegenüber REST: niedrigere Latenz, LAN-Discovery, kein zentraler Broker.

Der Daemon hostet einen Zenoh-Server, der Apps lokale wie remote Zugriffe ermöglicht. Das Topic-Schema lebt in `io/protocol.py`.

## Quellen

* `io/abstract.py` — `AbstractClient`, `AbstractServer` (ABC für IO-Layer).
* `io/zenoh_client.py` — `ZenohClient`, `TaskState`.
* `io/zenoh_server.py` — `ZenohServer`.
* `io/protocol.py` — `TaskRequest`, `GotoTaskRequest`, `PlayMoveTaskRequest`, `TaskProgress`.
* Graph-Hyperkante "Zenoh client/server pair (pub-sub)".

## Anforderungen

### Topology

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C08-01    | `ZenohServer` MUSS beim Daemon-Start mit Default-Konfiguration (LAN-Discovery aktiv) starten.                                                |
| REQ-C08-02    | `ZenohClient` MUSS bei `ConnectionMode.localhost` auf einen Loopback-Endpoint binden, bei `network` LAN-Discovery aktivieren, bei `auto` zuerst Loopback versuchen und auf Network zurückfallen. |
| REQ-C08-03    | Topic-Präfix MUSS `reachy_mini/` (siehe `protocol.py`) sein.                                                                                |

### Publish — State

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C08-10    | Der Server MUSS `reachy_mini/state/head_pose` mit ≥ 30 Hz publishen.                                                                         |
| REQ-C08-11    | Der Server MUSS `reachy_mini/state/body_yaw`, `antenna_joints`, `joint_positions`, `doa` (wenn verfügbar) ebenfalls publishen.               |
| REQ-C08-12    | `reachy_mini/state/full_state` MUSS eine aggregierte Variante mit Timestamp liefern (≤ 50 Hz).                                              |

### Subscribe — Commands

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C08-20    | `reachy_mini/cmd/set_target` MUSS `FullBodyTarget` entgegennehmen und direkt an den Backend weiterreichen (analog zu `POST /api/move/set-target`). |
| REQ-C08-21    | `reachy_mini/motors/mode` MUSS bei Schreibzugriff den Motor-Mode setzen; bei Lese (Get) den aktuellen Mode publishen.                       |

### Task-Pattern

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C08-30    | `reachy_mini/task/request` MUSS `TaskRequest`-Subklassen (`GotoTaskRequest`, `PlayMoveTaskRequest`, …) entgegennehmen.                       |
| REQ-C08-31    | Der Server MUSS für jede Task `TaskProgress` Updates auf `reachy_mini/task/progress/<task_id>` publishen (PENDING → RUNNING → DONE/CANCELED/ERROR). |
| REQ-C08-32    | Tasks MÜSSEN client-disconnect-tolerant sein: ein Disconnect beendet die Task nicht.                                                         |
| REQ-C08-33    | Tasks MÜSSEN cancelable sein über `reachy_mini/task/cancel` (Payload: `task_id`).                                                            |

### Failure-Modi

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C08-40    | Bei Backend-Unavailability MUSS jede neue Task mit `TaskProgress { state=ERROR, message="backend unavailable" }` beantwortet werden.        |
| REQ-C08-41    | Bei laufendem Backend-Crash MUSS der Server alle laufenden Tasks als `ERROR` markieren und neue Tasks erst akzeptieren, sobald Backend wieder `RUNNING`. |
| REQ-C08-42    | `ZenohServer.close()` MUSS Subscribers/Publishers ordentlich freigeben und Threads beenden.                                                  |

### SDK-seitige Client-API

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C08-50    | `ZenohClient` MUSS asynchrone und synchrone Aufrufe unterstützen (`await goto_async(...)` und `goto(...)`).                                  |
| REQ-C08-51    | `ZenohClient.wait_for_connected(timeout)` MUSS die Discovery-Phase überbrücken und bei Timeout `ConnectionError` werfen.                     |
| REQ-C08-52    | `ZenohClient.check_connected_periodically()` MUSS einen Hintergrund-Health-Check fahren und Reconnect anstoßen, wenn der Server kurz weg ist. |
| REQ-C08-53    | `TaskState`-Enum auf Client-Seite MUSS mit dem Server-Enum synchron sein.                                                                    |

## Akzeptanzkriterien

* AC-C08-A: SDK-App auf demselben Host kann `ZenohClient` ohne Konfiguration verwenden (`ConnectionMode.auto` → localhost).
* AC-C08-B: SDK-App auf einem LAN-Host findet den Daemon binnen 5 s über Multicast-Discovery.
* AC-C08-C: Ein Disconnect des SDK-Clients beendet einen laufenden Goto NICHT; ein Reconnect erhält noch den Endstatus.
* AC-C08-D: `set_target`-Latenz p95 < 20 ms auf Lite (NFR-05).

## Nicht-Ziele

* Keine Multi-Tenancy / Topic-Isolation pro App.
* Keine Persistenz von Zenoh-Messages (Zenoh ist transient).

## Risiken

* **R-C08-1**: Multicast in restriktiven Netzen blockiert. Mitigation: `network`-Mode mit expliziten Peer-IPs.
* **R-C08-2**: Topic-Drift zwischen SDK und Daemon. Mitigation: `protocol.py` ist Single Source of Truth; SDK importiert daraus.
