# C06 — Apps-Management

## Beschreibung

Apps sind nutzerinstallierte Funktions-Bundles, primär gehostet als HuggingFace Spaces mit Tag `reachy-mini-app`. Der Daemon bietet Discovery, Install/Uninstall, Versionsprüfungen, Start/Stop und Logs.

Die zentrale Komponente ist `AppManager`. Sie nutzt das `apps/sources/`-Modul für HF-Listing, Update-Checks, OAuth und venv-Installation.

## Quellen

* `apps/manager.py` — `AppManager`, `RunningApp`, `AppState`.
* `apps/__init__.py` — `AppInfo`, `SourceKind`.
* `apps/app.py` — `ReachyMiniApp` Base-Class für App-Entwickler.
* `apps/assistant.py` — CLI für Developer (`create`, `check`, `publish`, `request_app_addition`).
* `apps/fork_conversation.py` — Sub-CLI für Conversation-App-Forks.
* `apps/sources/hf_space.py` — `list_available_apps`, `list_all_apps`, `install_private_space`.
* `apps/sources/hf_auth.py` — OAuth + Token-Handling (siehe C13).
* `apps/sources/app_update_checker.py` — `check_app_update`, `AppUpdateInfo`, `_extract_hf_info_from_site_packages`.
* `apps/sources/local_common_venv.py` — `install_package`, `create_venv`.
* `daemon/app/routers/apps.py` — REST/WS-Endpoints.
* Graph-Hyperkanten: "App lifecycle (install/list/run)", "Background-job-driven long operations".

## Anforderungen

### Discovery

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C06-01    | `GET /api/apps/store/list` MUSS HF-Spaces mit Tag `reachy-mini-app` (öffentlich) auflisten, inklusive Metadaten (Titel, Description, Tags).  |
| REQ-C06-02    | Bei aktivem HF-Login MUSS `list_available_apps` Privat-Spaces des Users einschließen.                                                        |
| REQ-C06-03    | Ergebnisse SOLLEN gecacht werden (TTL ~5 min) zur Performanceverbesserung.                                                                  |

### Installation

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C06-10    | `POST /api/apps/install` mit `{"id": str}` MUSS einen Background-Job starten und `{"job_id": UUID}` zurückgeben.                              |
| REQ-C06-11    | Installation MUSS folgende Schritte ausführen: HF Space clonen → venv unter `~/.cache/reachy_mini/apps/<id>/venv/` anlegen → `requirements.txt` resp. `pyproject.toml` installieren → `AppInfo` registrieren. |
| REQ-C06-12    | Bei Fehler in einem der Schritte MUSS der Job `FAILED` werden, Teil-Installation MUSS bereinigt werden (kein halb-installierter State).      |
| REQ-C06-13    | `POST /api/apps/install-private` mit `PrivateSpaceInstallRequest` MUSS HF-Auth voraussetzen; ohne Token → 401.                              |
| REQ-C06-14    | `DELETE /api/apps/{id}` MUSS App-Verzeichnis und venv vollständig entfernen.                                                                |

### Updates

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C06-20    | `GET /api/apps/updates` MUSS für jede installierte App `AppUpdateStatus` liefern (latest_revision, installed_revision, available bool).      |
| REQ-C06-21    | `check_app_updates` SOLL Ergebnisse cachen (TTL 5 min, siehe Code-Kommentar).                                                                |
| REQ-C06-22    | `POST /api/apps/{id}/update` MUSS App reinstallieren auf neueste Revision, als Background-Job.                                              |

### Lifecycle

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C06-30    | `POST /api/apps/{id}/start` MUSS einen Subprozess im App-venv spawnen, der die `ReachyMiniApp.main`-Entrypoint ausführt.                     |
| REQ-C06-31    | Nur **eine App** darf zur Zeit `RUNNING` sein; ein neuer Start MUSS vorher stoppen.                                                          |
| REQ-C06-32    | `POST /api/apps/{id}/stop` MUSS dem Subprozess SIGTERM senden; nach 5 s SIGKILL.                                                            |
| REQ-C06-33    | `POST /api/apps/{id}/restart` MUSS atomar stop + start ausführen.                                                                            |
| REQ-C06-34    | `GET /api/apps/current/status` MUSS die aktuell laufende App als `RunningApp` zurückgeben oder `null`.                                       |
| REQ-C06-35    | `WS /api/apps/manager/ws` MUSS Statusänderungen (Start/Stop/Crash) pushen.                                                                   |
| REQ-C06-36    | `WS /api/apps/{id}/logs` MUSS stdout/stderr der laufenden App-Instanz streamen.                                                              |

### App Base Class

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C06-40    | `ReachyMiniApp` MUSS eine Subclass-API bereitstellen: `on_start`, `on_stop`, `run`, optional `on_error`.                                     |
| REQ-C06-41    | Der App-Code MUSS `ReachyMini`-Instanz im `ConnectionMode.auto` erhalten.                                                                    |
| REQ-C06-42    | Apps MÜSSEN den Daemon nicht als Sub-Modul importieren; sie konsumieren nur die SDK-Schicht.                                                |

### Developer-CLI

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C06-50    | `reachy-mini-make-app create <name>` MUSS ein Skelett-Repo erzeugen, inkl. `requirements.txt`, Beispiel-`app.py`, README.                    |
| REQ-C06-51    | `reachy-mini-make-app check` MUSS Manifest, Imports und HF-Konventionen prüfen.                                                              |
| REQ-C06-52    | `reachy-mini-make-app publish` MUSS einen HF Space erstellen oder updaten.                                                                  |
| REQ-C06-53    | `reachy-mini-make-app request-app-addition` SOLL einen PR gegen den App-Katalog-Index öffnen.                                               |
| REQ-C06-54    | `fork_conversation` Sub-CLI MUSS Conversation-App-Forks ermöglichen.                                                                         |

## Akzeptanzkriterien

* AC-C06-A: Install via Dashboard zeigt Live-Logs; nach Erfolg ist die App im List-Endpoint zu sehen.
* AC-C06-B: `start` einer App während eine andere läuft cancelt die alte automatisch.
* AC-C06-C: SIGTERM in einem App-Subprozess führt nach < 5 s zu `STOPPED`.
* AC-C06-D: App-Cache-Reset (`POST /api/cache/reset-apps`) entfernt alle venvs.

## Nicht-Ziele

* Kein Sandboxing der App-Prozesse (z. B. Docker, seccomp) — sie laufen mit Daemon-Rechten.
* Kein Multi-App-Multiplexing.

## Risiken

* **R-C06-1**: Eine App kann den Daemon belasten oder Hardware-Subsysteme exklusiv blockieren. Mitigation: nur eine App gleichzeitig.
* **R-C06-2**: pip-Installation kann auf Wireless mehrere Minuten dauern; UX-Risiko. Mitigation: Background-Job + WS-Logs.
