# Security Policy

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at
<https://github.com/tedin7/polso/security/advisories/new> instead of opening a
public issue.

Include the Blood compiler version, Linux kernel version, reproduction steps
(preferably using `--root` or `--demo`), and expected vs actual behavior.

## Security Model

- `polso` reads `/proc`, `/sys`, and `/etc/passwd` only; it opens no network sockets and writes no files.
- Before sending a signal or changing priority (`kill`, `setpriority`), `polso` verifies the PID still belongs to the same process start time.
- Control characters in command lines are stripped before rendering to the terminal.
- `--root` and `--demo` modes are strictly read-only.
