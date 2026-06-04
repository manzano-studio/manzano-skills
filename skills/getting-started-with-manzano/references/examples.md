# Manzano — quick examples

End-to-end, copy-pasteable examples. The Grove snippets are verified to compile and run on
current Grove via `manzano dev`. See `grove-language.md` for the syntax reference.

## Contents
- [1. A minimal todo app (backend + Svelte UI)](#ex1)
- [2. Auto-triage with a workflow + trigger](#ex2)
- [3. SEO page: directory route + Unpoly](#ex3)

<a name="ex1"></a>
## 1. A minimal todo app

Scaffold and run:

```bash
manzano init todo-app && cd todo-app && manzano dev   # http://localhost:3000
```

**`modules/todos/module.grove`** — data + behavior (record / events / actions / query):

```grove
module todos

record {
    kind "tod"
    title: String
    status: String = "open"
}

event created { title: String; status: String }
event status_changed { status: String }

@create
action create {
    title: String
    apply { emit created { title: params.title; status: "open" } }
}

action mark_done { apply { emit status_changed { status: "done" } } }
action reopen    { apply { emit status_changed { status: "open" } } }

query list_todos {
    gsql { SELECT id, title, status FROM todos ORDER BY created_at DESC }
    output: List<Object>
}
```

**`apps/main/api/todos/route.grove`** — HTTP surface:

```grove
module todos_api

route {
  GET  list      { data records { query  todos.list_todos { } } }
  POST create    { data result  { invoke todos.create    { title: input.body.title } } }
  POST mark_done { data result  { invoke todos.mark_done { id: input.body.id } } }
  POST reopen    { data result  { invoke todos.reopen    { id: input.body.id } } }
}
```

This gives `GET /api/todos/list`, `POST /api/todos/create`, etc.

**Svelte UI** (default app framework — Svelte 5 runes) using **`@manzanohq/components`**
web components. `npm install @manzanohq/components`, then `import '@manzanohq/components'`
once (e.g. in your root layout), and use the `<mz-*>` elements:

```svelte
<script lang="ts">
  import '@manzanohq/components';
  let title = $state('');
  let todos = $state<{ id: string; title: string; status: string }[]>([]);

  async function refresh() {
    todos = await (await fetch('/api/todos/list')).json();
  }
  async function add() {
    await fetch('/api/todos/create', {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ title })
    });
    title = '';
    await refresh();
  }
  $effect(() => { refresh(); });
</script>

<mz-card>
  <h1>todos</h1>
  <mz-input value={title} oninput={(e) => (title = e.target.value)} placeholder="What needs doing?"></mz-input>
  <mz-button onclick={add}>Add</mz-button>

  <ul>
    {#each todos as t (t.id)}
      <li>
        {t.title}
        <mz-badge>{t.status}</mz-badge>
      </li>
    {/each}
  </ul>
</mz-card>
```

> Use **Svelte, not React** — and the `@manzanohq/components` `<mz-*>` elements rather than
> hand-rolled buttons/inputs/cards. (Exact element names/props: see the manzano-components
> docs; the components are framework-agnostic Web Components.)

<a name="ex2"></a>
## 2. Auto-triage with a workflow + trigger

Add durable async behavior: when a todo is created, a workflow runs and flips a flag. Add
`triaged: Bool = false` to the record, a `triaged` event, and a `mark_triaged` action, then:

**`modules/todos/workflow.grove`**:

```grove
module todos

activity Triage v1 {
    data result { invoke todos.mark_triaged { id: input.todo_id } }
    apply { return { status: "triaged" } }
}

workflow TriageTodo v1 {
    input:  { todo_id: Id }
    output: { status: String? }
    timeout: 1m

    node triage = Triage v1
    edge input  -> triage { todo_id: input.todo_id }
    edge triage -> output { status: triage.status }
}

trigger on_todo_created from todos.created {
    start TriageTodo v1 { todo_id: event.meta.id }
} with { id: event.meta.id; on_conflict: "skip_if_running" }
```

Flow: `create` → `created` event → outbox → `on_todo_created` trigger → `TriageTodo`
workflow → `Triage` activity → `mark_triaged` → `triaged` event flips the record. Under
`manzano dev` the orchestrator is in-process, so it just works.

<a name="ex3"></a>
## 3. SEO page: directory route + Unpoly

When a page must be crawlable, server-render it via directory-based routing and enhance with
[Unpoly](https://unpoly.com). Put a `route.grove` at the URL's directory with a root `GET`
that returns HTML (via a `render`), and load the components + Unpoly from the CDN:

```html
<!-- the server-rendered page shell -->
<script type="module" src="https://webcomponents-cdn.manzano.live/manzano.js"></script>
<script src="https://unpoly.com/unpoly.min.js"></script>
<link rel="stylesheet" href="https://unpoly.com/unpoly.min.css">

<main>
  <mz-card>
    <h1>Products</h1>
    <!-- real, crawlable HTML rendered by the route; Unpoly swaps fragments on nav -->
    <a href="/products/42" up-target="main">View product 42</a>
  </mz-card>
</main>
```

The page is real server-rendered HTML (good for SEO); Unpoly intercepts links/forms and
swaps just the targeted fragment for an SPA-like feel. The same `@manzanohq/components`
`<mz-*>` elements work here exactly as in the Svelte app.

> For the exact `render`/HTML route grammar, check the cheat sheet and the grove example apps
> (`grove/examples/apps/*`) — directory-based routing + render is the mechanism; don't guess
> the syntax.
