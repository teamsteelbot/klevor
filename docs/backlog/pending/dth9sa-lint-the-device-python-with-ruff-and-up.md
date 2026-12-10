---
title: 'Lint the device Python with ruff and UP'
priority: p2
section: klevor
topics:
    - lint
    - python
---
`klevor` has 382 Python files under `devices/` and no linter configuration, no lint task and no CI, so pyupgrade-style modernisation is never checked.

Current setup:
- `requirements.txt` (UTF-16 encoded) and `mise.toml` pinning Python 3.14.6; no `pyproject.toml`, no `ruff.toml`.
- No `Taskfile.yml`; deployment and QR helpers are batch/shell scripts.
- No `.github/workflows/`.

Proposed change:
1. Add a `ruff.toml` copied from `ralvaskills`' `python-architect` asset, with `target-version = "py314"`, `src = ["devices"]`, `extend-exclude` for generated assets, and `UP` and `FURB` in `select`.
2. Add a `requirements-dev.txt` with the pinned ruff (or a `mise.toml` `ruff` entry) and a `Taskfile.yml` `lint` task running `ruff check devices` and `ruff format --check devices`.
3. Convert `requirements.txt` to UTF-8 while adding the dev file, and add a CI job that runs `task lint` and the tests.

Done when: `ruff check` and `ruff format --check` pass on `devices/`, `target-version` is `py314`, and CI runs the task.
