# agent-recipes

Describe a file convention once. An agent turns it into templates.
Run them with new inputs. Same templates and inputs, same files, no model call.
Status: specification only. Nothing is implemented or published.

## Example

An agent turns `.agents/snippets/ui-component/SNIPPET.md`, written in prose, into `snippet.yaml`:

```yaml
inputs: [name]
files:
  'src/lib/{{ name | kebabCase }}/types.ts': |
    export interface {{ name | pascalCase }}Props {
      /* WIP: add props */
    }
  'src/lib/{{ name | kebabCase }}/{{ name | kebabCase }}.svelte': |
    <script lang="ts">
      import type { {{ name | pascalCase }}Props } from './types';
      let props: {{ name | pascalCase }}Props = $props();
    </script>

    <div>WIP: implement {{ name }}</div>
```

`npx agent-recipes run ui-component --name "Dashboard Navbar"` would create
`src/lib/dashboard-navbar/` with `dashboard-navbar.svelte` and `types.ts`.

## The v1 format

- `inputs`: required string names, or `[]`. `files`: output paths mapped to full contents.
- Paths and contents take `{{ name }}`, `kebabCase` and `pascalCase`. Other text is literal.
- The folder name is the ID. Paths are relative to the repository root.
- Bad inputs or templates, escaping or duplicate paths and existing files fail before writing.
- `--dry-run` prints the plan. `compile` hands the calling agent its authoring instructions.

## Roadmap

1. MVP: `run`, `--dry-run`, `compile`. Prove it in a fresh repo, then publish to npm.
2. Authoring: `init`, standalone `validate`, saved example inputs checked against expected files.
3. Composition and edits: include another snippet with inputs, edit existing files explicitly.
4. Commands, and model steps that choose a variant or generate content during a run.
5. Community library: browse, install, update, credit and vote on shared snippets.

## Design direction beyond v1 (undecided)

- Composable snippets: one can include others, which stay usable on their own.
- Actions: render, copy, mkdir, edit, move, remove, run, include, assert.
- A lockfile pins snippets, templates, runner, tools and saved model output.
- Models help at authoring time. Reviewed, saved output replays without a model.
- Use cases: components, API routes, repo setup, migrations, quotes, onboarding, reports.

## Should this exist?

A [review](https://github.com/feuersteiner/agent-recipes/issues/7) found the MVP overlaps scaffdog, Plop, Hygen, Copier and Nx.
Agent Skills already bundle prose, templates and scripts. `npx skills` installs and pins them.
What survives: data-only recipes, safe to install and small enough to review.
Proposal: a thin renderer in a skill, kept only if it wins a head-to-head test.

## Open questions

- Build it at all? Rename snippet to recipe in names and paths?
- Fail on existing files, or skip them so agents can retry?
- Keep model steps and the library, which the review would cut?

[Discord](https://discord.gg/E7hsgN7pdW) · [MIT license](LICENSE)
