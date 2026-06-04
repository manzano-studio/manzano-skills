# manzano-skills

A [Claude Code](https://code.claude.com) plugin from **Manzano Studio** that teaches an AI
coding agent how to build applications on [Manzano](https://docs.manzano.studio) — the
platform around the Grove DSL.

Once installed, the agent automatically knows the right way to build a Manzano app: how to
install and run the CLI, how a project is laid out, and the platform's UI conventions — so
you get idiomatic Manzano apps instead of guesses.

## Install

**Inside a Claude Code session** (slash commands):

```text
/plugin marketplace add manzano-studio/manzano-skills
/plugin install manzano@manzano-skills
```

**Or from the terminal** (`claude` CLI):

```bash
claude plugin marketplace add manzano-studio/manzano-skills
claude plugin install manzano@manzano-skills
```

The skill activates automatically in a new session whenever you're working on a
Manzano/Grove project (it also fires when it sees a `grove.toml`, `.grove` files, or
`manzano dev`, even if you don't say "manzano").

### Verify

```bash
claude plugin list                 # should list  manzano@manzano-skills
claude plugin details manzano      # shows the skill + its token cost
```

### Update / uninstall

```bash
claude plugin update manzano
claude plugin uninstall manzano
```

## What's included

### Plugin: `manzano`

- **`manzano`** skill — installs/runs the `manzano` CLI (`brew`), scaffolds and runs a
  project (`manzano init`, `manzano dev`), explains the project layout, and encodes the
  platform's defaults:
  - **UI components:** `@manzanohq/components` (`mz-*` web components)
  - **App framework:** Svelte / SvelteKit (Svelte 5 runes) — not React
  - **SEO:** server-rendered directory-based routing + [Unpoly](https://unpoly.com); Svelte SPA otherwise

  Bundled references (loaded on demand, so they don't cost tokens until needed):
  - a concise **Grove language reference** (`references/grove-language.md`)
  - **worked examples** (`references/examples.md`): a todo app backend + Svelte UI, an
    auto-triage workflow + trigger, and an SEO page with Unpoly

## How it works

This repo is both a **plugin** and its own **marketplace** (`.claude-plugin/plugin.json` +
`.claude-plugin/marketplace.json`), so the two install commands above are all you need — no
separate registry. Skills follow the open
[Agent Skills](https://code.claude.com/docs/en/skills) standard (a `SKILL.md` with
frontmatter), and use progressive disclosure: only the short description sits in context
until the skill is relevant, then the body (and references, as needed) load on demand.

## Links

- Manzano + Grove docs: https://docs.manzano.studio
- Grove LLM cheat sheet: https://docs.manzano.studio/llm-reference/cheat-sheet
- Manzano web components: https://github.com/manzanohq/manzano-components
- Unpoly: https://unpoly.com
