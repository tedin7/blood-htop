# Roadmap — `polso`

## What it does today (`v0.3.1`)

`polso` (package `htop`) is an interactive Linux process viewer built in Blood with Blood's `terminal` and `ui.tokens` packages (`~3–4 MB` RSS in benchmarks vs `htop`):

- **System & process sampling (`src/parse.blood`, `src/sample.blood`):** Reads `/proc`, `/sys`, and `/etc/passwd` (with `--root DIR` for fixture/container inspection and Android fallback using `/sys` idle clocks + `sysinfo`). Tracks per-CPU utilization history, memory/cache/swap, load, uptime, network, disk, and CPU temperature.
- **Interactive state & actions (`src/model.blood`, `src/main.blood`):** List or tree view (`t`), live filter (`/`), sorting by 9 columns (`pid`, `user`, `nice`, `virt`, `res`, `cpu`, `mem`, `time`, `command`) + reverse (`I`), user filter (`u`), kernel-thread toggle (`K`), multi-process tagging (`space`/`U`), safe PID-verified signal sending (`k`) and `setpriority` (`[`/`]`), process details (`Enter`), pause (`z`), mouse clicks, and `htop`-style F1/F3–F10 keys.
- **Responsive TUI & themes (`src/draw.blood`, `src/drip.blood`, `src/demo.blood`):** Adapts to small terminals (bars collapse to tiles), auto-detects light/dark terminal background (`L` toggle), includes `--demo`, `--once [COLSxROWS]`, and `--blood` animation mode.
- **Verification:** `21` unit tests passing under Blood `0.0.28` (`check`, `lint`, `test`).

## How we're expanding it

### Near-term

- **Single-thread visibility toggle (`H`):** Show/hide Linux user threads (`/proc/<pid>/task/*`) as rows alongside processes, matching a core `htop` workflow noted in `README.md`.
- **Per-process I/O columns & sorting:** Read `/proc/<pid>/io` (`read_bytes`/`write_bytes` deltas) when readable and expose read/write rates in the process table and details modal.
- **Expanded `--root` fixture tests:** Add synthetic `/proc`/`/sys` parsing tests in `src/htop_tests.blood` covering Android idle-clock fallback, missing thermal zones, and malformed/control-character command lines.

### Medium-term

- **Cgroup / container column:** Parse `/proc/<pid>/cgroup` to surface concise container/systemd-unit labels for filtering and sorting on multi-service Linux hosts.
- **Setup screen & optional saved settings:** Add an interactive setup overlay for toggling visible columns, meter layout, sort default, and theme preference (keeping `--no-config`/read-only default safe).
- **CPU affinity view & editing:** Inspect taskset/CPU affinity from `/proc/<pid>/status` (`Cpus_allowed_list`) inside the process details view and optionally support changing affinity on Linux.

### Longer-term

- **Cross-platform sampling backends:** Abstract `Sampler` behind a small platform interface to support macOS / BSD process inspection in addition to Linux `/proc`.
- **Process inspection shortcuts:** Read-only `/proc/<pid>/fd` summary (open files/sockets count and targets) inside the process detail panel without shelling out to `lsof`/`strace`.
