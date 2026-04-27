
# Preliminary Findings 

## 1. Test Environment
Current testing is being done on a Windows-based local setup with a Python backend, ESP32-CAM firmware, and local data folders for events/logs/media.  
The repository includes active runtime artifacts from recent tests (`April 19-27, 2026`), including backend logs, detector logs, snapshots, and MP4 clips.

### Current Findings So Far
- Backend and detector have both been run repeatedly in local testing.
- `data/events/events.db` exists and is populated.
- `data/snapshots` and `data/recordings` contain generated output from real runs.

## 2. Camera/Firmware Results (ESP32-CAM)
The firmware baseline is implemented and tracked under `ESPConf/`, with a current production sketch and earlier test phases preserved.

### Current Findings So Far
- Camera initialization, Wi-Fi connection flow, and stream URL output are implemented in firmware.
- Legacy testing notes confirm camera stream and web server bring-up after reboot.
- Known behavior from testing: runtime camera settings can reset on reboot, and stream contention can occur with multiple consumers.

## 3. Backend/API Results (FastAPI + Uvicorn)
The local API backend is implemented and currently acts as the system control plane.

### Current Findings So Far
- FastAPI app is implemented with routes for health, live frame, events, storage, retention, logs, and camera/system control.
- Windows startup scripts launch Uvicorn backend in a repeatable workflow.
- Backend logs show successful startup/runtime sessions on port `8080`.

## 4. Detection Pipeline Results (OpenCV + YOLO)
The detection pipeline is implemented and runs against the live-frame source, with event creation tied to snapshots and database writes.

### Current Findings So Far
- YOLO model loading and OpenCV-based frame processing are active in the detector script.
- Motion-gating and runtime tuning controls are implemented.
- Detector logs show real `person` detections with confidence values and event IDs.
- Snapshot files generated during detection are present in `data/snapshots`.

## 5. Storage and Event Data Results (SQLite)
SQLite is the primary event metadata store in the current implementation.

### Current Findings So Far
- SQLite path is configured and schema initialization is called at runtime.
- Event insertions are performed by the detector.
- Migration and lifecycle/retention scaffolding exists in the storage module.
- Runtime DB file exists and has recent modification timestamps.

## 6. Local Recording/Media Results (FFmpeg)
FFmpeg-based segmented recording is integrated through the recording script.

### Current Findings So Far
- FFmpeg command construction includes segmented output settings.
- Recording launcher script is present and wired to ingest script.
- Multiple MP4 clips exist in `data/recordings` (event clips, manual clips, and camera-down clips).

## 7. Security and Remote Access (Planned + Partial Integration)
Security design emphasizes local-first storage, restricted access, and private remote access patterns.

### Current Findings So Far
- Admin-token enforcement logic is present in backend middleware and protected routes.
- Tailscale-aware configuration/code hooks exist.
- OpenWRT network/firewall example configs are present for segmentation planning.
- Evidence is stronger for planning/config integration than for a fully documented end-to-end remote access demo in the repo.

## 8. Current Limitations / Gaps
This section will be expanded with measured metrics and resolved issues in later cycles.

### Current Findings So Far
- Some backend sessions show runtime exceptions in logs, so not all feature paths are equally stable yet.
- Camera stream reliability and consumer arbitration were known challenges in earlier firmware testing notes.
- Some planned network/security controls are documented but still need full validation records/screenshots.

## 9. Results Sections To Fill in Next Cycles
These are placeholders for final Results content.

- Detection accuracy and false-positive/false-negative observations.
- End-to-end latency timings (camera frame to event creation to dashboard visibility).
- Resource usage benchmarks (CPU/RAM/storage under sustained runtime).
- Reliability metrics (uptime, reconnect behavior, event/session continuity).
- Security validation outcomes (token enforcement tests, remote access boundary tests, segmentation tests).
- Retention and lifecycle validation (auto-cull behavior, media integrity checks, review/restore workflow).
