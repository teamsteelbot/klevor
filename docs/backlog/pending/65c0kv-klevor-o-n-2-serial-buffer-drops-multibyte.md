---
title: 'klevor: O(n^2) serial buffer drops multibyte'
priority: p0
section: tech-debt
topics:
    - audit-2026-12-27
---
`receiver.py:259-267` uses `read(1)` + `buffer += data`, an O(n^2) loop that can drop multibyte sequences at chunk boundaries.

Fix: read in blocks and decode incrementally.