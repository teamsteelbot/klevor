---
title: Duplication -> reusable functions (audit 2026-12-27)
priority: p2
section: tech-debt
topics:
    - audit-2026-12-27
---
Audit 2026-12-27 — Duplication -> reusable functions.

- `devices/raspberry-pi-5/go/internal/usbcdc/` vs `devices/raspberry-pi-pico-2w/tinygo/internal/usbcdc/` — the whole USB-CDC wire protocol implemented twice (types.go 1625 vs 587 lines; same `0x7E`/`0x7D`/`0x20` framing, categories, start/end/confirm handshake; ~1800 diff lines) — extract a shared `protocol` package (constants, category enum, encode/decode, message builders); keep per-device I/O.
- `devices/raspberry-pi-5/go/internal/pilot/challenges/service.go:616` and `:791` — `SetMotorSpeed` and `SetServoAngle` are ~110-line clones (retry loop, per-direction log+send, start-message wait, end-message wait with `DeadlineExceeded` tolerance) — one `sendWithConfirmation(ctx, sendFn, startCh, endCh, startTO, endTO)` helper.
- `devices/raspberry-pi-5/go/internal/pilot/challenges/with_obstacles.go:303-327` — "sleep, check ctx, compare distance to threshold" loop repeated at `without_obstacles.go:173-192`, `obstacles.go:194-197`, `collision.go:242-245,309-312` — one `waitUntilDistanceReached(ctx, directions, threshold)` helper.
- `devices/raspberry-pi-5/go/internal/usbcdc/types.go:1247-1439` — 8 `Clear*`/`Wait*` channel methods with identical drain/select bodies — two helpers `drainCh(ch)` and `waitForMessage(ctx, ch)`.
- `devices/raspberry-pi-5/go/internal/usbcdc/types.go:316,329,1127` (same block at `with_obstacles.go:90-96` and every challenge handler) — `NewProducer` + `fmt.Errorf("failed to create ... logger producer: %w")` boilerplate — `newLoggerProducer(logger, tag, debug)` helper.
- `devices/raspberry-pi-5/go/internal/usbcdc/types.go:723-823` — `updateBNO08XYawDegrees`/`PitchDegrees`/`RollDegrees` are three identical methods — one update function taking the target field.
- `devices/raspberry-pi-5/legacy/python/src/serial_communication/message.py`, `log/message.py`, `server/message.py`, `common/measure.py` — four classes repeat property+setter+`is_instance`+`from_string` (12 setters total) — a validated base class or a dataclass factory.
- `devices/raspberry-pi-pico-2w/legacy/circuit_python/src/lib/message.py` vs `devices/raspberry-pi-5/legacy/python/src/serial_communication/message.py` — same message encode/decode per device (pico uses str categories, pi-5 enums) — share one protocol module (legacy tree).
- Note (test-only): `devices/raspberry-pi-5/go/cmd/tests/*/main.go` mirror `cmd/main/main.go` flag parsing and wiring; low priority.

Source: repo-audit-2026-12-27/klevor.md
