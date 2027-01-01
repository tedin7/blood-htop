# Contributing to `polso`

Thank you for contributing! `polso` (`htop`) is an independent MIT-licensed Linux process viewer written in Blood.

## Prerequisites

- Blood `0.0.28` (`blood --version`)
- Clang 16+ (for native builds)

See [JOIN.md](JOIN.md), `AGENTS.md`, and the 1-line coding-agent prompt.

## Development Workflow

1. Fork and create a branch from `main`.
2. Keep `polso` free of network connections and unexpected file writes.
3. Add or update unit tests in `src/htop_tests.blood` for parser, sorting, tree, or formatting changes.
4. Run all checks:
   ```sh
   blood check --all-errors
   blood lint
   BLOOD_NO_VERDICT_CACHE=1 blood test
   ```
5. Test interactive changes visually with `./htop --demo` or `--once 100x30` (both light and dark palettes).
6. Open a pull request explaining the change, test results, and any Linux/Android behavior notes.

## Conventions

- **Safety before actions:** Always verify PID start time (`Sampler.same`) before signaling or renicing.
- **Terminal hygiene:** Strip control characters from command lines before drawing them.
- **Low overhead:** Avoid unnecessary per-frame allocations and keep CPU/RAM footprint small.

## AI Assistance

AI-assisted contributions are welcome provided the author reviews the diff, confirms all checks pass, and notes any caveats clearly in the PR.
