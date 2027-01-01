---
name: polso
description: Interactive Linux process viewer written in Blood (package name `htop`, entry `htop.main`). Use when building, running, testing, or extending tedin7/polso with /proc & /sys Android fallback, tree view, live sparklines, and light/dark themes.
---

# polso

Interactive process viewer for Linux written in pure [Blood](https://github.com/anomalyco/blood), with a measured footprint of 1.6% CPU / 4.1 MB RAM at ~800 processes (4–6× lighter than `htop`).

## Build & Run

```sh
git clone https://github.com/tedin7/polso
cd polso
blood pkg fetch
blood build htop.main --release -o ./htop
./htop --demo
```

## Capabilities & Constraints

- Package name in `package.blood`: `htop` (`version: "0.3.1"`, `entry: "htop.main"`).
- Dependencies: `terminal` (`caps: [.Env]`, `allow_ffi: true`) and `ui.tokens`.
- FFI symbols: `["setpriority", "sysinfo"]`.
- Opens no network sockets and writes no files. Reads `/proc`, `/sys`, and `/etc/passwd` (with `--root DIR` for safe fixture inspection).

## Key CLI Options

- `-d, --delay SECONDS` (0.2–60, default 1.5)
- `-s, --sort COLUMN` (`pid user nice virt res cpu mem time command`)
- `-t, --tree`, `-u, --user NAME`, `-f, --filter TEXT`
- `--root DIR`, `--light`, `--dark`, `--blood`, `--once [COLSxROWS]`, `--demo`

## Quick API / Source Map

Inspect signatures anytime with `blood map --sig`.

- `src/model.blood`: `Sort`, `Mode`, `Todo`, `Sig`, `Row`, `State`, `State.update`, `State.arrange`, `State.key`, `State.click`
- `src/parse.blood`: `Times`, `Memory`, `parse_cpus`, `less`, `per_mille`, `num`, `words`
- `src/sample.blood`: `/proc` & `/sys` Android idle-clock fallback sampler
- `src/draw.blood`: TUI renderer, sparklines, light/dark themes
- `src/drip.blood`: optional `--blood` / `b` visual effect
- `src/demo.blood`: synthetic machine for `--demo`

## Verify

```sh
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```
