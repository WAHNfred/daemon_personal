# Reachy Mini Daemon — Spezifikation

Diese Spezifikation beschreibt die Funktionalität der **Reachy Mini Daemon App** vollständig nach OpenSpec-Konvention. Sie ist die fachliche Grundlage für spätere Detailspezifikationen, Architekturentscheidungen, Code-Generierung und Tests.

| Feld              | Wert                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------ |
| System            | Reachy Mini Daemon (`reachy-mini-daemon`)                                                  |
| Komponente        | Backend-Service, der die Hardware abstrahiert und über REST/WebSocket/Zenoh/BLE bereitstellt |
| Version der Spec  | 1.0                                                                                        |
| Stand             | 2026-05-14                                                                                 |
| Quellbasis        | Codebasis `src/reachy_mini/`, abgeleitet aus Knowledge Graph `graphify-out/graph.json`     |
| Sprache der Spec  | Deutsch                                                                                    |
| Sprache der IDs   | Englisch                                                                                   |
| Audience          | Requirements-Engineering, Robotik-Entwickler, App-Entwickler, KI-gestützte Code-Generation |

## Konventionen

* **Capability-IDs**: `C<NN>` (z. B. `C01`) — eine funktionale Capability je Datei in `capabilities/`.
* **Requirement-IDs**: `REQ-<CAPABILITY>-<NN>` (z. B. `REQ-C02-03`). Stabil und nicht zu recyceln.
* **Non-Functional IDs**: `NFR-<NN>`.
* **Modalverben** (RFC 2119):
  * **MUSS / DARF NICHT** — verbindlich (`MUST` / `MUST NOT`).
  * **SOLL / SOLL NICHT** — stark empfohlen (`SHOULD` / `SHOULD NOT`).
  * **KANN** — optional (`MAY`).
* **Quellenangaben** in jeder Anforderung verweisen auf Code-Pfade unter `src/reachy_mini/` oder Knowledge-Graph-Knoten.

## Dokumentenstruktur

| Datei                                                                                             | Inhalt                                                                  |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [00-overview.md](00-overview.md)                                                                  | Kontext, Vision, Ziele, Stakeholder, Scope/Out-of-Scope, Use Cases       |
| [01-architecture.md](01-architecture.md)                                                          | Komponentensicht, Kommunikationsflüsse, Deployment, Cross-Cutting Concerns |
| [02-data-model.md](02-data-model.md)                                                              | Pydantic-/Dataclass-Modelle, Enums, Zustandsmaschinen                   |
| [03-interfaces.md](03-interfaces.md)                                                              | REST-API, WebSocket, Zenoh-Topics, Bluetooth-GATT, WebRTC-Signaling      |
| [GLOSSARY.md](GLOSSARY.md)                                                                        | **Kanonisches Domain-Glossar** — thematisch geclustert, mit Synonymen/zu meiden, Spec-Ankern; Master-Quelle für `grill-with-docs`. |
| [04-glossary.md](04-glossary.md)                                                                  | Alphabetisches Quick-Lookup der wichtigsten Begriffe (Subset).          |
| [99-non-functional.md](99-non-functional.md)                                                      | Performance, Plattformsupport, Reliability, Security, Observability     |
| [capabilities/C01-daemon-lifecycle.md](capabilities/C01-daemon-lifecycle.md)                       | Daemon-Lifecycle, Bootstrap, Shutdown, Watchdog                          |
| [capabilities/C02-backend-abstraction.md](capabilities/C02-backend-abstraction.md)                 | Abstrakte Hardware-Schnittstelle (Backend), 3 Implementierungen          |
| [capabilities/C03-kinematics.md](capabilities/C03-kinematics.md)                                   | Vorwärts-/Inverskinematik (Analytical, NN, Placo)                       |
| [capabilities/C04-motion-system.md](capabilities/C04-motion-system.md)                             | Goto, Move-Abstraktion, RecordedMoves, Wake-up/Sleep                    |
| [capabilities/C05-media-pipeline.md](capabilities/C05-media-pipeline.md)                           | Kamera, Audio, WebRTC, Signaling-Relay, DoA                             |
| [capabilities/C06-apps-management.md](capabilities/C06-apps-management.md)                        | App-Sourcing (HF Spaces), Installation, Lifecycle, App-Store-Updates    |
| [capabilities/C07-rest-api.md](capabilities/C07-rest-api.md)                                       | FastAPI-Endpoints (Endpoints, Statuscodes, Auth-Verhalten)              |
| [capabilities/C08-zenoh-io.md](capabilities/C08-zenoh-io.md)                                       | Zenoh-Topology, Subscriptions, Tasks, Failover                          |
| [capabilities/C09-bluetooth-provisioning.md](capabilities/C09-bluetooth-provisioning.md)           | BLE GATT, Pairing, Command Service, Reset-Befehle                       |
| [capabilities/C10-network-management.md](capabilities/C10-network-management.md)                   | WiFi-Modi (STA/AP), Hotspot, NetworkManager-Integration                 |
| [capabilities/C11-update-system.md](capabilities/C11-update-system.md)                            | Wireless-Updates, Git-Ref-Validierung, Startup-Checks                   |
| [capabilities/C12-volume-control.md](capabilities/C12-volume-control.md)                          | Plattform-Volumesteuerung (Linux/macOS/Windows)                         |
| [capabilities/C13-hf-auth.md](capabilities/C13-hf-auth.md)                                         | HuggingFace OAuth (PKCE), Token-Storage, Relay-Signaling                |
| [capabilities/C14-dashboard.md](capabilities/C14-dashboard.md)                                    | Web-Dashboard, Sections, WebSocket-Updates                              |
| [capabilities/C15-system-tools.md](capabilities/C15-system-tools.md)                              | CLI-Tools (Motor Scan/Reflash/Setup, Kamera-Kalibrierung)              |

## Knowledge-Graph-Verweise

Wo eine Anforderung aus dem Knowledge Graph stammt, verweist die Quelle auf das `id`-Feld eines Knotens oder eine Hyperkante. Der Graph liegt unter `graphify-out/graph.json`; für interaktive Exploration siehe `graphify-out/graph.html` oder verwende den Slash-Befehl `/graphify query "<Frage>"`.

## Pflege

Wenn eine Anforderung sich ändert, ist die ID stabil zu halten. Neue Anforderungen erhalten die nächste freie Nummer innerhalb der Capability. Gelöschte Anforderungen werden mit `[DEPRECATED]` markiert, statt nummerisch nachzurutschen.
