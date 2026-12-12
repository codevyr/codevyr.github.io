---
title: "Bounded Results"
description: "Why no read returns too much data at any level — the read cap and what a cut read says, the per-statement symbol cap, the listing cap, and the pagination channel that recovers what a response withheld"
weight: 130
---

Every query the engine runs is bounded twice: once while *discovering*
which symbols answer the query, and once while *assembling* the response
that carries them. This page states the law that keeps the two apart,
because they fail differently: a discovery bound threatens completeness
of the answer, an assembly bound only completeness of a listing. The
engine treats them accordingly — a cut read says what may be missing, a
capped listing is marked and paged. Neither ever shows a false row.

The page assumes [Planning from Measured
Cardinality](/docs/design/planning) and [Executing a
Query](/docs/design/evaluation). Here we care about what happens when a
bound is *hit*.

## 1. Discovery: the read cap {#two-kinds}

**Every read that keeps a statement's rows counts symbols.** A statement's
own read, a probe, a compiled core's rows of each statement, the derive
of an optional statement and a leaf tested per row all keep the rows of at
most \(k\) symbols — the read cap, 1,000 by default (`--probe-cap`) —
every row of each, and at most \(10k\) rows in all. Each is written with a
`LIMIT` one past what it may keep, so the rows it returns say whether it
stopped short. A walk is bounded the same way by its budget
([Planning §7](/docs/design/planning/#budgets)). A read comes back in one
of three states:

| Outcome | When | What is missing |
|---|---|---|
| whole | within the cap in symbols and the row budget | nothing |
| cut | more symbols than the cap, or a walk past its budget | symbols |
| in part | every symbol within the cap, rows past the row budget | instances of some symbols |

**A cut read is a lower bound.** It is cut only by leaving rows out, so
every row it keeps is a true row of the answer
([Executing a Query §5](/docs/design/evaluation/#true-rows)). It is used
all the same: a statement that was not read whole is fused into its
neighbour's read as a test, a cut stage or label is bound into the core's
read as a test of its rows, and every statement of a core that took a cut
input is itself a lower bound. Which rows a cut read keeps is not ordered,
and can differ between runs.

**A cut statement says so**, in one sentence, naming the statement and
counting what the read kept, never a total: counting the true size would
cost the very scan the cap exists to avoid.

```text
at least 1001 symbols in `func`: the read that found them stopped at its limit, so each is a true match and there may be more. Narrow it with a name or glob, a type filter, `hide(...)`, `project(...)`, or fewer hops
```

A read that kept nothing says ``none found in `X` within the read's
limit; there may be some``. A read in part says ``all N symbols in `X`
are here, but not every instance of them was read: the read stopped at its
limit of rows, so a line from an instance it left out may be missing.
Narrow it with …`` (with one symbol: ``the 1 symbol in `X` is here, but
not every instance of it was read: …``). The response is then marked
`incomplete`, and its counts are lower bounds
([Result limits and truncation](/docs/syntax#result-limits)).

**Telling "in part" from "cut" costs a look, and the look is bounded.** A
read past its row budget with every symbol within the cap reads the step
that ran past it once more, for a row of a symbol it did not keep: none
found, it is in part; one found, it is cut. That look is read to twice the
row budget (20,000 rows at the default cap). A look that reaches its limit
without deciding has settled nothing, and the read says the coarse
outcome, "at least N symbols", which is always true. The checks the
engine adds to an answer — the notices, and the check behind the note that
names `symbol` — are bounded the same way.

## 2. Assembly: the symbol cap {#result-budget}

Once the statements are read, the answer shows at most a number of
symbols **per statement**: the symbol cap, 100 by default
(`--max-result-symbols`, `?limit=`, or `limits(symbols=)` on the
statement). A statement shows the first of the symbols it kept by
`(path, offset, symbol id)`, a symbol's key being its least
`(path, start offset)` over its instances, and a symbol shown by any of
its statements is shown. The cap is per statement, so a dedicated anchor
is never evicted by a neighbouring statement's fan-out. The answer's
edges and containment are read among the shown symbols only. A query of
\(k\) statements can therefore show up to \(k\) times the cap.

This is assembly, not discovery: it never narrows what a statement
selects. Hitting it sets the response's `truncated` flag and never a
warning; a larger `limits(symbols=)` shows more. On a statement whose
read was cut, the cap chooses among the rows the read kept, so which
symbols it shows can differ between runs as those rows do.

## 3. Assembly: per-node listings {#render-caps}

One `listing` cap (`--listing-cap`, default 100; `0` disables) bounds the
rows in every per-node listing:

- **instances per node.** A node's list of instances is capped for
  payload; one kernel module has 931 instances. Real code instances sort
  before sentinel and containment ones, so a truncated list never
  misrepresents what kind of symbol a node is. `total_instances` is how
  many instances of the symbol the answer holds, before the list is
  capped; the symbol's own total stays with the instances endpoint.
- **distinct out-edges per node.** Read as a windowed SQL `LIMIT`
  (`row_number() OVER (PARTITION BY from_instance_id …)` with a `+1`
  sentinel), sized to the largest `listing` any statement asks for; each
  node is then trimmed to its own.

Hitting either sets a marker — `instances_truncated` on the node,
`edges_truncated` in the response — and never a warning. An edge's call
sites are not a listing: `/query` ships one edge per `(from, to)` pair
with its `occurrence_count`, and the edge endpoint pages the sites. In
`detail=full` a file entry ships only if a kept call site or a kept
instance refers to it; the skeleton has no objects map, and every detail
row carries its own path.

The `listing` cap, like the symbol cap, is set per statement by the
[`limits()`](/docs/syntax#limits-verb) verb, on its statement or, on a
`context` line, for every statement of a block; the server flag is only
the default.

## 4. The pagination channel {#pagination}

What assembly withheld, three endpoints recover per node and per edge
([HTTP API](/docs/api#references)):

- `GET /v1/symbol/{id}/references` pages the references out of a symbol
  in the engine's own `(from_instance, ref)` unit — the same containment
  rule and target choice edge discovery uses, so fetched rows are
  exactly the withheld edges. Source instances are walked in id order,
  each one's references via a lateral in ref-id order, so the plan is an
  incremental sort that stops at `limit+1` rows.
- `GET /v1/symbol/{id}/instances` pages a symbol's instances in display
  order — a keyset over `(object, offset, id)`, so pages append where the
  UI shows them — with an exact total, optionally scoped by `?parent=` to
  one containment context: a symbol split across several containers is
  paged one context at a time, and the contexts partition its instances.
- `GET /v1/edge/{from}/{to}/occurrences` pages one edge's call sites in
  display order `(file, offset, ref id)`. An edge *is* a `(from, to)`
  pair, so this is its own listing rather than a filter over the whole
  references stream.

Cursors are keyset, opaque, and honest about scan position: a row the
response filters out (a self-reference has no target instance and the
engine draws no such edge) still advances the cursor, or a page boundary
landing on one would end pagination early with rows remaining.

Counts differ by kind, deliberately. An instance total is exact — one
index-driven count bounded by the symbol's own size. An edge count is
**capped** ("1000+"): exact out-edge totals for a hub node cost the
unbounded scan this whole design avoids.

## 5. Truncation and the caches {#caches}

A `search` that stops at its own per-project limit persists a
`truncated` bit on the layer it populates, and the warning is
*reconstructed* from that bit on every cache hit — a cached truncated
result warns like a fresh one (see [Search § Truncation
semantics](/docs/design/search#truncation-semantics)). The SQL result
cache is unaffected by assembly caps: pagination pages bypass it, since
a page is poor cache currency.

## 6. Configuration {#configuration}

| Flag | Env | Default | Bounds |
|---|---|---|---|
| `--probe-cap` | `ASKL_PROBE_CAP` | 1000 | the read cap and the probe cap, in symbols (§1); rows at 10 times it |
| `--max-result-symbols` | `ASKL_MAX_RESULT_SYMBOLS` | 100 | symbols shown per statement (§2) |
| `--listing-cap` | `ASKL_LISTING_CAP` | 100 | rows per per-node listing: instances, distinct out-edges (§3) |

`0` disables the corresponding cap. Per request, `?limit=` (symbols) and
`?listing=` override for one response; per statement, the
[`limits(symbols=N, listing=M)`](/docs/syntax#limits-verb) verb overrides
them, on its statement or, on a `context` line, for every statement of a
block. An explanation prints the caps in force under `limits:`.

## Where to read more {#where-to-read-more}

- [Planning from Measured Cardinality](/docs/design/planning) — the
  probes and the budgets of each read.
- [Executing a Query](/docs/design/evaluation) — where a cut read is
  used, and why its rows are true.
- [Layers and layer operations](/docs/design/layers) — where the
  `truncated` bit lives.
- [HTTP API](/docs/api) — the wire format of everything above.
