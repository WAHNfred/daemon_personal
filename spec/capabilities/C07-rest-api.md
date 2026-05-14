# C07 — REST-API (FastAPI)

## Beschreibung

Der Daemon exponiert eine FastAPI-Anwendung unter Default-Port 8000. Diese Capability beschreibt das Querschnitts-API-Verhalten: App-Setup, Dependency-Injection, Pagination, Fehlersemantik, OpenAPI-Generation, CORS, Static-Files.

Pro Domäne (apps, motion, state, …) sind die Endpoints in den jeweiligen Capability-Dokumenten verankert. Dieses Dokument ist die *globale* Sicht.

## Quellen

* `daemon/app/main.py` — `create_app`, `run_app`, `Args`.
* `daemon/app/dependencies.py` — `get_daemon`, `get_app_manager`, `get_backend`.
* `daemon/app/models.py` — gemeinsame Pydantic-Modelle (`Matrix4x4Pose`, `XYZRPYPose`, `FullState`, etc.).
* `daemon/app/routers/*` — Router pro Domäne.
* `daemon/app/__init__.py` — App-Setup.
* `daemon/app/bg_job_register.py` — Background-Jobs.
* Graph-Hyperkante "FastAPI daemon assembly".

## Anforderungen

### App-Assembly

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C07-01    | `create_app(args)` MUSS folgende Router einhängen: `apps`, `cache`, `daemon`, `first_wake_up`, `hf_auth`, `kinematics`, `logs`, `motors`, `move`, `state`, `update`, `volume`, `wifi_config` (sofern Plattform unterstützt). |
| REQ-C07-02    | Bei `--no-bluetooth` SOLL `wifi_config`-Router trotzdem registriert werden; Endpoints DÜRFEN 503 zurückgeben, wenn NetworkManager nicht verfügbar. |
| REQ-C07-03    | Statische Dashboard-Assets MÜSSEN unter `/` und `/static/*` ausgeliefert werden.                                                              |
| REQ-C07-04    | OpenAPI-Schema MUSS unter `/openapi.json` (FastAPI Default) verfügbar sein.                                                                  |
| REQ-C07-05    | Swagger-UI bzw. ReDoc MÜSSEN unter `/docs` bzw. `/redoc` erreichbar sein (FastAPI Default).                                                  |

### Dependencies

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C07-10    | `get_daemon`, `get_app_manager`, `get_backend` MÜSSEN als FastAPI-Dependencies registriert sein und Singletons aus dem `Daemon`-Container liefern. |
| REQ-C07-11    | Router MÜSSEN ausschließlich über Dependency-Injection auf Daemon-Subsysteme zugreifen (keine globalen Imports von `Daemon`).               |
| REQ-C07-12    | Eine Dependency MUSS bei nicht-bereitem Daemon (`state != RUNNING`) eine `HTTPException(503)` werfen, sofern sie Backend braucht.            |

### Fehlersemantik

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C07-20    | Pydantic-Validierungsfehler MÜSSEN als HTTP 422 mit FastAPI-Default-Schema zurückgegeben werden.                                             |
| REQ-C07-21    | Domain-spezifische Fehler (z. B. unbekanntes Dataset) MÜSSEN HTTP 404/409 mit `{"detail": "..."}` zurückgeben.                              |
| REQ-C07-22    | Unerwartete Exceptions MÜSSEN als HTTP 500 mit generischer Meldung und Server-seitig vollem Stacktrace im Log auftauchen.                    |
| REQ-C07-23    | Fehler aus Background-Jobs MÜSSEN nicht im REST-Response erscheinen, sondern im Job-Status (`FAILED` + `exit_code`).                        |

### Background Jobs

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C07-30    | `bg_job_register` MUSS thread-safe einen Job mit UUID anlegen und `run_command(cmd, env, cwd, on_line)` ausführen.                          |
| REQ-C07-31    | Job-Logs MÜSSEN ringgepuffert für mind. 1000 Zeilen retainiert werden, sodass nachträgliche Subscriber den letzten Buffer erhalten.          |
| REQ-C07-32    | Job-Subscriber via WebSocket MÜSSEN sich nach Verbindungsaufbau den Backlog + Live-Stream erhalten.                                          |
| REQ-C07-33    | Abgeschlossene Jobs MÜSSEN für ≥ 24 h im Register verbleiben (Status abrufbar), danach KANN GC laufen.                                      |

### CORS & Hosts

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C07-40    | CORS MUSS standardmäßig auf `*` für lokales Netz konfiguriert sein; eine restriktivere Policy KANN per CLI-Flag aktiviert werden.            |
| REQ-C07-41    | Der Daemon MUSS Cookies NICHT verwenden; alle State-Operationen sind explizit per Body/Query.                                                |

### Async/Sync

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C07-50    | Endpoints, die Backend-Methoden aufrufen, MÜSSEN diese in einem Threadpool ausführen (`asyncio.to_thread`), um den Event-Loop nicht zu blocken. |
| REQ-C07-51    | WebSocket-Endpoints MÜSSEN Backpressure beachten und langsame Clients verwerfen, nicht den Daemon throttlen.                                |
| REQ-C07-52    | Statuscode-getriebenes Caching ist NICHT erforderlich; alle Resources sind volatile.                                                          |

### Auth (Light)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C07-60    | Standardmäßig ist kein Auth-Header erforderlich (siehe NFR-09).                                                                              |
| REQ-C07-61    | HF-OAuth-Endpoints MÜSSEN State-Token validieren (CSRF-Schutz).                                                                              |

## Akzeptanzkriterien

* AC-C07-A: `curl http://localhost:8000/openapi.json` liefert ein valides OpenAPI-3-Schema mit allen Routern.
* AC-C07-B: Bei Daemon `STARTING`-State liefern Backend-abhängige Endpoints 503 mit klarer Meldung.
* AC-C07-C: Ein Pydantic-Fehler in `POST /api/move/goto` liefert 422 mit Feldinformation.
* AC-C07-D: WebSocket-Subscriber für einen abgeschlossenen Job erhält den Backlog binnen 1 s.

## Nicht-Ziele

* Keine GraphQL- oder gRPC-Surface.
* Kein API-Gateway/Rate-Limiting auf Daemon-Ebene.

## Risiken

* **R-C07-1**: Blocking-Calls im Event-Loop führen zu Stalls. Mitigation: REQ-C07-50.
* **R-C07-2**: OpenAPI-Schema-Drift zwischen SDK-Stubs und Daemon. Mitigation: CI-Pflicht für Re-Generierung (`docs/generate.md`).
