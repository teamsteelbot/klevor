---
title: Create the NotebookLM source corpus and video overview
priority: p3
section: klevor
topics:
    - docs
    - video
    - notebooklm
---
Build a grounded source corpus for Gemini Notebook (NotebookLM) with `notebook-source-writer`, then generate the video overview.

Planned corpus under `docs/learning/klevor/`:
- `00-overview.md`: the WRO 2025 robot and the ideas worth a video.
- `01-devices-and-firmware.md`: the device packages, firmware and Python/TinyGo structure.
- `PROMPTS.md`: upload order, video/audio prompts, study questions and verification checks.

Video ideas:
- "How our WRO robot works"

Acceptance: `scripts/check_corpus.py docs/learning/klevor --repo .` passes, `PROMPTS.md` has video and audio prompts, and the generated video overview is reviewed for citations, grounded numbers and code references.