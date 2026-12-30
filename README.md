# claude-core

A short set of generic working rules for Claude Code, shared across machines.

- `rules.md`: the rules. Each machine imports it from its own `~/.claude/CLAUDE.md`.
- `install.md`: how to connect a machine.

**This repo is public.** Never add names, clients, employers, account IDs, email addresses, hostnames or secrets. Those belong in private, per-machine rules.

Changes are made in one place and pulled by hand on each machine: `git -C ~/Desktop/claude-core pull --ff-only`
