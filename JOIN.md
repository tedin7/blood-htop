# Join `tedin7/polso`

Welcome — `polso` (package `htop`) is an interactive Linux process viewer written in Blood using Blood's `terminal` and `ui.tokens` packages, with light/dark themes, mouse support, filtering, tree view, signals/renice, and a playful blood-drip animation mode.

## 1-Line Coding-Agent Prompt

Copy and paste this into Claude Code, Codex, Antigravity, OpenCode, or another coding agent:

```text
Clone https://github.com/tedin7/polso, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open `good first issue` or `help wanted` issue (or ask me which one), keep changes minimal with zero network/file writes, verify with `blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`, and prepare a PR.
```

## Local Setup (Blood 0.0.28)

```sh
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz -o /tmp/blood.tar.gz
echo "6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  /tmp/blood.tar.gz" | sha256sum -c -
mkdir -p "$HOME/.blood" && tar -xzf /tmp/blood.tar.gz -C "$HOME/.blood" --strip-components=1
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use `blood guide` for syntax/ownership rules and `blood guide std` for standard library signatures.

## Verify Before Opening a PR

```sh
git clone https://github.com/tedin7/polso
cd polso
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

Preview without live root access via `blood run htop.main -- --demo` or render a single frame with `--once 100x30`.

## Code Map

| File | Responsibility |
| --- | --- |
| `src/parse.blood` | Pure parsers for `/proc` and `/sys` CPU, memory, stat, and process fields |
| `src/sample.blood` | `Sampler` reading Linux `/proc`, `/sys`, `/etc/passwd` (with `--root` override & Android `/sys` idle fallback) |
| `src/model.blood` | `State`, sorting (`Sort`), tree building, filtering, tagging, and selection logic |
| `src/draw.blood` | Terminal frame renderer, light/dark `Palette`, CPU bars/tiles, sparkline history, process table |
| `src/drip.blood` | Blood-drip animation state (`b` / `--blood`) |
| `src/demo.blood` | Synthetic machine snapshot generator (`--demo`) |
| `src/main.blood` | CLI flags, terminal event loop, signals/priority actions (`kill`, `setpriority`, `sysinfo`) |
| `src/htop_tests.blood` | Unit tests covering parsers, sorting/tree state, and layout helpers (21 tests) |

## PR Rules

- Keep `polso` read-only on disk and free of network connections.
- Preserve the PID identity check (`Sampler.same`) before sending signals or changing priority.
- Strip control characters from untrusted command lines before terminal output.
- Add tests in `src/htop_tests.blood` for parser, sorting, or rendering logic changes.
