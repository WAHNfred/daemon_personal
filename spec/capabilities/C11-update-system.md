# C11 — Update-System (Wireless)

## Beschreibung

Auf der Wireless-Variante kann der Daemon sich selbst updaten: aus PyPI, aus einem Git-Branch/Tag oder im Editable-Mode. Lange Operationen laufen als Background-Jobs mit Live-Log-Stream. Beim Start prüft der Daemon, dass die Update-Voraussetzungen erfüllt sind (venvs konsistent, dialout-Group, etc.).

## Quellen

* `utils/wireless_version/update.py` — `update_reachy_mini`, `call_logger_wrapper`.
* `utils/wireless_version/update_available.py` — `available`, `get_local_version`.
* `utils/wireless_version/startup_check.py` — `check_and_fix_restore_venv`, `check_and_fix_venvs_ownership`, `check_and_sync_apps_venv_sdk`.
* `utils/wireless_version/utils.py` — Helper.
* `daemon/app/routers/update.py` — REST/WS-Endpoints.
* Graph-Hyperkante "Wireless version update lifecycle (check available -> update -> startup check)".

## Anforderungen

### Source-Kinds

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C11-01    | Der Daemon MUSS drei Install-Sources unterscheiden: `pypi`, `git`, `editable`. Erkennung via `install_source()`.                            |
| REQ-C11-02    | `GET /api/update/source` MUSS aktuelle Source und ggf. Git-Ref zurückgeben.                                                                  |
| REQ-C11-03    | `GET /api/update/available` MUSS `{"available": bool, "latest": str?}` zurückgeben (auf Basis von PyPI- oder GitHub-API-Aufruf).            |

### Update-Start

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C11-10    | `POST /api/update/start` MUSS einen Background-Job starten, der die neueste Version installiert.                                            |
| REQ-C11-11    | `POST /api/update/start-from-ref` mit `{"ref": str}` MUSS `validate_ref(ref)` aufrufen und dann installieren.                               |
| REQ-C11-12    | `validate_ref` MUSS prüfen, dass der Ref im GitHub-Remote existiert (`git ls-remote` oder API); bei Fehler 400.                              |
| REQ-C11-13    | Update-Job MUSS `pip install` im Daemon-venv ausführen; Output MUSS Zeilenweise an den WS-Stream gehen.                                     |
| REQ-C11-14    | Bei erfolgreicher Installation MUSS der Daemon den Restart-Workflow (siehe C01) triggern.                                                    |
| REQ-C11-15    | `GET /api/update/jobs/{job_id}/info` MUSS aktuelle Job-Info zurückgeben (Phase: clone/install/restart).                                       |
| REQ-C11-16    | `WS /api/update/jobs/{job_id}/logs` MUSS Logs streamen.                                                                                       |

### Atomicity / Rollback

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C11-20    | Fehlschlagende Installation DARF den aktiven Daemon NICHT runterreißen. Der laufende Daemon-Prozess MUSS bis zum geordneten Restart weiterlaufen. |
| REQ-C11-21    | Bei fehlgeschlagenem Update MUSS der Job `FAILED` reporten mit klarer Fehlermeldung.                                                         |
| REQ-C11-22    | Rollback auf vorherige Version SOLL via `POST /api/update/start-from-ref` mit zuvor laufender Ref möglich sein.                              |

### Startup-Checks

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C11-30    | `check_and_fix_restore_venv` MUSS beim Daemon-Bootstrap prüfen, ob das Daemon-venv intakt ist; bei Schaden Recovery.                         |
| REQ-C11-31    | `check_and_fix_venvs_ownership` MUSS Ownership der venvs auf den Daemon-User korrigieren (sonst `pip install` schlägt fehl).                |
| REQ-C11-32    | `check_and_sync_apps_venv_sdk` MUSS SDK-Version in App-venvs gegen die Daemon-Version syncen.                                                |
| REQ-C11-33    | Startup-Checks MÜSSEN den Daemon-Start NICHT blocken; sie laufen asynchron und reporten in den Logs.                                        |

### Plattform-Restriktion

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C11-40    | Auf Lite-Plattformen MÜSSEN Update-Endpoints 501 zurückgeben (NFR-21).                                                                       |
| REQ-C11-41    | Im Editable-Mode (`pip install -e .`) MUSS `available()` `false` zurückgeben (kein Auto-Update sinnvoll).                                   |

## Akzeptanzkriterien

* AC-C11-A: `POST /api/update/start` mit verfügbarer neuer PyPI-Version führt in < 5 min zu einem laufenden Daemon mit neuer Version.
* AC-C11-B: Ungültiger Git-Ref liefert 400 mit klarer Meldung.
* AC-C11-C: Failed Update lässt den alten Daemon-Prozess intakt.
* AC-C11-D: SDK-Version in App-venvs entspricht nach Restart der Daemon-Version (verify per `pip show`).

## Nicht-Ziele

* Kein Delta-Update (nur Full-Reinstall).
* Kein Multi-User-Setup.

## Risiken

* **R-C11-1**: pip-Install fehlt eine native Dep (z. B. system-`apt`-Package). Mitigation: Klarer Fehler im Log + Doku.
* **R-C11-2**: Verlorener Netzwerkzugriff während Update. Mitigation: Job-Status FAILED + Status sichtbar.
* **R-C11-3**: Update-Workflow muss venv-Konsistenz zwischen Daemon und Apps wahren. Mitigation: REQ-C11-32.
