# Grove language — quick reference

A concise, practical subset of the Grove DSL for building Manzano apps. This covers the
80% you need to get going. It is **not** the full spec — for anything not here (child
records, invariants, upcasts/versioning, authorization hooks, cross-module joins, agent
DSL), consult the authoritative sources rather than guessing:

- Grove LLM cheat sheet: https://docs.manzano.studio/llm-reference/cheat-sheet
- Full language design: `LANGUAGE_DESIGN.md` in the grove repo (https://github.com/manzanohq/grove)

All snippets below are real, current Grove syntax.

## Contents
- [Project model](#project-model)
- [Types](#types)
- [Modules](#modules)
- [Area 1 — record / events / actions (the data + behavior core)](#area-1)
- [Queries (gsql)](#queries)
- [Routes (HTTP + directory-based routing)](#routes)
- [Area 2 — workflows, activities, triggers](#area-2)

## Project model

```
grove.toml                         # project_id = "my-app"
modules/<name>/module.grove        # one module per dir; starts with `module <name>`
apps/<app>/api/<name>/route.grove  # HTTP surface for app <app>
```

A module may span multiple `.grove` files in its dir (e.g. `module.grove` +
`workflow.grove`), each starting with the same `module <name>` header.

## Types

Scalars: `Int`, `Decimal`, `Bool`, `String`, `Id`, `Date`, `Time`, `DateTime`,
`Duration` (number + `s`/`m`/`h`/`d`, e.g. `5m`), `Epoch`.

Composites: `List<T>` (or `[T]`), `Map<K,V>` (key `String`/`Int`/`Id`; bare `Map` =
`Map<String, Value>`), `T?` (optional), `type Name { ... }` (named object), `enum Name { a, b }`.

`Value` is the boundary type for untyped external data (`input.body.*`, data-block
results). Field access on it is null-safe; coerce explicitly with `.toInt()` etc. It
can't be used in user-declared types.

```grove
type Address { street: String; city: String; zip: String }
enum Status { open, in_progress, done }
```

## Modules

```grove
module todos
```
Everything (records, events, actions, queries, workflows, triggers) lives inside a module.

<a name="area-1"></a>
## Area 1 — record / events / actions

The core pipeline is **action → event → record**: an `action` validates input and `emit`s
`event`s; events are applied to update the single `record` (the module's aggregate). Event
payload fields project onto matching record fields by name (so an event field `status`
updates `record.status`).

```grove
record {
    kind "tod"                       # required short kind tag for the aggregate
    title: String
    status: String = "open"          # fields may have defaults
    triaged: Bool = false
}

event created { title: String; status: String }
event status_changed { status: String }
event triaged { triaged: Bool }

@create                              # marks the action that creates the aggregate
action create {
    title: String                    # action params (accessed as params.title)
    apply {
        emit created {
            title: params.title
            status: "open"
        }
    }
}

action mark_done {
    apply { emit status_changed { status: "done" } }
}
```

- One `record` per module; `kind "<tag>"` is required.
- `@create` marks the creating action; other actions operate on an existing aggregate
  (the target id is supplied by the caller — see routes).
- Inside `apply`, `params.*` are the action inputs; `emit <event> { field: expr }` records
  a state change.
- Other Area-1 constructs (consult the cheat sheet for syntax): `validate { <bool expr> }`
  for input rules, `invariants`, `state <field> { A -> B on event }` state machines,
  versioning/`upcast`, and child records.

<a name="queries"></a>
## Queries (gsql)

Reads use `query` blocks with a SQL subset (`gsql`) over the materialized record table
(named after the module):

```grove
query list_todos {
    gsql {
        SELECT id, title, status, triaged FROM todos ORDER BY created_at DESC
    }
    output: List<Object>
}
```

Common columns are available including `id`, your record fields, and `created_at` /
`updated_at`. For parameters, joins, and the full gsql subset, see the cheat sheet.

<a name="routes"></a>
## Routes (HTTP + directory-based routing)

`route.grove` exposes actions/queries over HTTP. A route file's location under
`apps/<app>/api/<path>/route.grove` maps to a URL path (**directory-based routing**), and
each `GET`/`POST` block becomes an endpoint. A bare `GET { }` (no name) is the directory's
root route — useful for server-rendering a page.

```grove
module todos_api

route {
  GET list {                         # GET /api/todos/list
    data records { query todos.list_todos { } }
  }

  POST create {                      # POST /api/todos/create
    data result {
      invoke todos.create { title: input.body.title }
    }
  }

  POST mark_done {                   # POST /api/todos/mark_done
    data result {
      invoke todos.mark_done { id: input.body.id }   # id targets the aggregate
    }
  }
}
```

- `query <mod>.<name> { <args> }` runs a read; `invoke <mod>.<action> { <args> }` runs an
  action. Non-`@create` actions take an `id` to target an existing aggregate.
- `input.body.*` is the request body (`Value` type — null-safe, coerce as needed).
- **SEO path:** a `GET { }` that `invoke`s a `render` returns server-rendered HTML at the
  directory's URL; enhance with Unpoly on the client. (Default apps don't need this — a
  Svelte SPA calling these JSON routes is the norm.)

<a name="area-2"></a>
## Area 2 — workflows, activities, triggers

For durable/async work, define an `activity` (a unit that invokes actions/queries), a
`workflow` (a graph of nodes/edges), and a `trigger` (fires a workflow from an event).
Workflows run on the configured orchestrator (in-process under `manzano dev`).

```grove
module todos

activity Triage v1 {
    data result {
        invoke todos.mark_triaged { id: input.todo_id }
    }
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
} with {
    id: event.meta.id
    on_conflict: "skip_if_running"
}
```

- Activities/workflows are versioned (`v1`). A `workflow` declares `input`/`output` shapes,
  an optional `timeout` (a `Duration`), and a graph of `node`s connected by `edge`s
  (`input` and `output` are the implicit start/end nodes; edge bodies pass fields forward).
- A `trigger` reacts to an event (`from <mod>.<event>`); in the trigger body, `event.*` is
  the payload and `event.meta.*` carries metadata (e.g. `event.meta.id` = the aggregate id).
  `with { id, on_conflict }` controls de-duplication.

For scheduled triggers (`schedule`/cron), services, and richer node types, see the cheat sheet.
</content>
