---
title: "Planning from Measured Cardinality"
description: "Why syntax cannot predict how much of the index a query touches, and how the engine measures before it reads: probes, counts, one estimator, and a pure placement that decides where each read ends"
weight: 115
aliases:
  - /docs/design/cost-based-execution/
---

Nothing in a query's syntax says how much of the index it will touch.
`func` and `mod("amdgpu")` have the same shape, but one is every function
of the index and the other one symbol. Which of them ought to drive a
query depends on the index it runs against, not on how it was written.
So the engine measures first: it reads each statement it can read alone,
to a cap, and lets whatever turns out to be small drive the rest. This
page gives that scheme: which statements are measured, the probe, the one
estimator every size comes from, and the placement that decides, from what
is known, where each read ends. The order in which the reads then run is
[Executing a Query](/docs/design/evaluation).

## 1. Motivation {#motivation}

```askl
project("linux") mod("amdgpu") { func { "drm_dev_enter" } }
```

Read in the order it is written, this query would enumerate the bare
`func` under the module and test each function for a call to
`drm_dev_enter`. Measured, it looks different: the probe of
`mod("amdgpu")` finds one symbol with 931 rows, the probe of
`"drm_dev_enter"` finds 5 rows, and `func` is not read alone at all. The
placement reads the core from `drm_dev_enter`, walks its 211 references
and 13 containment rows up to the functions that hold them, and binds the
module by its ids. On dev the whole request answers, whole, in well under
a second.

## 2. Model {#model}

