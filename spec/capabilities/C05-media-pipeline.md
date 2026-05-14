# C05 — Media-Pipeline (Audio, Kamera, WebRTC, DoA)

## Beschreibung

Die Media-Pipeline bündelt Audio (Aufnahme & Wiedergabe), Kamera-Frames, Direction-of-Arrival (DoA) und WebRTC-Streaming. Sie wird vom `MediaManager` orchestriert; Audio- und Kamera-Backends sind via ABCs austauschbar. Auf Wireless wird GStreamer + ReSpeaker verwendet, auf Lite sounddevice + OpenCV USB.

## Quellen

* `media/media_manager.py` — `MediaManager`, `MediaBackend` enum.
* `media/audio_base.py` — `AudioBase` ABC.
* `media/audio_gstreamer.py`, `media/audio_sounddevice.py` — Implementierungen.
* `media/audio_utils.py`, `media/audio_control_utils.py` — ReSpeaker- und ALSA-Helfer.
* `media/camera_base.py`, `media/camera_constants.py` — Kamera-ABC + Profile.
* `media/camera_gstreamer.py`, `media/camera_opencv.py`, `media/gstreamer_udp_camera.py` — Implementierungen.
* `media/camera_utils.py` — `find_camera`, `scale_intrinsics`.
* `media/central_signaling_relay.py` — WebRTC-Signaling-Fallback.
* `media/webrtc_daemon.py`, `media/webrtc_client_gstreamer.py`, `media/webrtc_utils.py` — WebRTC-Stack.
* Graph-Hyperkanten: "Audio backend implementations of AudioBase", "Camera backend implementations of CameraBase", "Media backend options (default, gstreamer, webrtc)".

## Anforderungen

### MediaManager

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-01    | `MediaManager` MUSS beim Init die Variante (`MediaBackend.DEFAULT`/`GSTREAMER`/`SOUNDDEVICE_OPENCV`/`SOUNDDEVICE_NO_VIDEO`/`NO_MEDIA`) entsprechend Plattform-Capabilities und CLI-Flags wählen. |
| REQ-C05-02    | `MediaManager` MUSS bei fehlender Audio- oder Kamera-Capability degraded laufen (siehe NFR-06).                                              |
| REQ-C05-03    | `MediaManager.close()` MUSS alle Subsystems sauber schließen und Threads beenden.                                                            |
| REQ-C05-04    | `MediaManager.get_DoA()` MUSS bei aktiver ReSpeaker `DoAInfo` liefern; andernfalls `None`.                                                   |
| REQ-C05-05    | `MediaManager.get_frame()` MUSS einen aktuellen Kamera-Frame als `np.ndarray` (BGR) liefern; bei `NO_MEDIA`-Variante → `None`.               |
| REQ-C05-06    | `MediaManager.push_audio_sample(samples)` MUSS PCM-Samples an die aktive Audio-Pipeline weiterreichen.                                       |

### Audio (Common)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-10    | `AudioBase` MUSS mind. `start_recording`, `stop_recording`, `get_audio_sample`, `push_audio_sample`, `play_sound`, `cleanup`, `get_input_audio_samplerate`, `get_DoA`, `clear_output_buffer`, `set_max_output_buffers` exponieren. |
| REQ-C05-11    | Standard-Samplerate für Aufnahme ist 16 kHz mono (bzw. mehrkanalig für DoA); für Wiedergabe 48 kHz stereo.                                   |
| REQ-C05-12    | `play_sound(path)` MUSS WAV/MP3/Ogg unterstützen (über den gewählten Backend).                                                              |
| REQ-C05-13    | Backend-Wechsel zur Laufzeit ist NICHT erforderlich.                                                                                          |

### GStreamer Audio (Wireless)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-20    | `GStreamerAudio` MUSS die ReSpeaker-Soundkarte via `_get_audio_device` automatisch finden.                                                   |
| REQ-C05-21    | Aufnahme-Pipeline MUSS DoA extrahieren (`get_DoA`).                                                                                          |
| REQ-C05-22    | Latenz aufnahme→push SOLL p95 ≤ 80 ms.                                                                                                       |
| REQ-C05-23    | Bei Disconnect der ReSpeaker (USB-Pull) MUSS GStreamerAudio sauber reportet werden, kein Crash.                                              |
| REQ-C05-24    | Die ASoundRC-Konfiguration (`~/.asoundrc` mit `reachymini_audio_src`/`reachymini_audio_sink`) MUSS via `check_reachymini_asoundrc` validierbar sein. |
| REQ-C05-25    | `write_asoundrc_to_home` SOLL als Selbstheilung verwendet werden, wenn `check_reachymini_asoundrc` False liefert.                            |

