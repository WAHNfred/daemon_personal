# C14 — Web-Dashboard

## Beschreibung

Der Daemon liefert unter `/` ein server-side gerendertes Dashboard mit dem Daemon-eigenen Webserver. Es verwendet Jinja2-Templates und Vanilla-JS pro Section, dazu Tailwind-CSS (vorgebaut). Es ist die primäre Endbenutzer-UI für Setup, Apps, Updates, Logs und Diagnose.

## Quellen

* `daemon/app/dashboard/templates/` — `base.html`, `index.html`, `logs.html`, `settings.html`, `sections/*.html`.
* `daemon/app/dashboard/static/js/` — pro Section ein JS-File (`apps.js`, `appstore.js`, `daemon.js`, `health_check.js`, `hf_auth.js`, `logs.js`, `move_player.js`, `notification.js`, `update.js`, `volume_control.js`, `wifi.js`).
* `daemon/app/dashboard/static/js/3rdparty/gstwebrtc-api-2.0.0.min.js` — WebRTC-API-Lib.
* `daemon/app/dashboard/tailwindcss/` — Build-Setup.
* Graph-Hyperkante "Dashboard UI section structure", "Settings page section group".

## Sections

| Section            | Template                       | JS                      | Funktion                                                        |
| ------------------ | ------------------------------ | ----------------------- | --------------------------------------------------------------- |
| Home / Daemon      | `sections/daemon.html`         | `daemon.js`             | Daemon-Status, Restart-Button.                                  |
| Apps               | `sections/apps.html`           | `apps.js`               | Installierte Apps Liste, Start/Stop/Remove.                     |
| App Store          | `sections/appstore.html`       | `appstore.js`           | HF-Spaces-Browse, Install-Button.                               |
| Move Player        | `sections/move_player.html`    | `move_player.js`        | Manueller Goto, Recorded-Move-Playback.                         |
| WiFi               | `sections/wifi.html`           | `wifi.js`               | Scan, Connect, Hotspot, Forget.                                 |
| Update             | `sections/update.html`         | `update.js`             | Update-Status, Start-Button, Log-Stream.                        |
| Cache              | `sections/cache.html`          | —                       | HF-Cache, App-venv-Reset.                                       |
| Notification       | `sections/notification.html`   | `notification.js`       | UI für Notification-Banner.                                     |
| Logs               | `logs.html`                    | `logs.js`               | journalctl-Live-Stream.                                         |
| Settings           | `settings.html`                | —                       | Top-level für Update/WiFi/Cache.                                |

## Anforderungen

### Routing & Templates

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C14-01    | `GET /` MUSS `index.html` rendern (Home-Section).                                                                                            |
| REQ-C14-02    | `GET /logs` MUSS `logs.html` rendern.                                                                                                        |
| REQ-C14-03    | `GET /settings` MUSS `settings.html` rendern.                                                                                                |
| REQ-C14-04    | Templates MÜSSEN über `base.html` einheitliches Layout, Navigation und Status-Banner erhalten.                                              |
| REQ-C14-05    | Eine **Deprecation-Notice** SOLL im Dashboard angezeigt werden, die Nutzer auf die "Reachy Mini Control"-Desktop-App hinweist (siehe Graph-Knoten `Dashboard web version deprecation banner`). |

### Live-Updates

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C14-10    | Daemon-Status SOLL via Polling alle 1–5 s oder via WS-Channel im Banner aktualisiert werden.                                                |
| REQ-C14-11    | App-Lifecycle-Events SOLLEN das Apps-Pane via `WS /api/apps/manager/ws` automatisch refreshen.                                              |
| REQ-C14-12    | Logs MÜSSEN als Live-Stream (`WS /api/logs/journal`) angezeigt werden.                                                                       |
| REQ-C14-13    | Update-Logs MÜSSEN während eines Update-Jobs live in der Update-Section angezeigt werden.                                                   |

### WebRTC (optional Audio/Video Preview)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C14-20    | Move Player KANN eine Live-Kamera-Vorschau über `gstwebrtc-api` einbetten.                                                                  |
| REQ-C14-21    | Browser MUSS die WebRTC-Verbindung über lokale Signaling oder Central-Relay aufbauen können (siehe C05).                                    |

### HF-Auth UI

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C14-30    | App Store MUSS Login-Button zeigen, wenn nicht eingeloggt.                                                                                  |
| REQ-C14-31    | Während OAuth-Flow SOLL Polling auf `/api/hf-auth/oauth/status` den UI-Status anzeigen.                                                     |
| REQ-C14-32    | Nach Logout MUSS App Store den ungated Default-Feed zeigen (Public-Spaces).                                                                 |

### Notifications

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C14-40    | Globale Notifications (z. B. "Update available", "WiFi disconnected") SOLLEN via `notification.js` als toast-artige Elemente angezeigt werden.|
| REQ-C14-41    | Update-Available-Notification MUSS auf `GET /api/update/available` basieren (Polling alle 60 min).                                          |

### Accessibility & UX

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C14-50    | Tailwind-Klassen MÜSSEN durchgängig verwendet werden; keine Inline-Styles.                                                                  |
| REQ-C14-51    | Texte SOLLEN englisch sein (siehe NFR-22).                                                                                                  |
| REQ-C14-52    | Buttons mit destruktiven Aktionen (Remove App, Forget WiFi, Reset Apps) MÜSSEN eine Bestätigungsdialog-Frage haben.                          |

## Akzeptanzkriterien

* AC-C14-A: Nach Frischstart und `GET /` rendert das Dashboard < 500 ms (lokal).
* AC-C14-B: App-Install-Job zeigt Logs in der Apps-Section live.
* AC-C14-C: WiFi-Connect-Form führt zu beobachtbarem Status-Update binnen 30 s.
* AC-C14-D: Update-Section zeigt während des Updates den laufenden Job mit Logs.

## Nicht-Ziele

* Kein Single-Page-App Framework (React/Vue) — Vanilla JS reicht.
* Keine i18n.
* Keine Mobile-First-Optimierung; Tablet/Desktop reicht.

## Risiken

* **R-C14-1**: WebSocket-Streams kollidieren mit Browser-Connection-Limits. Mitigation: nicht mehr als 4 parallele Streams pro Tab.
* **R-C14-2**: Tailwind-Rebuilds erfordern Node.js. Mitigation: Pre-built CSS in den static assets.
