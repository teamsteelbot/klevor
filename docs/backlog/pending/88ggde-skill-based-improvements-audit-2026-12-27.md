---
title: Skill-based improvements (audit 2026-12-27)
priority: p2
section: tech-debt
topics:
    - audit-2026-12-27
---
Audit 2026-12-27 — Skill-based improvements.

- `devices/raspberry-pi-5/go/internal/pilot/challenges/service.go` — 1351 lines / ~40 methods mixing motor, servo, sensor and CLIP duties — split into focused services (SRP).
- `devices/raspberry-pi-5/go/internal/pilot/challenges/with_obstacles.go:85-290` — `Run` is ~200 lines with 5-level nesting — extract phase methods (enter/leave/avoid) with guard clauses.
- `devices/raspberry-pi-5/go/internal/pilot/challenges/with_obstacles.go:349-394` — `setMotorAndServoToParkingLeaveSide` left/right branches identical except the call — `SetServoToSide(side, angle)`.
- `devices/raspberry-pi-pico-2w/tinygo/cmd/main/main.go:18,116,141` — commented-out `tinygologger` import and calls — dead code, delete.
- `devices/raspberry-pi-5/legacy/python/src/args/__init__.py:25-45` + `yolo/files/__init__.py:38-56` — repeated "Invalid X: must be one of ..." ValueError construction — shared `validate_choice(value, options, name)`.
- `devices/raspberry-pi-5/legacy/python/src/common/measure.py:122-200` — manual tuple parsing across `from_string`/`get_properties_from_string`/`from_string_to_measures` — dataclass + one parse function.
- `devices/raspberry-pi-5/go/internal/usbcdc/types.go:311` — `runToWrap` is a misleading name (it is the serial run loop) — rename.
- `devices/raspberry-pi-5/go/internal/usbcdc/types.go:353` — serial port picked as first non-RPLIDAR ACM port by list order — select deterministically by name/suffix and log the choice.

Source: repo-audit-2026-12-27/klevor.md
