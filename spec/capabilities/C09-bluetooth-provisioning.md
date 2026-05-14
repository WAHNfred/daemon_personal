# C09 — Bluetooth Provisioning (nur Wireless)

## Beschreibung

Auf der Wireless-Variante exponiert der Daemon einen **BLE GATT Server**, mit dem Smartphones initial WiFi konfigurieren, HF-Token setzen, Roboter-Status abfragen und Reset-Befehle senden können. Implementation läuft als D-Bus-Client gegen `BlueZ`.

## Quellen

* `daemon/app/services/bluetooth/bluetooth_service.py` — 144-Knoten-Subgraph mit Application/Advertisement/Services/Characteristics, Pairing-Agent.
* Graph-Knoten: `BluetoothCommandService`, `CommandCharacteristic`, `DeviceInfoService`, `Application`, `Advertisement`, `NoInputAgent`.

## GATT-Struktur

```
Application (root)
 ├── Advertisement       (Hotspot-Discovery)
 ├── NoInputAgent        (Pairing-Agent für headless Reachy)
 ├── DeviceInfoService   (SIG 0x180A)
 │     ├── Manufacturer Name (read)
 │     ├── Model Number      (read)
 │     ├── Firmware Revision (read)
 │     └── (DynamicCharacteristic for status fields)
 ├── ReachyStatusService  (Custom UUID)
 │     ├── IP Address       (read/notify)
 │     ├── WifiMode         (read/notify)
 │     ├── DaemonState      (read/notify)
 │     └── BatteryLevel     (read/notify)  (sofern verfügbar)
 ├── NetworkConfigService  (Custom UUID)
 │     ├── ScanCharacteristic    (write, returns scan results via notify)
 │     ├── ConnectCharacteristic (write {ssid,password})
 │     ├── HotspotCharacteristic (write to toggle)
 │     └── StatusCharacteristic  (read)
 └── BluetoothCommandService (Custom UUID)
       └── CommandCharacteristic (write)
             - CMD_HOTSPOT
             - CMD_SOFTWARE_RESET
             - CMD_FORGET_WIFI
             - CMD_RESET_HF_TOKEN
             - ... weitere
```

## Anforderungen

### Service-Lifecycle

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C09-01    | `BluetoothCommandService` MUSS beim Daemon-Start gestartet werden, sofern Plattform = Wireless und `--no-bluetooth` nicht gesetzt.            |
| REQ-C09-02    | Der Service MUSS einen BlueZ-Adapter finden (`_find_adapter`) und Advertisements aktivieren.                                                |
| REQ-C09-03    | Bei Adapter-Disconnect (USB-Pull oder rfkill) MUSS der Daemon einen geeigneten `last_error` reporten und weiterlaufen.                       |

### Pairing

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C09-10    | `NoInputAgent` MUSS als BlueZ-Agent mit Capability `NoInputNoOutput` registriert werden.                                                     |
| REQ-C09-11    | `RequestPasskey`/`RequestPinCode` MÜSSEN deterministisch einen Code aus `get_pin()` liefern; `get_pin` MAY den Code aus einer File-System-Quelle holen. |
| REQ-C09-12    | `AuthorizeService` MUSS standardmäßig akzeptieren (initial Out-of-Box-Erlebnis).                                                            |
| REQ-C09-13    | Nach erfolgreichem Pairing MUSS die Peer-ID persistiert werden, damit Reconnect schneller funktioniert.                                      |

### Network-Provisioning

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C09-20    | `ScanCharacteristic` MUSS beim Write einen Scan triggern und die Ergebnisse via Notify pushen.                                              |
| REQ-C09-21    | `ConnectCharacteristic` MUSS JSON `{ "ssid": str, "password": str? }` annehmen und intern denselben Endpoint aufrufen wie REST.             |
| REQ-C09-22    | Status-Updates MÜSSEN nach Connect/Hotspot-Toggle automatisch als Notify gepusht werden.                                                    |
| REQ-C09-23    | Sensible Felder (Password) MÜSSEN nach Verwendung aus dem Speicher gelöscht werden.                                                          |

### Command-Service

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C09-30    | Der Command-Service MUSS folgende Commands unterstützen: `CMD_HOTSPOT` (Toggle Hotspot-Mode), `CMD_SOFTWARE_RESET` (Daemon-Restart), `CMD_FORGET_WIFI` (vergesse aktuelles SSID), `CMD_RESET_HF_TOKEN` (HF-Logout). |
| REQ-C09-31    | `CMD_SOFTWARE_RESET` MUSS einen geordneten Restart auslösen (siehe C01).                                                                    |
| REQ-C09-32    | Unbekannte Commands MÜSSEN ignoriert/gelöggt werden, KEINEN Crash auslösen.                                                                 |
| REQ-C09-33    | Commands MÜSSEN idempotent sein (mehrfaches Senden derselben Command-Sequenz erzeugt nicht versehentlich Mehrfacheffekte).                  |

### Reset-Flow Out-of-Box

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C09-40    | Solange `First Wake-Up`-Flag nicht gesetzt ist, MUSS der Daemon BLE aktiv halten und Discovery-Advertising betreiben.                       |
| REQ-C09-41    | Nach Provisioning + Wake-Up SOLL BLE weiter aktiv bleiben (Default), KANN aber per Dashboard-Setting deaktiviert werden.                    |

## Akzeptanzkriterien

* AC-C09-A: Smartphone-Scanner findet Roboter unter Discovery-Name (z. B. `Reachy Mini …`) binnen 30 s nach Daemon-Start.
* AC-C09-B: Connect-Write mit gültigen Credentials führt zur SSID-Verbindung und einer Status-Notify ≤ 30 s später.
* AC-C09-C: `CMD_SOFTWARE_RESET` führt zu beobachtbarem Restart-Job im Daemon (per WS-Log).
* AC-C09-D: BLE-Disconnect mitten in einer Connect-Sequenz beschädigt NetworkManager-State nicht.

## Nicht-Ziele

* Keine BLE-Implementation auf Lite-Plattformen (keine Wireless-Hardware-Voraussetzung).
* Kein BLE-Mesh.
* Keine Verschlüsselung jenseits BLE-Standard-Layer (Just-Works / passkey).

## Risiken

* **R-C09-1**: BlueZ-Versions-Drift kann APIs brechen. Mitigation: Tests gegen Pi-OS-Default-BlueZ.
* **R-C09-2**: Pairing-Agent-Konflikt mit anderen Diensten. Mitigation: Daemon registriert sich als alleiniger Agent.
