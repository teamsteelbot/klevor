---
title: 'klevor: copy-paste servo check (_is_servo_to_right == _is_servo_to_left)'
priority: p0
section: tech-debt
topics:
    - audit-2026-12-27
---
`pilot/abstracts.py:323` `_is_servo_to_right` body is identical to `_is_servo_to_left`; the ABC never checks left.

Fix: implement the right-servo check correctly.