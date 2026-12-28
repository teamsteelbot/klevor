---
title: Constants & magic values (audit 2026-12-27)
priority: p2
section: tech-debt
topics:
    - audit-2026-12-27
---
Audit 2026-12-27 — Constants & magic values.

- `devices/raspberry-pi-5/legacy/python/src/server/constants.py:2` — `HOST = '0.0.0.0'` duplicated verbatim at `camera/server/constants.py:2`, `server/raspberry_pi_pico_2w/constants.py:2`, `args/__init__.py:257`, `rplidar/gui.py:20` — one shared `network.HOST` constant.
- `devices/raspberry-pi-5/legacy/python/src/server/client.py:15` — client dials `ws://{HOST}:{PORT}` reusing the bind-all host `0.0.0.0` as a connect target — use an explicit target host (127.0.0.1 or config).
- `devices/raspberry-pi-5/go/internal/usbcdc/types.go:95-98` — yaw normalization uses bare `180`/`-180`/`360` — named `HalfCircleDegrees`/`FullCircleDegrees` constants.
- `devices/raspberry-pi-5/go/internal/pilot/challenges/service.go:1040-1146` — distance-change factors `3.0/2.5/2.0/1.5/1.0` inline across 6 switches — named table constants (see Missing models).
- `devices/raspberry-pi-5/legacy/python/src/utils/__init__.py:88,92` — `s.connect(('8.8.8.8', 80))` probe and `'127.0.0.1'` fallback hardcoded in `get_local_ip` — named constants with a why-comment.
- `devices/raspberry-pi-5/legacy/python/src/serial_communication/constants.py:8,12` — `/dev/ttyACM{i*2}` / `+1` port lists built inline; same for `rplidar/constants.py:7` (`/dev/ttyUSB0`) and `hailo-clip/clip_app/clip_app_pipeline.py:47` (`/dev/video0`) — centralize device paths; the CLI already takes a video path, default it from one constant.
- `devices/raspberry-pi-5/go/internal/pilot/challenges/without_obstacles.go:15` — `StopDistanceThreshold = 1500.0` defined here but consumed by `with_obstacles.go:265` — move to `challenges/constants.go` beside the other thresholds.
- `devices/raspberry-pi-5/hailo-clip/clip_app/clip_app_pipeline.py:55,201,204` — detection threshold `0.5` default and `GLib.usleep(100000)` delays inline — named constants.

Source: repo-audit-2026-12-27/klevor.md
