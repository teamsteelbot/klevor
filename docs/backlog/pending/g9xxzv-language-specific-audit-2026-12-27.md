---
title: Language-specific (audit 2026-12-27)
priority: p2
section: tech-debt
topics:
    - audit-2026-12-27
---
Audit 2026-12-27 — Language-specific.

- go `devices/raspberry-pi-5/go/internal/usbcdc/types.go:211` — `DefaultSender.SendMessage` never locks while `Close` does (mutex + `IsClosed` double-check) — race between send and close; guard `SendMessage` or document single-goroutine use.
- go `devices/raspberry-pi-5/go/internal/usbcdc/types.go:375` — `fmt.Printf("Error closing port: %v\n", err)` where the rest of the file uses the logger — use the producer.
- go `devices/raspberry-pi-5/go/cmd/main/main.go:47-51` — commented-out required-flag validation — enforce or delete (dead code).
- go `devices/raspberry-pi-5/go/internal/usbcdc/types.go:106` — stray `//` separator comment — delete.
- py `devices/raspberry-pi-5/legacy/python/src/opencv/__init__.py:17-310` — class has zero `self.` uses; 8 of 11 methods take `self` without `@staticmethod` — make all static or module functions.
- py `devices/raspberry-pi-5/legacy/python/src/pilot/abstracts.py:323` — `_is_servo_to_right` declared twice (second should be `_is_servo_to_left`) — copy-paste bug; the ABC never enforces a left check.
- py `devices/raspberry-pi-5/legacy/python/src/serial_communication/receiver.py:296-298` — `broadcast_serial_incoming_message(msg_str) if self.__server_dispatcher else None` expression-as-statement; also `:179` `except Exception: pass` hides port-open failures — use an if statement; log swallowed errors.
- py `devices/raspberry-pi-5/legacy/python/src/serial_communication/receiver.py:259-267` — byte-at-a-time `read(1).decode(errors="ignore")` + `buffer += data` (O(n²), drops multibyte chars) — chunked read or `readline` with timeout.

Source: repo-audit-2026-12-27/klevor.md
