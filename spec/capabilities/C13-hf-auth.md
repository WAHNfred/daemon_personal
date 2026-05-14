# C13 — HuggingFace Authentication

## Beschreibung

Der Daemon authentifiziert den User gegen HuggingFace via OAuth 2.0 mit PKCE. Tokens werden lokal gespeichert (Keychain bevorzugt) und für: (a) HF Spaces Installation, (b) Token-Status für WebRTC Central Relay, (c) Private-App-Sichtbarkeit verwendet.

## Quellen

* `apps/sources/hf_auth.py` — `OAuthSession`, `create_oauth_session`, `exchange_code_for_token`, `save_hf_token`, `check_token_status`, `cancel_oauth_session`, `_cleanup_expired_sessions`, `notify_token_change`.
* `daemon/app/routers/hf_auth.py` — REST-Endpoints, OAuth-Callback-Page.
* `media/central_signaling_relay.py:update_token` — Token-Sync nach Login.
* Graph-Hyperkante "HuggingFace OAuth PKCE flow", "HuggingFace auth + relay flow".

## Anforderungen

### OAuth-Flow

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C13-01    | `POST /api/hf-auth/oauth/start` (oder `GET`) MUSS eine neue `OAuthSession` mit Code-Verifier erstellen und einen 302-Redirect zur HF-Authorize-URL liefern. |
| REQ-C13-02    | State-Token MUSS kryptographisch zufällig sein und mit der Session korrelieren (CSRF-Schutz).                                                |
| REQ-C13-03    | Code-Verifier MUSS RFC 7636 entsprechen (43–128 Zeichen, URL-safe).                                                                          |
| REQ-C13-04    | `GET /api/hf-auth/oauth/callback?code=...&state=...` MUSS Session-State validieren, Code gegen HF tauschen, Token speichern und eine "Success"-HTML-Seite (`_oauth_result_page`) liefern. |
| REQ-C13-05    | Fehler im Callback (invalid state, expired session, HF-Fehler) MÜSSEN eine "Error"-HTML-Seite mit verständlicher Meldung anzeigen.            |
| REQ-C13-06    | `GET /api/hf-auth/oauth/status` MUSS aktuellen Sessions-Stand liefern (für Dashboard-Polling während des Login-Flows).                       |
| REQ-C13-07    | `POST /api/hf-auth/oauth/cancel` MUSS eine aktive Session abbrechen und Resourcen freigeben.                                                 |
| REQ-C13-08    | Expired Sessions MÜSSEN periodisch durch `_cleanup_expired_sessions` entfernt werden (TTL ≤ 10 min).                                         |

### Token-Storage

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C13-10    | Tokens MÜSSEN über `huggingface_hub` Token-Mechanik (`save_hf_token`) persistiert werden — bevorzugt OS-Keychain, Fallback Filesystem (0600). |
| REQ-C13-11    | `DELETE /api/hf-auth/token` MUSS den Token löschen und `notify_token_change` für CentralSignalingRelay aufrufen.                            |
| REQ-C13-12    | `GET /api/hf-auth/status` MUSS `{ "is_logged_in": bool, "user": str?, "expires": iso? }` liefern.                                            |
| REQ-C13-13    | Token-Validierung MUSS via HF Whoami-Endpoint stattfinden (Caching der Antwort ≤ 5 min).                                                     |

### Konfigurationsabfrage

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C13-20    | `GET /api/hf-auth/is-oauth-configured` MUSS prüfen, ob Client-ID/Redirect-URI im Daemon konfiguriert sind.                                  |
| REQ-C13-21    | Ohne Konfiguration MÜSSEN die OAuth-Start-Endpoints 503 mit klarer Anweisung liefern.                                                       |

### Relay-Notification

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C13-30    | Nach Token-Save / Token-Delete MUSS `notify_token_change(token: str?)` den CentralSignalingRelay informieren, der seine Connection re-established. |
| REQ-C13-31    | `GET /api/hf-auth/relay-status` MUSS den aktuellen Relay-Verbindungsstatus liefern.                                                          |

### Sicherheit

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C13-40    | Tokens DÜRFEN NIEMALS in Logs, Job-Logs oder Status-Endpoints im Klartext erscheinen (Redaction).                                            |
| REQ-C13-41    | Redirect-URI MUSS auf Daemon-Host begrenzt sein (`http://localhost:8000/api/hf-auth/oauth/callback` oder Hotspot-IP).                        |
| REQ-C13-42    | PKCE-Verifier MUSS in-Memory bleiben, bis er gegen Code getauscht oder Session expired ist.                                                  |

## Akzeptanzkriterien

* AC-C13-A: Login-Flow vom Dashboard ist in ≤ 30 s abschließbar (User-Click → Token gespeichert).
* AC-C13-B: Token-Delete sauber: `is_logged_in=false`, Relay-Status `disconnected`.
* AC-C13-C: Manipulierter State im Callback → Error-Page mit Fehlermeldung.
* AC-C13-D: Token erscheint nirgends in Logs (auto-Test via Pattern-Scan).

## Nicht-Ziele

* Keine Multi-User-Konten auf einem Daemon.
* Keine SSO-Integrationen außerhalb HF.

## Risiken

* **R-C13-1**: HF OAuth-Endpoints / Scopes ändern sich. Mitigation: Konfigurierbare Scopes, Version-Header.
* **R-C13-2**: Keychain-Library nicht installierbar auf Bare-Pi. Mitigation: Filesystem-Fallback.
