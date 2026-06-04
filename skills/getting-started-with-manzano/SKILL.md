---
name: getting-started-with-manzano
description: >-
  Getting started building applications on Manzano — the platform around the Grove DSL
  (Grove is the data + behavior core: records, events, actions, queries, workflows; the
  `manzano` CLI gives you local dev, scaffolding, and deploy). Use this whenever the user
  is starting, scaffolding, running, or building a Manzano or Grove app: installing the
  manzano CLI, running `manzano dev` / `manzano init`, structuring a grove project
  (grove.toml, modules, records/actions/routes), or building the front end for a manzano
  app. ALSO use it whenever choosing UI components or a frontend framework for a
  manzano/grove app — Manzano has firm defaults (the @manzanohq/components web-component
  library; Svelte, not React; Unpoly for SEO) and you should apply them rather than guess.
  Trigger even if the user doesn't say "manzano" explicitly but is clearly working in a
  grove/manzano project (a grove.toml, .grove files, `manzano dev`, an apps/ + modules/
  layout).
---

# Getting started with Manzano

Manzano is the platform around **[Grove](https://github.com/manzanohq/grove)**. Grove is
the core: a small DSL for data-driven apps (a `record` aggregate, typed `event`s, `action`s
that validate and emit events, `query` blocks for reads, plus workflows/triggers). The
**`manzano` CLI** wraps it with a local dev server, project scaffolding, and deploy.

When helping someone build on Manzano, do the steps below and — importantly — hold the
**Conventions** at the end. They aren't loose suggestions; they're how Manzano apps are
meant to be built, and ignoring them produces apps that don't fit the platform.

## 1. Install the CLI (Homebrew)

```bash
brew tap manzano-studio/tap
brew install manzano        # already installed? use: brew upgrade manzano
manzano --version           # confirm it runs
```

CLI builds carry a ~30-day expiry stamp; if you see "this build of manzano has expired",
run `brew upgrade manzano`.

## 2. Create and run a project

```bash
manzano init my-app
cd my-app
manzano dev                 # local dev server on http://localhost:3000
```

`manzano dev` runs everything **in-process** — in-memory SQLite, in-process orchestrator —
so there's nothing else to install (no Docker, no database). Open:
- **App:** `http://localhost:3000` (app surfaces are host-routed, e.g. `http://main.localhost:3000`)
- **Dev UI / data browser:** `http://localhost:3000`

Other commands you'll reach for: `manzano test` (run Grove tests), `manzano deploy`
(Manzano Cloud), `manzano deploy --local`.

## 3. Project layout

```
my-app/
├── grove.toml                       # project config (project_id)
├── modules/<name>/module.grove      # data + behavior: record, events, actions, queries
└── apps/<app>/                      # an app surface, served at <app>.localhost:3000
    └── api/<name>/route.grove       # routes → POST /api/<name>/<action>, GET /api/<name>/<query>
```

Model the domain in Grove first: a `record` (the entity, with a `kind`), typed `event`s,
`action`s that `validate` then `emit` events, and `query` blocks (GSQL) for reads. Expose
them over HTTP from `route.grove`. The front end then talks to `/api/<name>/...`.

**Don't guess Grove syntax** — it's specific and evolves. Consult the docs and the LLM
cheat sheet (see Docs) instead of inventing record/action/route grammar.

## 4. Build the UI

Choose the approach by whether the page needs to be crawlable/SEO-friendly. In **both**
cases the components come from the same place (`@manzanohq/components`).

### Default: a Svelte app

Build application UIs with **Svelte / SvelteKit** (Svelte 5 runes). **Use Svelte, not
React.** The SvelteKit app calls the Grove API with `fetch('/api/<name>/...')`. This is the
right choice for dashboards, internal tools, and any app where SEO isn't the priority.

### When SEO matters: server-rendered HTML + Unpoly

For pages that must be indexed/crawled, server-render with Grove's **directory-based
routing**: a `route.grove` whose root `GET {}` invokes a `render` is mapped to a real URL by
its directory, returning server-rendered HTML at a clean path. Enhance navigation on the
client with **[Unpoly](https://unpoly.com)** for fast, SPA-like fragment swaps over those
real pages — you keep crawlable HTML *and* get a responsive feel.

### UI components: `@manzanohq/components` (both approaches)

Default to **`@manzanohq/components`** for all UI. They're framework-agnostic **Web
Components** (custom elements named `mz-*`, e.g. `<mz-button>`, `<mz-card>`, `<mz-combobox>`),
which is exactly why the same components drop into a Svelte app *and* into server-rendered
Unpoly HTML. Reach for these before hand-rolling anything that already exists.

```bash
npm install @manzanohq/components
```
```js
import '@manzanohq/components';   // registers the <mz-*> elements
```
Or load from the CDN (convenient for server-rendered HTML):
```html
<script type="module" src="https://webcomponents-cdn.manzano.live/manzano.js"></script>
```

Companion packages when you need them: `@manzanohq/calendar`, `@manzanohq/charts`,
`@manzanohq/theme-editor`. **Do not use `@manzanohq/react`** — Manzano apps are built with
Svelte, not React.

## Conventions (the defaults — apply these)

- **UI components:** default to **`@manzanohq/components`** (`mz-*` web components) for all UI.
- **App framework:** **Svelte / SvelteKit (Svelte 5 runes)** — not React, not `@manzanohq/react`.
- **SEO:** when it matters, server-render via Grove **directory-based routing** + **Unpoly**;
  otherwise a Svelte SPA is fine.
- **Grove syntax:** consult the docs/cheat sheet rather than guessing.

The reasoning behind these: the components are web components so one library covers every
rendering path; Svelte keeps the app aligned with the platform's own UI (and the data
browser / dev UI are Svelte); and directory-routing + Unpoly is how Manzano gets SEO without
giving up an SPA-like experience.

## Going deeper (bundled references)

Read these when you need more than the quickstart — they're written to be loaded on demand:

- **`references/grove-language.md`** — concise Grove DSL reference (types, record/event/action
  pipeline, `gsql` queries, routes + directory-based routing, workflows/activities/triggers).
  Read it before writing `.grove` files so you use real syntax instead of guessing.
- **`references/examples.md`** — complete, verified worked examples: a minimal todo app
  (backend + Svelte UI with `@manzanohq/components`), an auto-triage workflow + trigger, and
  an SEO page using directory routing + Unpoly.

These cover the common path; for the full language spec (child records, invariants,
state machines, upcasts, auth hooks, cross-module joins, scheduled triggers, the agent DSL),
defer to the cheat sheet and `LANGUAGE_DESIGN.md` rather than guessing.

## Docs

- Manzano + Grove docs: https://docs.manzano.studio
- Grove LLM cheat sheet (concise syntax reference): https://docs.manzano.studio/llm-reference/cheat-sheet
- Web components: https://github.com/manzanohq/manzano-components
- Unpoly: https://unpoly.com
