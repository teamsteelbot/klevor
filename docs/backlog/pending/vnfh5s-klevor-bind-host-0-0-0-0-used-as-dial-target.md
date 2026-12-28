---
title: 'klevor: bind host 0.0.0.0 used as dial target'
priority: p0
section: tech-debt
topics:
    - audit-2026-12-27
---
`legacy/python/src/server/client.py:15` dials `ws://{HOST}:{PORT}` where `HOST='0.0.0.0'` (`constants.py:2`). `0.0.0.0` is a bind address, not a connect target.

Fix: use an explicit target host (127.0.0.1 or config).