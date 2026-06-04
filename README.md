# manzano-skills

Claude Code plugin marketplace from **Manzano Studio** — skills that help an AI coding agent
build applications on [Manzano](https://docs.manzano.studio) (the platform around the Grove DSL).

## Install

```text
/plugin marketplace add manzano-studio/manzano-skills
/plugin install manzano@manzano-skills
```

That's it — the skills activate automatically when you're working on a Manzano/Grove project.

## What's included

### Plugin: `manzano`

- **`getting-started-with-manzano`** — installs/runs the `manzano` CLI, scaffolds a project,
  explains the project layout, and (importantly) encodes the platform's UI conventions:
  - UI components: **`@manzanohq/components`** (`mz-*` web components)
  - App framework: **Svelte / SvelteKit (Svelte 5 runes)** — not React
  - SEO: server-rendered **directory-based routing + [Unpoly](https://unpoly.com)**

  Bundled references (loaded on demand): a concise **Grove language reference** and
  **worked examples** (a todo app backend + Svelte UI, an auto-triage workflow + trigger,
  and an SEO page with Unpoly).

## Links

- Manzano + Grove docs: https://docs.manzano.studio
- Grove LLM cheat sheet: https://docs.manzano.studio/llm-reference/cheat-sheet
- Components: https://github.com/manzanohq/manzano-components
