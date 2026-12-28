---
title: 'firmware: package names and thin mains'
priority: p3
section: klevor
topics:
    - klevor
---
Recorded only, no code change (owner's call).

- `devices/raspberry-pi-pico-2w/tinygo/internal/switch` holds `package _switch` — a leading underscore is not an identifier
  anyone wants, and `switch` is a keyword. Name the package for the thing it switches (`relay`, `actuator`), and the
  directory with it.
- `devices/raspberry-pi-pico-2w/tinygo/cmd/main/main.go` is 285 lines and the directory is called `main`; name it for the
  program and move the body out.
- Module paths disagree with the repo: `github.com/ralvarezdev/klevor/devices/raspberry_pi_5/go` under a repository owed by
  `teamsteelbot`, with `/devices/.../go` and underscores where the directories use dashes (`raspberry-pi-5`,
  `raspberry-pi-pico-2w`). Pick one prefix and mirror the directory names.
