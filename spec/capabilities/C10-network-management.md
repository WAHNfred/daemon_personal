# C10 — Network-Management (WiFi, Hotspot)

## Beschreibung

Auf der Wireless-Variante steuert der Daemon über NetworkManager (D-Bus / `nmcli`) den WiFi-Stack: STA-Modus (verbunden mit AP), Hotspot-Modus (Roboter als AP für Onboarding) und Forget-Flows. Wird auch über BLE (siehe C09) und Dashboard (C14) verwendet.

## Quellen

* `daemon/app/routers/wifi_config.py` — 55 Knoten, vollständige WiFi-Routing-Surface.
* `daemon/app/services/bluetooth/bluetooth_service.py:get_network_status`, `get_hotspot_ip`.
* Graph-Knoten u. a.: `WifiMode`, `WifiStatus`, `setup_hotspot`, `connect_to_wifi_network`, `scan_wifi`, `forget_wifi_network`, `forget_all_wifi_networks`, `ensure_wifi_on_startup`, `check_if_connection_active`.

## Anforderungen

### Statusabfrage

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C10-01    | `GET /api/wifi/status` MUSS `WifiStatus` mit Feldern `mode`, `ssid`, `ip_address`, `signal_strength`, `last_error` liefern.                  |
| REQ-C10-02    | `GET /api/wifi/last-error` MUSS den letzten Connection-Error liefern; `POST /api/wifi/reset-last-error` MUSS ihn löschen.                    |
| REQ-C10-03    | `GET /api/wifi/connections` MUSS bekannte (gespeicherte) Verbindungen auflisten.                                                            |
| REQ-C10-04    | `GET /api/wifi/current-mode` MUSS `WifiMode` (STATION/HOTSPOT/OFFLINE) liefern.                                                              |

### Scanning

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C10-10    | `GET /api/wifi/scan` MUSS einen passiven NetworkManager-Scan triggern und Ergebnisse zurückliefern (BSSID, SSID, Signal, Security).         |
| REQ-C10-11    | `GET /api/wifi/scan/available` MUSS einen frischen Active-Scan triggern (langsamer, präziser).                                              |
| REQ-C10-12    | Scan-Ergebnisse MÜSSEN nach Signalstärke sortiert sein.                                                                                      |

### Connect / Forget

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C10-20    | `POST /api/wifi/connect` mit `{"ssid": str, "password": str?}` MUSS eine NetworkManager-Connection erstellen oder updaten und sie aktivieren. |
| REQ-C10-21    | Während Connect-Versuch MUSS `last_error` zurückgesetzt werden; fehlschlagende Verbindungen aktualisieren `last_error`.                       |
| REQ-C10-22    | Wechsel von Hotspot → STA MUSS nahtlos funktionieren (Hotspot wird automatisch deaktiviert).                                                |
| REQ-C10-23    | `POST /api/wifi/forget/{ssid}` MUSS die Verbindung aus NetworkManager löschen.                                                              |
| REQ-C10-24    | `POST /api/wifi/forget-all` MUSS ALLE gespeicherten Verbindungen außer Hotspot löschen.                                                     |

### Hotspot

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C10-30    | `POST /api/wifi/hotspot/setup` MUSS einen Hotspot mit SSID `reachy-mini-ap` (oder konfiguriertem Namen) starten.                            |
| REQ-C10-31    | Hotspot-Channel MUSS auf 2.4 GHz konfiguriert sein (für maximale Kompatibilität mit alten Phones).                                          |
| REQ-C10-32    | Hotspot-Passwort SOLL aus einem dokumentierten Default oder einem persistenten Pi-Specific-Seed abgeleitet sein.                            |
| REQ-C10-33    | Während Hotspot AKTIV ist, sollte der Daemon weiter erreichbar sein über `192.168.x.1` (NetworkManager-Default).                            |

### Startup-Logic

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C10-40    | `ensure_wifi_on_startup` MUSS beim Daemon-Bootstrap eine bekannte Verbindung versuchen; bei Fehlschlag nach 60 s MUSS Hotspot aktiviert werden. |
| REQ-C10-41    | Nach erfolgreicher STA-Verbindung MUSS der `First Wake-Up`-Flag im Setup-Wizard prüfbar gesetzt werden können (nicht automatisch).          |

### Plattform-Restriktion

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C10-50    | Auf Lite-Plattformen MÜSSEN WiFi-Endpoints 501 Not Implemented zurückgeben.                                                                  |
| REQ-C10-51    | Der Daemon DARF NetworkManager nur dann ansteuern, wenn die D-Bus-Schnittstelle `org.freedesktop.NetworkManager` verfügbar ist.             |

## Akzeptanzkriterien

* AC-C10-A: Nach `POST /api/wifi/connect` ist `WifiStatus.mode=STATION` mit der angegebenen SSID innerhalb 30 s sichtbar.
* AC-C10-B: `POST /api/wifi/hotspot/setup` ist innerhalb 10 s ausgeführt; SSID `reachy-mini-ap` ist scanbar.
* AC-C10-C: `forget-all` entfernt alle SSIDs außer aktivem Hotspot.
* AC-C10-D: Bei NetworkManager-Service-Stop liefern Endpoints klar 503.

## Nicht-Ziele

* Keine WPA-Enterprise-/802.1x-Konfiguration via GUI (per CLI/SSH möglich).
* Kein Mesh.
* Kein VPN-Setup.

## Risiken

* **R-C10-1**: NetworkManager-Versionen mit unterschiedlichen Verhalten bei Hotspot-Setup. Mitigation: Tests auf Pi OS Bookworm + Bullseye.
* **R-C10-2**: Verlorene STA-Verbindung im Hotspot-Setup-Versuch macht Roboter unsichtbar. Mitigation: Hotspot-Fallback nach Timeout (REQ-C10-40).
