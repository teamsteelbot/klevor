---
title: Missing models/types (audit 2026-12-27)
priority: p2
section: tech-debt
topics:
    - audit-2026-12-27
---
Audit 2026-12-27 — Missing models/types.

- `devices/raspberry-pi-5/go/internal/pilot/challenges/service.go:1040-1146` — the factor table exists as 6 code switches — `map[MotorDirection]map[ServoDirection]map[CardinalDirection]float64` data table, one lookup.
- `devices/raspberry-pi-5/go/internal/usbcdc/types.go` (`DefaultHandler`) — god struct, 66+ fields (6 channels, atomic flags, logger producers, sensor state) — split into `ConfirmationChannels`, `SensorState`, `LoggerProducers`.
- `devices/raspberry-pi-5/go/internal/pilot/challenges/service.go:1221-1302` — 8 one-line getters over 8 precomputed float fields (`southwestAverageDistance` etc.) — `averageDistances map[CardinalDirection]float64` + one getter.
- `devices/raspberry-pi-5/go/internal/pilot/challenges/service.go:1302-1338` + `usbcdc/types.go:1461-1517` — `Get360/90/45/30DegreeTurns` pass through two layers (service -> handler -> yaw handler) — one `Turns(TurnAngle)` accessor.
- `devices/raspberry-pi-5/legacy/python/src/args/__init__.py:30` — `self.__args: dict[str, Any]` untyped bag — a dataclass of parsed flags.
- `devices/raspberry-pi-5/legacy/python/src/hailo/__init__.py:173` — `_get_output_type_str(self, output_info)` untyped param at the hailo boundary — annotate/parse into a model.
- `devices/raspberry-pi-pico-2w/tinygo/internal/usbcdc/types.go:313-563` — `Send*` methods build raw byte slices inline — typed message + shared encoder (pi-5 already has one; share it).
- `devices/raspberry-pi-5/go/internal/pilot/challenges/service.go` (`DefaultService`, ~30 fields) — motor/servo/sensor/CLIP state interleaved — group into `MotorState`/`ServoState`/`SensorState`.

Source: repo-audit-2026-12-27/klevor.md