### SoundDevice Audio (Lite)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-30    | `SoundDeviceAudio` MUSS Device-IDs cachen (Performance, vermeidet wiederholtes `DeviceMonitor`).                                             |
| REQ-C05-31    | `_get_device_id` MUSS Default-Input/Output-Devices wählen, optional gefiltert nach Name (`SOUND_CARD_NAMES`).                                |
| REQ-C05-32    | DoA-Extraktion ist NICHT garantiert; `get_DoA` MUSS `None` liefern, wenn kein Mehrkanal-Stream verfügbar.                                    |

### ReSpeaker Control

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-40    | `ReSpeaker` USB-Klasse MUSS VID/PID-Lookup auf XMOS-Geräte unterstützen.                                                                     |
| REQ-C05-41    | Über die `PARAMETERS`-Tabelle MÜSSEN AEC- und DoA-Sensitivität konfigurierbar sein.                                                          |
| REQ-C05-42    | `audio_control_utils.main` CLI MUSS ReSpeaker-Parameter inspect/set unterstützen.                                                            |

### Kamera (Common)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-50    | `CameraBase` MUSS `open`, `read`, `set_resolution`, `close` exponieren.                                                                       |
| REQ-C05-51    | `find_camera_by_vid_pid` MUSS USB-Webcams nach VID/PID identifizieren.                                                                       |
| REQ-C05-52    | Kamera-Intrinsics MÜSSEN pro Auflösung gespeichert/skaliert werden (`scale_intrinsics`).                                                     |

### GStreamer Kamera (Wireless / UDP)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-60    | `GStreamerCamera` MUSS Arducam IMX708 ansteuern; Fallback auf Pi-Camera-Standard-Pipeline.                                                   |
| REQ-C05-61    | `GStreamerUDPCamera` MUSS Frames über UDP-Multicast senden für lokale Producer/Consumer.                                                     |
| REQ-C05-62    | Bei DLL-Konflikten mit MuJoCo unter Windows MUSS GStreamer-Python-Pfad explizit erstes `sys.path`-Element sein (siehe Commit-History).      |

### OpenCV Kamera (Lite)

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-70    | `OpenCVCamera` MUSS USB-Webcams unter Linux/macOS/Windows ansteuern.                                                                          |
| REQ-C05-71    | Fehlende Kamera MUSS kein Crash sein — `MediaManager` läuft im `SOUNDDEVICE_NO_VIDEO` weiter.                                                |

### WebRTC

| ID            | Anforderung                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-C05-80    | `webrtc_daemon` MUSS einen lokalen Producer-Endpoint exponieren, der `gstwebrtc-api` konsumiert.                                             |
| REQ-C05-81    | `GstWebRTCClient` MUSS Video (H264/VP8) und Audio (Opus) signalisieren können.                                                              |
| REQ-C05-82    | `CentralSignalingRelay` MUSS optional als SSE-Client an den zentralen Relay-Server verbinden, mit HF-Token-Auth.                            |
| REQ-C05-83    | Bei `update_token` (z. B. Re-Login) MUSS `CentralSignalingRelay` die Verbindung sauber re-establishen.                                       |
| REQ-C05-84    | Bei lokal verfügbaren Peers (LAN-Discovery) DARF der zentrale Relay NICHT verwendet werden (Kostenkontrolle, NFR-18).                       |
| REQ-C05-85    | Producer-IDs MÜSSEN robotname-basiert und stabil sein (`find_producer_peer_id_by_name`).                                                    |

## Akzeptanzkriterien

* AC-C05-A: Wake-Up-Sound spielt auf Wireless und Lite ohne Audible-Gap.
* AC-C05-B: `get_frame` liefert in < 50 ms auf Lite (USB-Webcam).
* AC-C05-C: DoA-Werte sind in einem manuellen Tisch-Test innerhalb ±20° korrekt (Wireless).
* AC-C05-D: Beim Abziehen der USB-Webcam mid-stream meldet `MediaManager` `last_error`, läuft aber weiter ohne Crash.

## Nicht-Ziele

* Keine Audio-DSP-Effekte (Echo, Reverb).
* Keine Multi-Kamera-Setups.

## Risiken

* **R-C05-1**: GStreamer/MuJoCo DLL-Konflikt unter Windows. Mitigation: sys.path-Reihenfolge.
* **R-C05-2**: ReSpeaker Firmware-Bugs (siehe `CHANGELOG.md`); Mitigation: Firmware-Versionsabhängige Workarounds.
* **R-C05-3**: WebRTC-NAT-Traversal scheitert ohne Relay. Mitigation: Central-Relay-Fallback.
