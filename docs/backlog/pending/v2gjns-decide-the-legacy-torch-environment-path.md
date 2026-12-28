---
title: Decide the legacy torch environment path
priority: p3
section: klevor
topics:
    - deps
    - major-upgrades
---
Revisión de majors el 2026-12-16 (informe `/tmp/opencode/sweep/major-review-2026-12-16.tsv` y copia durable `~/Dev/sweep-2026-12-16/major-review-2026-12-16.tsv`; ambos directorios se eliminaron). Formato: **actual → última del mismo major → última major**.

Hallazgos en este repo: **1 pares repo/paquete**, **1 paquetes únicos**.

**Python**
- `torch`: 1.9.0 → 1.13.1 → **2.15.0**

**Notas de migración y orden sugerido**
- torch 2.15: compatible solo con Python/CUDA modernos; aislar el entorno legacy antes de tocar.
- `torch 1.9` en Hailo CLIP legacy: 1.9→2.15 rompe el stack Python/CUDA antiguo; aislar el entorno legacy por dispositivo o congelar, no forzar el salto en el requirements global.

Gate: aplicar majors en PRs pequeños por bloque (tooling/tests, runtime, CLI/API), sin mezclar cambios de runtime con tooling; `build`/`typecheck`/`test`/`lint` verdes en cada paso. No tocar tareas/snapshots generados.
