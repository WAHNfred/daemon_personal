# C12 — Volume-Control (per OS)

## Beschreibung

Der Daemon steuert Audio-Volume und Mikrofon-Pegel plattformspezifisch. Eine abstrakte Basisklasse `VolumeControl` mit drei Subklassen (`VolumeControlLinux`, `VolumeControlMacOS`, `VolumeControlWindows`) realisiert das Strategy-Pattern. Auswahl per `create_volume_control()`.

## Quellen

* `daemon/app/routers/volume.py` — REST-API.
* `daemon/app/routers/volume_control.py` — `VolumeControl` ABC, `AudioDevice`, `AudioDeviceType`, `create_volume_control`.
* `daemon/app/routers/volume_control_linux.py` — pulsectl + ALSA-Fallback.
* `daemon/app/routers/volume_control_macos.py` — CoreAudio via PyObjC/ctypes.
* `daemon/app/routers/volume_control_windows.py` — PyCAW.
* Graph-Hyperkante "Cross-platform VolumeControl implementations".

## Anforderungen

### Abstraction

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C12-01    | `VolumeControl` MUSS Methoden `set_output_volume`, `get_output_volume`, `set_input_volume`, `get_input_volume` definieren.                  |
| REQ-C12-02    | Werte MÜSSEN im Range [0, 100] sein; außerhalb → HTTP 422.                                                                                  |
| REQ-C12-03    | `AudioDeviceType` Enum (`INPUT`/`OUTPUT`) und `AudioDevice` Dataclass MÜSSEN OS-übergreifend identisch sein.                                |
| REQ-C12-04    | `create_volume_control()` MUSS basierend auf `sys.platform` die richtige Implementation instanzieren; bei unbekannter Plattform `NotImplementedError`. |

### REST-Surface

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C12-10    | `GET /api/volume/output` MUSS `VolumeResponse { volume: int, device: AudioDevice }` liefern (Default-Device).                                |
| REQ-C12-11    | `POST /api/volume/output` mit `VolumeRequest { volume: int, device_id?: str }` MUSS Volume setzen.                                          |
| REQ-C12-12    | `GET /api/volume/input` und `POST /api/volume/input` analog.                                                                                |
| REQ-C12-13    | `POST /api/volume/test-sound` MUSS einen kurzen Test-Sound auf dem aktuellen Output-Device abspielen und `TestSoundResponse` zurückgeben.   |
| REQ-C12-14    | `GET /api/volume/devices` MUSS alle Audio-Devices auflisten.                                                                                |

### Linux

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C12-20    | `VolumeControlLinux` MUSS zuerst pulsectl (PulseAudio/PipeWire) verwenden.                                                                  |
| REQ-C12-21    | Bei nicht verfügbarem PulseAudio MUSS auf ALSA-Direct (`amixer`) zurückgefallen werden.                                                     |
| REQ-C12-22    | Reachy Mini Wireless Audio Card MUSS in der Device-Liste auffindbar sein (Name-Filter via `SOUND_CARD_NAMES`).                              |
| REQ-C12-23    | Default-Device-Detection MUSS pulsectl's `default_sink_name`/`default_source_name` respektieren.                                            |

### macOS

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C12-30    | `VolumeControlMacOS` MUSS CoreAudio via `AudioObjectPropertyAddress` ansteuern.                                                              |
| REQ-C12-31    | Vier-Char-Codes MÜSSEN korrekt konvertiert sein (`_get_macos_four_char_code`).                                                              |
| REQ-C12-32    | Default-Device-ID MUSS via `_get_default_device_id` ermittelt werden.                                                                       |

### Windows

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C12-40    | `VolumeControlWindows` MUSS PyCAW verwenden (`IAudioEndpointVolume`).                                                                       |
| REQ-C12-41    | Default-Device MUSS via PyCAW-API ermittelt werden.                                                                                          |
| REQ-C12-42    | Volume-Werte werden intern in 0–1.0 Float konvertiert; API-Wert (0–100) ist Pflicht-Range.                                                  |

### Robustheit

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C12-50    | Bei Fehlen aller Audio-Devices MÜSSEN die Endpoints 503 zurückgeben, nicht crashen.                                                          |
| REQ-C12-51    | Schreibzugriffe MÜSSEN unter Concurrency thread-safe sein (interner Lock).                                                                  |

## Akzeptanzkriterien

* AC-C12-A: `POST /api/volume/output { volume: 50 }` auf jeder Plattform setzt den Default-Output auf 50%.
* AC-C12-B: `test-sound` ist auf jedem Plattform-Profil hörbar (sofern Hardware vorhanden).
* AC-C12-C: Volume-Wert außerhalb [0,100] → HTTP 422.
* AC-C12-D: Disconnect des Default-Output-Devices → Endpoint liefert 503, Logs zeigen klar.

## Nicht-Ziele

* Keine per-App-Volume-Steuerung (Pulse-Mixer-Streams).
* Keine Equalizer-Funktion.

## Risiken

* **R-C12-1**: pulsectl-Versionen unterschiedlich auf PipeWire-Systemen. Mitigation: Tests auf Pi OS + Ubuntu PipeWire.
* **R-C12-2**: PyCAW-COM-Initialisierung kann in async-Kontext stören. Mitigation: Endpoint-Aufrufe per Thread.
