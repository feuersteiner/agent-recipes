# agent-snippets agent guide

- Read [README.md](README.md) and the scoped guide before editing.
- Work only within the requested scope; add files when needed.
- `core/`: package source and CLI. `docs/`: static documentation. `library/`: community workflows.
- Keep agent-tests independent; reuse conventions, not its domain behavior.
- Keep planned behavior marked WIP. Add dependencies and tests only for implemented features.
- Run `bun run check`, `bun run build`, `bun run format:check`, and `git diff --check` for scaffold changes.
- Leave changes unstaged for review; do not commit or push without direction.
