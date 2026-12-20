---
title: "HTTP API"
description: "The askld HTTP API — running queries, the response envelope, result limits, and the pagination endpoints that fetch what the caps withheld"
weight: 210
---

`askld` serves one query endpoint and three pagination endpoints. Everything a
client needs is JSON over plain HTTP; the examples below run against a
[local deployment](/docs/local-deployment), where the API listens on
`localhost:3002`.

## POST /query {#query}

Runs an Askl query. The request body is the query text, sent as
`text/plain`:

```sh
curl -X POST 'http://localhost:3002/query' \
  --data-binary 'mod("amdgpu") { func { "drm_dev_enter" } }'
```

### Query parameters {#query-parameters}

| Parameter | Default | Meaning |
|---|---|---|
| `limit` | server `--max-result-symbols` (100) | Max distinct symbols **per statement**. Every statement gets this budget for itself — a named statement's results are never squeezed out by another statement's fan-out. Overridden per statement by [`limits(symbols=)`](/docs/syntax#result-limits). `0` = unlimited. |
| `detail` | `full` | `skeleton` returns the graph's structure only — nodes, edges, containment — and leaves instances and call sites to the pagination endpoints; `full` inlines them. The UI asks for `skeleton`; one-shot consumers such as the MCP server take `full`. Any other value is a 400. |
| `projects` | all indexed projects | Comma-separated project names to make visible; an unknown name is a 400. See [narrowing the request](/docs/syntax#project-project-filter). |
| `format` | `json` | `json`, `markdown` (a rendered report instead of the graph), or `explain` (plain text in two blocks: `== IR ==`, what the query determines — every statement with its record, the conditions and operands, one line per core — then `== execution ==`, what happened on the database in the order it happened — `limits:`, `budgets:`, `preparation:`, for each top-level statement its start (`materialise:`, `probes:`, `counts:`, `placement:`, `own reads:`) and its reads (`reads of %n:`, with `compiled:` for a core read in one read and `optional statements:`), `results:`, `after the statements:`, `answer:`, `warnings:` or `error:`; `sections=ir` gives the IR block only, and `legend=true` adds a `legend:` section naming every token printed with its meaning). How to read it: [Reading an Explanation](/docs/explain). |
| `projection` | `signature` | Markdown only: `names`, `signature`, or `body` — how much source rides along. |
| `sections` | `all` | Explain only: `ir` (the `== IR ==` block alone, computed from the query without running it; a query that does not parse or is refused is its `error:` alone) or `all` (the whole explanation: the query, the IR block, then the execution block, and `error:` for a query that failed). Any other value is a 400. |
| `legend` | `false` | Explain only: `true` ends the explanation with a `legend:` section, one line per token the explanation printed, each with its meaning (see [the legend](/docs/explain#legend)); `false` prints none. A query refused before its IR printed no token and gets no legend; a query that failed while executing has its legend after its `error:`. Any other value is a 400. |
| `listing` | server `--listing-cap` (100) | Max rows in any single per-node listing: instances per node and distinct out-edges per node. `0` = uncapped. Overridden per statement by the word [`limits()`](/docs/syntax#result-limits). |

The markdown report prints each symbol as `label  (type)  path:line` and, under
it, what it relates to. A pair is drawn once, with every relationship it has,
one mark each: `▸` contains, `→` refers to, `↦` declares (a macro and what its
invocation declared), `⇢` holds (a dispatch slot and a function stored in it).
A file and a function it contains and calls into is `▸,→`; the report does not
pick one. The marks used are named in a legend line under `# Results`. Where
the index states what a reference does, the words follow the type:
`→ handler  (func, takes)`, from `calls`, `writes`, `takes` (a function's
address) and `reads` (the value of data or of a field). No word means nothing
is stated, not "not called". The marks and the words are also what a query
asks by: `has`, `refs`, `declares`, `holds`, `calls`, `writes`, `takes`
([Relationship Words](/docs/syntax/#relationship-modifiers)). A symbol with several
definitions (C has one `DEVICE_NAME` per driver, and one symbol for the name)
is shown at the one nearest to whoever led to it, marked
`(1 of 47 definitions)`: the definition in the file that refers to it, else
the one sharing the most directories with that file. Where no file matches,
nearest is a guess.

`listing` is an *assembly* cap: it bounds what one response carries, never
which symbols the query finds. Anything it trims is reported as truncated and
can be fetched with the [references](#references) and [instances](#instances)
endpoints. Setting `limit` and `listing` to `0` restores the full payload —
at the risk of hitting the 1 MB response ceiling on hub-heavy queries.

### Response envelope, `detail=full` {#response}

The answer of `POST /query?listing=2` to
`project("linux") "vfs_read" { "rw_verify_area" }` on the kernel, with the
second node and the self-edge cut short:

```text
{
  "nodes": [
    {
      "id": "416611880051",            // symbol id, string-encoded
      "label": "rw_verify_area",
      "symbol_type": "Function",       // what the symbol is
      "folded": false,                 // true: not listed by default
      "symbol_instances": [            // up to `listing` entries
        {
          "id": "129176019",
          "symbol": "416611880051",
          "object_id": "1565816",      // the file: see `objects`
          "project_id": "97",
          "symbol_type": "Function",
          "instance_type": "declaration",
          "start_offset": 101723,      // bytes
          "end_offset": 101785,
          "line": 3086                 // of `start_offset`, counted from 1
        },
        {
          "id": "137572714",
          "symbol": "416611880051",
          "object_id": "1603393",
          "project_id": "97",
          "symbol_type": "Function",
          "instance_type": "definition",
          "start_offset": 11802,
          "end_offset": 12453,
          "line": 453
        }
      ],
      "query_statements": [            // which statements selected it:
                                       // each by the range of its words,
                                       // without braces or blanks
        { "start": 30, "end": 46, "text": "\"rw_verify_area\"" }
      ],
      "instances_truncated": true,     // the list was capped at 2
      "total_instances": 3             // its instances in this answer,
                                       // before the list was capped
    },
    {
      "id": "416611879755",
      "label": "vfs_read",
      ...                              // one instance: the definition
      "instances_truncated": false,
      "total_instances": 1
    }
  ],
  "edges": [                           // one entry per (from, to) pair
    {
      "from": "416611879755",
      "to": "416611880051",
      "occurrence_count": 1,           // call sites of this pair in the result
      "from_objects": ["1603393"],     // files the call sites live in
      "kinds": ["calls"]               // what the references state they do
    },
    ...
  ],
  "has_edges": [],                     // containment, one container per child
  "objects": [                         // only files the payload references
    { "object_id": "1603393", "path": "/linux/fs/read_write.c", "project_id": "97" },
    { "object_id": "1565816", "path": "/linux/include/linux/fs.h", "project_id": "97" }
  ],
  "warnings": [],                      // e.g. "at least N symbols in `X`:
                                       // …" (see below)
  "truncated": false,                  // some statement has more symbols
                                       // than its budget (a warning says
                                       // which, and how many)
  "total_symbols": 2,                  // distinct symbols before capping
  "edges_truncated": []                // node ids whose out-edge listing was
                                       // capped — fetch the rest per node
}
```

A response whose reads were cut also carries `"incomplete": true`; the
field is absent when false.

Field notes:

- `truncated` / `total_symbols` — the symbol budget (`limits(symbols=)`)
  applies per statement; `truncated` is true when **any** statement has
  more symbols than its budget. Each such statement says so in
  `warnings`, at its words and with its own counts:
  ``100 of 541 symbols in `dir` are shown — narrow with `hide(...)` ``
  ("of at least 541" when a read was cut as well). The sentence offers
  only the ways that can still narrow that statement: a type word,
  `hide(...)` or `project(...)` when the statement holds none yet, fewer
  hops when a hop reaches it; `dir` in `dir { "kmalloc" }` under
  `context project("linux")` already has its type and its project. The Report prints the same
  sentence, because it prints the warnings. Within a statement, the
  symbols shown are the first by `(path, offset, id)` among those it
  kept; when its read was cut, which symbols it kept can differ between
  runs.
- `incomplete` — a limit cut the answer while it was being computed, and
  a warning says in which statement. The two flags are different facts.
  `truncated` alone: every symbol was found, the response shows the first
  of them, and a larger `limits(symbols=)` shows more. `incomplete`: the
  rest were never read, `total_symbols` is how far the reading got, and
  the fix is a narrower query.
- `edges` — an edge is a relationship between two *symbols*; its call
  sites are detail nobody reads until the edge is opened, so `/query`
  ships one entry per pair with a count, and the
  [edge occurrences endpoint](#edge-occurrences) pages the sites.
- `edges_truncated` — symbols whose *distinct out-edge* listing was
  capped by `listing`. The [references endpoint](#references) pages every
  edge. Call sites are never capped.
- `symbol_type` / `folded` — per node, from the symbol itself, so a node
  that ships no instances still says what it is. `folded` marks a symbol a
  macro generated for itself: it is [not listed by default](/docs/c-indexing/#folding),
  and is in the answer because the query named it or asked for `unnest`.
- `line` — per instance, the line `start_offset` is on: the number the
  markdown report prints after the path. It is absent where the file's
  content is not stored. Only this full answer carries it; the paged
  listings give offsets.
- `instances_truncated` / `total_instances` — per node.
  `total_instances` is how many instances of the symbol this answer holds,
  before the list is capped, not the symbol's total in the index;
  `instances_truncated` says the list was capped. In
  `dir("drivers/hwmon") { func("init_module") }` the node `init_module`
  lists 100 instances and says `total_instances: 226`, the instances of
  `init_module` in that directory; the symbol has 9,714 in the whole
  kernel, the `total` the [instances endpoint](#instances) gives. The kept
  instances are ordered so real code instances (definitions,
  declarations) come before directory-like ones (sentinel, containment);
  a truncated list never misrepresents what kind of symbol a node is.
  The instances endpoint pages the rest.
- `warnings` — each has a `message` and the `location` of the statement
  it is about. A name that matched nothing may carry `suggestions`:
  query text that would match, to type in its place — the same name under
  the type it exists as (`data("module_mutex")`, `file("/src/a.c")`), or
  the nearest existing names for a typo. `name_exists` says the name is
  real and a test, a hiding word or a scope excluded it.

  A statement whose read stopped at its limit says so in one of two ways.
  When symbols may be missing it carries ``at least N symbols in
  `<statement>`: the read that found them stopped at its limit, so each is
  a true match and there may be more. Narrow it with …``, or ``none found
  in `<statement>` within the read's limit; there may be some`` when it
  kept no row; a `search` says ``at least N matches in `search(…)`: …``.
  When every symbol was found but not every instance of them was read, it
  carries ``all N symbols in `<statement>` are here, but not every
  instance of them was read: …``. Either way the fix is a narrower query,
  not pagination. See
  [Result limits and truncation](/docs/syntax#result-limits).

### The skeleton, `detail=skeleton` {#skeleton}

The graph a client lays out is which symbols are in the result and how they
relate; everything else is detail it fetches when a node or edge is opened.
The skeleton ships exactly that:

```text
{
  "nodes": [
    {
      "id": ...,                 // one node per containment context (below)
      "symbol_ids": [ ... ],     // the raw symbol id(s), for the detail endpoints
      "label": ...,
      "symbol_type": ...,        // "function", "module", ...
      "folded": ...,             // not listed by default (macro-generated)
      "is_directory": ...,       // from the symbol type: module, directory, file
      "instance_count": ...,     // instances in THIS result — not a total
      "parent_symbol": ...,      // the containment context, or null
      "query_statements": [ ... ]
    }, ...
  ],
  "edges": [ { "from", "to", "from_symbol", "to_symbol", "occurrence_count" }, ... ],
  "has_edges": [ { "parent", "child" }, ... ],
  "warnings": [ ... ], "truncated": ..., "total_symbols": ..., "edges_truncated": [ ... ]
}
```

- There are no instances, no `objects` map and no `total_instances`: the
  [instances endpoint](#instances) returns the exact total when a node is
  opened, and every detail row carries its own path. On
  `mod("amdgpu") { func }` this took the response
  from 160 KB to 50 KB.
- A symbol under several containers renders as one node per containment
  context. The server does that split: such node ids are
  `<symbol>\0<context>`, `symbol_ids` keeps the raw symbol, and
  `parent_symbol` names the context — pass it as `?parent=` to page that
  node's instances alone. Containment edges are rebuilt between the
  splits; reference edges route to the split whose files hold their call
  sites.

## GET /v1/symbol/{id}/references {#references}

Pages the references **out of** a symbol — what a node listed in
`edges_truncated` calls for. Rows come in the engine's own
`(from_instance, ref)` unit, so fetched rows are exactly the edges the
cap withheld.

```sh
curl 'http://localhost:3002/v1/symbol/12890223412/references?limit=2'
```

```text
{
  "kind": "refs",
  "rows": [
    {
      "to_symbol": "12885652740",
      "to_symbol_name": "cgs_device",
      "to_instance_id": "28021338",
      "from_instance_id": "28021318",
      "object_id": "206420",
      "path": "/linux/drivers/gpu/drm/amd/acp/acp_hw.c",
      "project_id": "linux",
      "start_offset": 1399,
      "end_offset": 1409
    }, ...
  ],
  "next": "28021318:43631875",
  "count": 1000,
  "count_capped": true
}
```

| Parameter | Default | Meaning |
|---|---|---|
| `kind` | `refs` | `refs` — references out of the symbol; `has` — instances it contains. |
| `after` | — | The previous page's `next` value, passed back verbatim (an opaque keyset cursor). |
| `limit` | 50 | Rows per page (max 500). |
| `projects` | all | Same narrowing as `/query`. |

- `next` is `null` when the listing is exhausted. Cursors are stable:
  pages are disjoint and every row appears exactly once.
- `count` is **capped** at 1000: `count_capped: true` reads as
  "at least `count`". An exact out-edge total for a hub node would cost
  an unbounded scan, so it is never computed.
- References written inside a macro's body are included like any other;
  a macro use is itself a reference, not an instance.
- A page may occasionally carry fewer than `limit` rows: a
  self-reference (the referenced symbol's only instance *is* the caller)
  is not an edge the engine draws, so it is dropped from the rows while
  still advancing the cursor.

## GET /v1/symbol/{id}/instances {#instances}

Pages a symbol's instances — what a node with `instances_truncated`
calls for.

```sh
curl 'http://localhost:3002/v1/symbol/12890223412/instances?limit=5'
```

```text
{
  "rows": [
    {
      "id": "28021318",
      "instance_type": "containment",
      "object_id": "206420",
      "path": "/linux/drivers/gpu/drm/amd/acp/acp_hw.c",
      "project_id": "linux",
      "start_offset": 0,
      "end_offset": 1724
    }, ...
  ],
  "next": "206420:1724:28021318",
  "total": 931
}
```

| Parameter | Default | Meaning |
|---|---|---|
| `after` | — | The previous page's `next`, passed back verbatim (an opaque `object:offset:id` cursor). |
| `limit` | 50 | Rows per page (max 500). |
| `parent` | — | A containing symbol's id: list only the instances inside it — the node a skeleton split under that `parent_symbol`. Absent, every instance of the symbol. |
| `projects` | all | Same narrowing as `/query`. |

- `total` is **exact** — unlike edge counts, a per-symbol instance count
  is bounded by the symbol's own size.
- Pages come in display order — `(file, offset, id)`, the order the UI
  shows — so each page appends where the previous one ended. With
  `parent`, the pages of all contexts together are the symbol's whole
  instance set, with no overlap.

## GET /v1/edge/{from}/{to}/occurrences {#edge-occurrences}

Pages one edge's call sites — what the UI opens for an edge whose
`occurrence_count` is above one.

```sh
curl 'http://localhost:3002/v1/edge/12890223412/12885652740/occurrences?limit=2'
```

```text
{
  "rows": [
    {
      "ref_id": "43631875",
      "from_instance_id": "28021318",
      "object_id": "206420",
      "path": "/linux/drivers/gpu/drm/amd/acp/acp_hw.c",
      "project_id": "linux",
      "start_offset": 1399,
      "end_offset": 1409
    }, ...
  ],
  "next": "206420:1399:43631875"
}
```

| Parameter | Default | Meaning |
|---|---|---|
| `after` | — | The previous page's `next`, passed back verbatim. |
| `limit` | 50 | Rows per page (max 500). |
| `projects` | all | Same narrowing as `/query`. |

- Rows come in display order `(file, offset, ref id)`, so pages append
  contiguously. There is no count: the edge's `occurrence_count` in the
  `/query` response already is one.
- `kinds` says what this occurrence does to the target, in the words a
  query asks by: `calls`, `writes`, `takes`, `reads`, `declares`, `holds`.
  The field is absent where the index states nothing.
- `witness` says where a relation happened. A `declares` or `holds` row
  lies on the declaration of its source: the field in its header, the
  macro's name in its `#define`. That is the same place for every function
  a slot holds, so the row also names one place in the code that made it
  so, and how many there are:

  ```text
  {
    "path": "/linux/include/linux/fs.h",           // the field `read`
    "start_offset": 58801,
    "end_offset": 58865,
    "kinds": ["holds"],
    "witness": {
      "object_id": "...",
      "path": "/linux/drivers/char/ipmi/bt-bmc.c", // `.read = bt_bmc_read`
      "start_offset": 7135,
      "end_offset": 7155,
      "sites": 1
    }, ...
  }
  ```

  The witness is the first such place in file order (path, then offset)
  and `sites` counts them all. In C it is the store (`.read = bt_bmc_read`)
  or the macro invocation (`DEFINE_MUTEX(module_mutex)`); in Go, the
  expression that hands a value over where the interface is expected
  (`return &Job{}`). A reference has no `witness`: its own range is where
  it happened. A relation from an index that names no place has none
  either.

## GET /v1/language {#language}

The words of the language and the grammar an editor highlights it with, as
the engine that answers has them. No parameters, no authentication.

```jsonc
{
  "words": [                           // every word a query can write,
    { "text": "func",  "kind": "type" },          // with its kind
    { "text": "calls", "kind": "relationship" },
    { "text": "where", "kind": "set" },
    ...
  ],
  "monarch": { ... }                   // a Monaco Monarch definition
}
```

- `words` — the engine's one list. A word's `kind` is what it is in the
  language: `type`, `project`, `package` and `relationship` (tests of that
  kind), `source`, `hiding`, `statement`, `logical`, `set`, `layerLiteral`.
  Names, values (`true`, `false`) and labels are not words.
- `monarch` — a [Monarch](https://microsoft.github.io/monaco-editor/monarch.html)
  language definition as plain JSON (regular expressions as strings). Its
  word arrays (`typeWords`, `relationshipWords`, …) are filled from the
  list above, so an editor that loads it colours exactly the words of the
  engine it talks to. The web app loads it at start and keeps no grammar of
  its own; until it arrives the text is uncoloured.

## Server configuration {#configuration}

Each cap has a CLI flag and an environment variable; per-request query
parameters override the server default. Set the env vars in
`compose.local.yaml` the same way as `ASKL_MAX_UPLOAD_BYTES` (see
[Local Deployment](/docs/local-deployment)).

| Flag | Env | Default | Bounds |
|---|---|---|---|
| `--max-result-symbols` | `ASKL_MAX_RESULT_SYMBOLS` | 100 | distinct symbols per statement |
| `--listing-cap` | `ASKL_LISTING_CAP` | 100 | rows per per-node listing (instances, distinct out-edges) |
| `--probe-cap` | `ASKL_PROBE_CAP` | 1000 | discovery-read safety cap (see [Planning](/docs/design/planning#configuration)) |

`0` disables the corresponding cap. Per statement, the word
[`limits(symbols=N, listing=M)`](/docs/syntax#result-limits) overrides
these defaults for the statement it is written on; on a `context` line it
holds for every statement of the line's block. The design rationale — why
discovery caps warn while assembly caps paginate — is in
[Bounded Results](/docs/design/bounded-results).
