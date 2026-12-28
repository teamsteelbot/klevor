---
title: 'klevor: data race in usbcdc SendMessage'
priority: p0
section: tech-debt
topics:
    - audit-2026-12-27
---
`go/internal/usbcdc/types.go:211` `SendMessage` writes without a lock while `Close` locks. Concurrent send/close races.

Fix: guard `SendMessage` with the same mutex (or verify with `go test -race`).