# Core agent guide

- Follow the [root specification](../README.md) and implement only the requested scope.
- Keep planned behavior marked WIP; add modules when needed.
- Keep agent-tests independent; do not copy its domain behavior.
- Add focused colocated tests with implementations, not placeholder tests.
- Settle npm runtime, exports, binary, and package contents before publishing; exclude tests.
- Verify with `bun run --cwd core check`.
