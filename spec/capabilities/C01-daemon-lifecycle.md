# C01 — Daemon Lifecycle

## Beschreibung

Der Daemon ist der zentrale Backend-Prozess `reachy-mini-daemon`. Diese Capability beschreibt seinen Lifecycle: Bootstrap, Subsystem-Initialisierung, Watchdog, kontrollierter Shutdown, GPIO-getriebenes Power-off und Restart-Workflow.

## Akteure & Stakeholder

* **Operator** (Endnutzer / Field-Tech) startet/stoppt/restartet den Daemon via systemd, Dashboard oder BLE-Reset.
* **App-Entwickler** verlässt sich auf die Verfügbarkeit der API ab `state=RUNNING`.
* **Watchdog/systemd** beobachtet den Prozess.

## Quellen

* `daemon/daemon.py` — `Daemon`, `DaemonState`, `DaemonStatus`.
* `daemon/app/main.py` — `create_app`, `run_app`, `Args` (CLI).
* `daemon/app/routers/daemon.py` — `start_daemon`, `stop_daemon`, `restart_daemon`, `get_daemon_status`.
* `daemon/app/services/gpio_shutdown/` — `shutdown_monitor`.
* Graph-Hyperkante "FastAPI daemon assembly".

## Anforderungen

### Bootstrap

| ID            | Anforderung                                                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| REQ-C01-01    | Der Daemon MUSS beim Start die FastAPI-App über `create_app(args)` zusammenbauen und Uvicorn binden.                                                          |
| REQ-C01-02    | Die CLI MUSS mindestens die Flags `--sim`, `--host`, `--port`, `--no-bluetooth`, `--no-media`, `--log-level` unterstützen.                                  |
| REQ-C01-03    | Bei `--sim` MUSS der MuJoCo-Backend gewählt werden, sonst der Real-Backend; bei fehlenden Mujoco-Imports MUSS auf `MujocoMockupBackend` zurückgefallen werden.|
| REQ-C01-04    | Der Daemon MUSS folgende Subsysteme in dieser Reihenfolge initialisieren: Backend → MediaManager → Kinematics → Zenoh Server → AppManager → BLE (wenn aktiv).|
| REQ-C01-05    | Schlägt die Initialisierung eines optionalen Subsystems (z. B. BLE) fehl, MUSS der Daemon trotzdem `RUNNING` erreichen und den Fehler im Status reporten.    |
| REQ-C01-06    | Schlägt die Backend-Initialisierung fehl, MUSS der Daemon `FAILED` melden und Subsysteme sauber schließen.                                                   |
| REQ-C01-07    | Der Daemon SOLL beim Bootstrap die `First Wake-Up`-Flag prüfen und bei Erst-Start in den Wake-Up-Wizard-Modus übergehen.                                     |

### Lifecycle-Endpoints

| ID            | Anforderung                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C01-10    | `GET /api/daemon/status` MUSS `DaemonStatus` liefern.                                                                             |
| REQ-C01-11    | `POST /api/daemon/start` MUSS den Daemon (falls in `STOPPED`/`FAILED`) wieder starten; ist er bereits `RUNNING`, antwortet 409.   |
| REQ-C01-12    | `POST /api/daemon/stop` MUSS einen kontrollierten Shutdown auslösen; optionaler Body `{ "to_sleep": bool }` löst Sleep-Bewegung vorher aus. |
| REQ-C01-13    | `POST /api/daemon/restart` MUSS Stop+Start als Hintergrund-Job ausführen.                                                         |
| REQ-C01-14    | `restart` MUSS einen Job-Identifier zurückgeben und seine Logs via WebSocket streambar machen.                                    |

### Watchdog

| ID            | Anforderung                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C01-20    | Auf Wireless MUSS der Daemon unter systemd mit `Restart=on-failure` laufen; bei mehrfachen Crashs gilt systemd-Backoff.            |
| REQ-C01-21    | Der Daemon MUSS SIGTERM in maximal 5 s in eine geordnete Shutdown-Sequenz übersetzen.                                              |
| REQ-C01-22    | Bei SIGKILL ist Datenverlust für laufende Jobs erlaubt; Persistente Daten (HF-Token, App-venvs) DÜRFEN NICHT beschädigt werden.   |

### Shutdown

| ID            | Anforderung                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C01-30    | Der Daemon MUSS Motoren auf `LIMP` setzen, sofern nicht explizit anderer Modus angefragt.                                          |
| REQ-C01-31    | Der Daemon MUSS Apps stoppen, BLE-Service freigeben, Zenoh-Server schließen und MediaManager cleanen, bevor er den Prozess beendet. |
| REQ-C01-32    | Eine Shutdown-Sequenz DARF nicht länger als 10 s dauern; nach Ablauf wird der Prozess hart beendet.                               |

### GPIO Shutdown

| ID            | Anforderung                                                                                                                                       |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C01-40    | Der `shutdown_monitor` MUSS GPIO24 auf Wireless überwachen (`pull-up`, falling edge).                                                              |
| REQ-C01-41    | Ein Press > 2 s MUSS einen System-Shutdown auslösen (über `systemctl poweroff` oder `shutdown -h now`).                                            |
| REQ-C01-42    | Ein Press < 2 s SOLL den Daemon-Sleep-Mode auslösen (Wake-Up-Inverse).                                                                            |
| REQ-C01-43    | Die Shutdown-Sequenz MUSS dem REQ-C01-30/31 entsprechen.                                                                                          |

### First Wake-Up

| ID            | Anforderung                                                                                                                                       |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C01-50    | `GET /api/first-wake-up/status` MUSS `{"done": bool}` liefern (Quelle: Filesystem-Flag).                                                          |
| REQ-C01-51    | `POST /api/first-wake-up/status` MUSS den Flag setzen und persistieren.                                                                            |
| REQ-C01-52    | Beim Erst-Start (Flag fehlt) SOLL der Daemon in den Hotspot-Mode wechseln (siehe C10) und Onboarding via BLE/Dashboard ermöglichen.               |

## Akzeptanzkriterien

* AC-C01-A: `systemctl start reachy-mini-daemon.service` führt auf Wireless innerhalb von 30 s zu `state=RUNNING` (NFR-28).
* AC-C01-B: `POST /api/daemon/restart` liefert binnen 1 s einen Job-Identifier und schließt nach < 30 s `DONE`.
* AC-C01-C: Drücken von GPIO24 für 3 s führt zu Stromaus innerhalb 10 s.
* AC-C01-D: Failed Bluetooth-Init verhindert den Daemon-Start NICHT.

## Nicht-Ziele

* Kein Cluster-/Multi-Node-Lifecycle.
* Kein Hot-Reload des Python-Codes; Updates erfolgen via C11.

## Risiken

* **R-C01-1**: systemd-Restart-Schleife maskiert Hardware-Fehler. Mitigation: Status-Endpoint liefert klare `last_error`.
* **R-C01-2**: SIGTERM-Handling im Backend-Subprozess kann blockieren. Mitigation: harter Timeout (REQ-C01-32).