A query compiles to a small typed plan, the **IR**, which `?format=explain`
prints under `== IR ==` and nothing rewrites: one instruction per
statement, one per *condition* (the line between a statement of a core and
the statement it is in) and one per *operand* (a source of a statement: a
label's value, a materialised layer, or every row). Each instruction is a
numbered value with a row type and no mode: whether a read is whole or cut
is learned by reading, and nothing in the IR has been read. The meaning of
the statements, their denotations \(D(c)\) and what they keep, is
[Queries and their Meaning](/docs/design/semantics).

Planning is one **pure function** of the IR, the sizes measured so far and
the budgets: no database, no clock, no cache state. It decides which
instructions are read by themselves, which are fused into the read that
consumes them as a test, which statement each core is read from, and
where no placement keeps a read within the budgets. One rule bounds what
it may contain:

> A rule of the placement exists only to keep a read exact or within its
> budget; a rule that only makes a correct plan faster belongs in that
> read's SQL, proved by `EXPLAIN ANALYZE`.

## 3. Which statements are measured: anchors {#anchors}

A statement whose own words **name a start** — a name, a glob, or a source,
`all` among them — and can be read in one database statement is
**anchored**, and it is measured on its own words before anything else is
read ([semantics §9.2](/docs/design/semantics/#bindness)). A statement of
pure constraints — a bare type word, `project(...)`, a `context` line — has
a denotation the size of the index. It is never read alone: it is reached
from a neighbour, as a walk or as a test in the neighbour's read. An
optional statement is never measured either: it is read once, after its
core, from its neighbour's final rows.

## 4. Probes {#probes}

A **probe** reads a statement's own words the way every read keeps a
statement's rows ([Bounded Results §1](/docs/design/bounded-results/#two-kinds)):
first its symbols, at most the probe cap \(k\) of them and one more, then
every row of those symbols, at most \(10k\) rows and one more. It comes
back

- **whole** when it found at most \(k\) symbols whose rows fit \(10k\): it
  holds the statement's exact rows, \(D(c)\), and the plan knows their
  number (`known=measured`);
- **cut** otherwise: there are more than the cap, and its rows are kept
  only as a lower bound.

One `LIMIT` one row past the cap tells the two apart: a read that returns
as many rows as its limit was cut. A probe on one symbol with many rows
(`init_module`, thousands of instances under one name) is whole in
symbols; the row budget decides it.

All of a tree's probes run concurrently, once each (`probes:` in an
explanation), after the tree's layers are made. A statement whose source
is a label or a layer is given its rows instead, to the same cap.

**Probe exactness.** Suppose the probed words are *fusable* — all of them
go into the one database statement the cap limits, so nothing is filtered
after the limit — and the probe and the later reads see the same layers.
Then a whole probe is \(D(c)\). The first condition is why only a
statement read in one database statement is probed: a limit applied
before a later condition would return a truncated set that the condition
thins again. The second is why probes run after the tree's layers are
made, under the visibility the reads use.

## 5. Placement {#placement}

The placement of one core (its required statements, joined by their
lines) decides three things.

**The root.** Every statement the core can be read from is an
alternative: one read whole and bound by its ids, or one whose words name
a start. For each, the estimator (§6) says how much work the read rooted
there does: its own rows, then each walk from a statement bound by ids to
one that is not, each as a share of the budget it is read under. The
alternative with the least work drives (`why=cheapest`), a range
certainly below another first, else measured sizes, else guesses, unknown
the largest, and a tie to the lower statement number. Where alternatives
differ in walks nobody has measured, the engine first counts those walks,
each to its budget (`counts:`). A core in which no statement names a
start (`all { some func }`) is driven by its statement with the smallest
own read, and that read and each walk from it are held to 10,000 rows
(`why=budgeted`).

**From the root outward**, line by line: a statement read whole is bound
into the read by its ids (`ids`), and its line is a test both ways; a
statement not read whole is fused into the line that reaches it as a test
(`test`), one level deeper. Optional statements are placed after their
core, each read from the final rows of its neighbour toward the core.

**Whether one read is enough.** One read may hold at most 48 tests and
nest them at most 8 levels deep. A core whose one read would exceed either
is stopped (`stop … why=tests` or `why=depth`) and read in stages, each
round placed by the same function from what the rounds before it found
([Executing a Query §4](/docs/design/evaluation/#stages)). The stages and
the rings use the same choice of driver as the root.

## 6. The estimator {#estimator}

Every size the placement reads comes from one estimator, a pure function
of what the probes, the given rows, the counts and the stages found. It
answers one question about a read: how much it will work and how many rows
it will keep, each with how it is known:

| `known=` | means |
|---|---|
| `measured` | exactly: counted, or read whole |
| `bound` | at most an upper end, from counts |
| `atleast` | at least a lower end above zero, from counts |
| `guess` | no upper end and no lower end above zero; never checked |
| `unknown` | nothing is known |

A measurement beats a bound, which beats a guess, and a guess is never
allowed outside the bounds. A test never adds rows, so a statement no
larger by its words than one whose size is known takes that size's upper
end. Unknown compares as the largest.

**What an estimate may decide.** It orders the reads: which statement
drives, which stage goes first. A statement **known** to exceed the cap —
by a measurement or a bound, never a guess — is not read alone but fused.
No guess decides whether a read is whole: every read still reports whole
or cut by its own limit. So an estimate that is wrong can make a read cut
that another root would have read whole, and costs time; it never makes a
row false. An explanation prints what the estimator said beside each read
it placed (`work=`, `kept=`, `known=`) and what the read did (`actual=`,
`walked=`), and a debug build refuses a query on which a measured or
bounded `kept` was exceeded, so the test suite checks the estimator on
every query it runs.

## 7. Budgets {#budgets}

| Budget | Value | Bounds |
|---|---|---|
| read cap | 1,000 symbols, every row of each, at most 10,000 rows | every read that keeps a statement's rows |
| probe cap | 1,000 symbols, at most 10,000 rows | a probe (§4) |
| target walk | 30,000 references | a walk from a target: the references to a set of symbols |
| extent walk | 500,000 rows | a walk of an extent: what a set of instances holds or refers to |
| all rows | 10,000 rows | the driver of a core nothing starts, and each walk from it |
| tests (K) | 48 | the tests one read holds |
| depth (D) | 8 | how deep the tests of one read nest |
| stage reads | 4 per statement | a core read in stages |

An explanation prints the first group under `limits:` and the walk budgets
under `budgets:`. A walk that runs past its budget is cut, and so is the
read it belongs to ([Bounded Results](/docs/design/bounded-results)).

## 8. Implementation notes {#implementation-notes}

**Fences.** A part of a read that must be read from the small side is
written as a materialised part of the SQL statement (`fenced` in an
explanation): the database computes it first and joins the real rows to
it. A walk is fenced at its budget, so it reads no further than the budget
however the rest of the statement is planned; an id set bound into a read
is fenced too (`ids %n fenced`).

**Canonical binds.** Every id set bound into a read is sorted and
deduplicated before it is rendered. Reads are cached by their SQL and
binds ([Caching](/docs/design/caching)), so two reads of the same set
render the same binds, whatever order the set was built in.

## 9. Configuration {#configuration}

`--probe-cap` / `ASKL_PROBE_CAP` (default 1000) sets the probe cap and the
read cap together, so that a whole probe and a whole read name one
threshold. `0` lifts the read cap: reads are unbounded, and every probe of
a statement that has rows comes back cut. The walk budgets, K, D and the
stage reads are constants of the engine (`askld/src/plan/budgets.rs`).

## 10. Prior art {#prior-art}

Shipping a resolved neighbour's ids into another statement's read is
**semi-join reduction** from distributed query processing, where a site is
shipped a projection of its neighbour so that rows with no partner are
discarded before the expensive operation. Choosing the next read from what
earlier reads found is **adaptive query processing**. What differs here is
that the measurements come from the index itself, by bounded reads, rather
than from statistics, and that a measurement may deliberately give up: the
cap turns "how many?" into "few enough to read whole, or not".

## Where to read more

- [Queries and their Meaning](/docs/design/semantics) — the denotation and
  the law the plan is read for.
- [Executing a Query](/docs/design/evaluation) — the order the placed reads
  run in, and the stages.
- [Bounded Results](/docs/design/bounded-results) — what a read that
  reaches its limit keeps and says.
- [Reading an Explanation](/docs/explain) — the `placement:` lines and
  their keys.
