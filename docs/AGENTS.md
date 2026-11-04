# Docs agent guide

- Keep a minimal static SvelteKit site; every route must prerender.
- Use Svelte 5 runes and public `bref-ui`/`bref-ui/types` exports.
- Use Kit's `resolve()` for internal links so `BASE_PATH` deployments work.
- Put shared docs code in `src/lib/`; use scoped CSS and semantic HTML.
- Use Bref-ui theme tokens; add palette overrides only when needed in `src/lib/`.
- Document implemented behavior and mark planned commands WIP.
- Verify with `bun run --cwd docs check` and `BASE_PATH=/agent-snippets bun run build`.
