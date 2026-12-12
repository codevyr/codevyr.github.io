---
title: "Executing a Query"
description: "The reads the engine makes for each top-level statement, in order — materialise, probe, place, read the core, derive the optional statements — and why every row they show is true"
weight: 110
aliases:
  - /docs/design/execution-engine/
---

[Queries and their Meaning](/docs/design/semantics/#selections) defines
what a statement selects and keeps: the full reduction of its core, then
its optional statements derived outward. That is a specification. This
page is the procedure: the reads the engine makes, in the order it makes
them, and the argument that every row they show is a row of that
specification. How the engine decides where one read ends and the next
begins is [Planning from Measured Cardinality](/docs/design/planning);
what a read does when it reaches its limit is
[Bounded Results](/docs/design/bounded-results). Every step below is
printed by `?format=explain`, under the names used here
([Reading an Explanation](/docs/explain)).

## 1. One top-level statement at a time {#trees}

A query's top-level statements run in the order written, one after
another, each with everything nested in it (a *tree*). A label is used
only by a later top-level statement
([label ordering](/docs/syntax/#ordering-labels-reference-earlier-statements)),
and a layer a statement makes is visible to the statements after it and
never to one before it. So when a tree starts, every label it uses holds
its final rows, and nothing a later tree does can change an earlier one.
Inside a tree the steps of §2 run in order, and the reads of one step run
concurrently where nothing binds one to another.

## 2. The steps of a tree {#steps}

1. **Materialise** (`materialise:`). The statements that make content —
   `search`, `loc`, `layer { … }` — write their rows into new layers,
   concurrently, against the visibility from before the tree
   ([Layers §5](/docs/design/layers/#materialisations)). Every later read
   of the tree sees them.
2. **Probe** (`probes:`). Every statement whose own words can be read
   alone is read once on those words, bound by no neighbour, to the probe
   cap. A probe that comes back whole holds the statement's exact rows; one
   that comes back cut says only that there are more than the cap
   ([Planning §4](/docs/design/planning/#probes)).
3. **Given rows** (`step=given`). A label use is given the rows its label
   holds, and a statement whose source is a layer is given the layer's
   rows, each filtered by the statement's own words, to the probe cap.
   Within it they are counted exact and bound into the core's read as the
   statement's ids; past it the core's read tests "a row the label holds"
   or "in one of these layers" instead.
4. **Counts** (`counts:`). Where the core could be read from more than
   one end and the ends differ in walks nobody has measured, the engine
   counts those walks, each to its budget.
5. **Placement** (`placement:`). A pure function of the query, the counts
   so far and the budgets decides each core's root, which statements are
   bound by their ids and which are fused into a read as tests, and
   whether the core fits in one read
   ([Planning §5](/docs/design/planning/#placement)).
6. **Own reads** (`own reads:`). A required statement that is a core by
   itself is read on its own words, to the read cap.
7. **The core** (`reads of %n:`). A core of two or more statements is
   read by one compiled read (§3), in stages first when it does not fit in
   one (§4). Each statement's kept rows are then read back by id with what
   they relate to (`step=rows`), and installed: nothing after this changes
   them.
8. **Lone label uses**. A label use in no core of two statements is read
   on its own words and "a row the label holds", after the tree's cores.
9. **Optional statements** (`optional statements:`, `step=after`). Each
   is one read from the final rows of its neighbour toward the core, with
   its own words as the test. They are read level by level outward from
   the core; no two statements of one level are neighbours, so the reads
   of a level run concurrently. An optional statement removes nothing from
   its neighbour, and the edge to it is read once, by its own read.

When every tree has run, the engine says its notices (`step=notices`):
the warnings and notes about what a statement or a word passed over.
Where a core came out empty, one read checks whether the same query with
`symbol` on the statement the note names finds rows (`step=marked`), and
only then does the note name the word. Last, the answer: each statement
shows at most its symbol cap of the symbols it kept, and the edges and
containment are read among the shown symbols only (`step=answer`;
[Bounded Results §2](/docs/design/bounded-results/#result-budget)).

## 3. The compiled read {#compiled-read}

A core is an acyclic join, and one SQL statement computes its full
reduction. From the root the placement chose, it walks outward along the
core's lines, keeps on the way back in only the rows every condition
admits (the nested tests), and reads each statement back out from what
its neighbour toward the root kept. A statement whose probe was whole is
not walked to: its ids are bound into the read, and its line is a test
both ways. A statement that was not read whole is fused into the line
that reaches it, as a test.

On the kernel, `project("linux") "vfs_read" { some func { "rw_verify_area" } }`
probes both names, whole (2 rows and 4), counts the walks from each end,
reads from `vfs_read` and binds `rw_verify_area` by its ids:

```text
core %1 %2 %3 root=%1 why=cheapest rows=2
R3 = read %4 driver=walk from=%1 work=37/500000,0/500000 kept=? known=measured,unknown actual=1 walked=37/500000,0/500000 : whole
     arm refs kind=extent budget=500000 visits=Reference count=37
     arm has kind=extent budget=500000 visits=Instance count=0
     test %2 depth=1
     test %5 depth=2
     ids %3 fenced
%14 = compiled %1
     kept %1 how=ids : Set<Instance, whole> 1
     kept %2 how=walk along=%4 from=%1 : Set<Instance, whole> 1
     kept %3 how=ids along=%5 from=%2 : Set<Instance, whole> 3
```

`vfs_read` keeps one of its two rows, the definition, which calls
`rw_verify_area`; the declaration in `fs.h` calls nothing
([§7 of the semantics](/docs/design/semantics/#selections)).

A `some` statement with nothing beyond it in the core, under a parent
read whole, is tested per row of that parent instead of walked to: each
parent row reads a bounded prefix of what it relates to, and the leaf's
rows are read from the parent rows kept (`how=perrow`).

## 4. A core in stages {#stages}

One read holds at most 48 tests and nests them at most 8 levels deep. A
core whose one read would exceed either is read **in stages**, from what
is already known, round by round:

- **Seeds**: the core's whole statements, those a probe or a source read
  whole.
- **A round** reads a statement next to a whole one by itself, walked to
  from one whole neighbour and bound by the ids of all of them
  (`stage=staged`). The cheapest such read goes first; beside it, run
  concurrently, go those whose every neighbour is whole, which cannot be
  wasted. A stage that comes back whole makes its statement whole, and its
  ids are handed on. A whole stage with no rows ends the core: every
  statement of it is empty.
- **A cut stage** is not trusted as a set. When nothing is left next to
  a whole statement, the cut statement is read in a **ring** with the
  pending statements around it (`stage=ring`), growing by one statement a
  try while the ring stays within the limits of one read. A ring that
  comes back whole makes every statement in it whole.
- **Handed on cut**: when no ring is left to read, a cut statement's rows
  are bound into later reads as a test (`how=cutstaged`), and every
  statement of the core is then a lower bound. Each statement gets at most
  4 stage reads; past them, every statement not yet whole is handed on the
  same way.
- **The pass back**: once every statement is whole or handed on, the core
  is read once as in §3, binding them all, unless the last stage already
  covered the core.

The kernel query `project("linux") "vfs_read" { some func { … } }` with
ten `some func` levels between `vfs_read` and `rcu_report_unblock_qs_rnp`
would nest 11 levels in one read. It is read in ten stages, from both
named ends inward, then once more to bind them, and comes back whole.

## 5. Every row shown is true {#true-rows}

Each read reads true rows, and the steps only ever narrow:

- A whole probe is the statement's denotation; a whole stage holds every
  row of its statement that the core keeps, since each such row relates
  to a row of each whole neighbour. Binding either into a later read
  removes nothing the core keeps.
- A cut read is cut only by dropping rows or pairs. Every row it keeps
  still takes part in a match, so a cut stage or label bound as a test can
  only remove rows, and the answer says so ("at least N").
- The core's last read is the full reduction of the whole core under
  those bindings. Whole, it is exact; cut, each row it keeps is a row of
  the full reduction.
- An optional statement's read keeps rows related to its neighbour's final
  rows. When the neighbour was cut, they are still true rows, and the
  optional statement is cut too.

The engine's tests hold it to this with a reference evaluator
(`askld/src/reference_answer/`) that computes the law of the semantics
page directly, uncapped, over fixture indexes: where the engine's answer
is whole its rows are the evaluator's, and where it is cut every row it
draws is one of them.

## 6. Where this sits {#prior-art}

The full reduction of an acyclic join by semi-joins is Yannakakis'
algorithm; shipping a small resolved set into the read of its neighbour is
semi-join reduction from distributed query processing, and choosing the
next read from what earlier reads found is adaptive query processing. What
is particular here is the bound on every read: the engine does not commit
to reading everything, and a read that reaches its limit is still used,
as a lower bound that says so.

## Where to read more

- [Queries and their Meaning](/docs/design/semantics) — the law these
  reads compute.
- [Planning from Measured Cardinality](/docs/design/planning) — the
  probes, the estimator, and where each read ends.
- [Bounded Results](/docs/design/bounded-results) — the caps and what a
  cut read says.
- [Reading an Explanation](/docs/explain) — every line of the output
  quoted above.
- [Layers and layer operations](/docs/design/layers) — the materialise
  step, and the visibility each read runs under.
