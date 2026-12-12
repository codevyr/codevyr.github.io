---
title: "From Result to Cache"
description: "Deriving the engine's structure from what a query returns: selections as the full reduction of a core, reads as cache keys, and why production has to be partitioned"
weight: 95
---

The design pages each answer a *how*. This page answers the *why* they
share: starting from what a query returns and asking, at each step,
what could be reused, it arrives at the two caches and at the shape of
the layer storage. Nothing here is new machinery — every result has a
page that develops it — but the order is the order the problems
actually arise in.

## 1. The product {#product}

A query \(Q\) returns a graph: the symbol instances that survive it, and
the reference and containment edges among them.

$$\mathrm{askl}(Q) \;=\; (N, E)$$

\(N\) is a set of **instances** throughout this page: the rows the
statements kept ([semantics §7](/docs/design/semantics/#selections)). A
reader sees them grouped by symbol, one node per symbol, but every set
below is a set of instances. \(E\) is derived — the index's edges among
the shown symbols — so the whole question is which instances a query
selects, and how to avoid computing them twice.

## 2. Nodes decompose along the syntax {#decomposition}

A query is an ordered list of statements, and its nodes are the union
of what the statements select. A statement is a tree of substatements,
each carrying one command, and its nodes are the union over those
commands:

$$N \;=\; \bigcup_{s \,\in\, Q} N_s, \qquad N_s \;=\; \bigcup_{c \,\in\, \mathrm{cmds}(s)} N_c$$

The unions are plain, but the *order* of \(Q\) is not decorative:
statements are the only time axis the language has, and §6 is where
that matters. Within a statement, nesting expresses constraint rather
than sequence — which is exactly what the next step is about.

## 3. What one command selects {#selection}

Write \(D(c)\) for what command \(c\) denotes on its own — the rows its
own predicate \(P(c)\) matches, filters and selector branches together,
computable from the command alone
([semantics §6](/docs/design/semantics/#denotation)). Selection is
narrower than that: a row of a core statement survives only if, for every
line of the core at its statement, it is related to a surviving row at
the other end, so that `func { "a" ; "b" }` asks for a reference to both.
Writing \(L\) for the lines of the core and \(\sim\) for the relation
a line asks for ([semantics §7](/docs/design/semantics/#selections)):

$$N_c \;=\; \Bigl\{\, x \in D(c) \;:\; \forall\, (c, n) \in L.\ \exists\, y \in N_n.\ x \sim y \,\Bigr\}$$

Each \(N_c\) is defined in terms of its neighbours' \(N_n\), which are
defined in terms of theirs. The answer is the greatest solution of the
system, the **full reduction** of the core: every row kept takes part in a
match of the whole core. Computing it is
[executing a query](/docs/design/evaluation).

## 4. A full reduction resists caching {#fixpoint-resists-caching}

The natural thing to cache is \(N_c\) — a command's answer. It is also
the one thing that cannot be named cheaply. \(N_c\) is a joint
function of the whole core: add a filter to a *sibling's* child and
the reduction may move, so an honest key for \(N_c\) would have to name
every statement of the core — and, because its reads run under whatever
earlier statements made visible (§6), every statement before it as well.
A cache keyed on less would serve one query's answer to another.

So selections are not cached. Something upstream of them is.

## 5. Cache the reads instead {#upper-bound}

What the engine asks the database for is not \(N_c\) but a sequence of
reads ([Executing a Query](/docs/design/evaluation)), and a read is named
by what it asks: its SQL and its binds. Some of them stand far upstream of
the answer. A statement's **probe** reads its own words and nothing else,
bound by no neighbour, so it is \(D(c)\), or a lower bound of it when it
is cut:

$$\mathrm{probe}(c) \;=\; D(c) \quad \text{when whole}, \qquad N_c \;\subseteq\; D(c)$$

Its key mentions only \(c\). Edit one statement of a long query and every
other statement whose visibility the edit leaves untouched probes
*byte-identically* — same SQL, same binds — so the in-RAM result cache
can answer it without the database. The core's compiled read, by
contrast, names every statement of its core, and changes with any of
them; an optional statement's read names its neighbour's final rows.
Which reads survive an edit is therefore a question of how far upstream
they stand, and §6 adds what an edit to visibility does to all of them.
Interactive editing gets cheaper, which is what the cache is for; the
[planner](/docs/design/planning) renders every bound id list in one
canonical order, so that equal reads have equal keys.

## 6. Visibility joins the key {#visibility}

A read is not evaluated against the index at large. It runs against
the layers currently visible, and visibility grows as the query runs:
before its own reads, each statement **materialises** the rows its
content verbs produce onto new layers, which later statements see.
This is where the order of \(Q\) from §2 has teeth.

The visible set is therefore part of every read's key — the SQL binds
the layer ids. That keeps the cache honest when a layer appears, at a
price: it **fragments**. Two queries that differ only in an earlier
statement have different visibility, hence different keys, hence no
sharing — even where they do identical work.

## 7. What a materialisation contains {#materialisation}

So look at what the materialising step itself produces. Four symbols,
each owned elsewhere: \(U_c\) is the command's combined populate
([semantics §4](/docs/design/semantics/#content-verbs-union)); \(C(\ell)\)
is the content stored on layer \(\ell\), and \(\Lambda_{t-1}\) the slice
visible before statement \(t\) — which from here on is *the statement
\(c\) belongs to*, with one project in view so that the per-project root
stays silent ([shards §1](/docs/design/shards/#notation)); and \(g_c\)
builds rows from each output in \(O_c\), the earlier statements'
selections the command references by label
([shards §3](/docs/design/shards/#node-kinds)). Command \(c\)'s
contribution to the materialisation of statement \(t\) is then

$$M_c \;=\; U_c\Bigl(\bigcup_{\ell \,\in\, \Lambda_{t-1}} C(\ell)\Bigr) \;\cup \bigcup_{o \,\in\, O_c} g_c(o)$$

— rows its populates produce from layer content, plus rows it builds
from earlier selections. Caching *this* is a different proposition
from caching a read: it saves **producing** rows, once, across queries
and across processes, where the in-RAM cache saves **re-reading** rows
already produced inside one process. Those are the
[two tiers](/docs/design/caching).

## 8. Production cannot be cached whole {#whole-fails}

Cache \(M_c\) as one entry and the key must name everything it read —
the entire slice \(\Lambda_{t-1}\). Then adding a single ephemeral
layer upstream changes the key, and a full-text scan over a
kernel-sized corpus is redone on account of a layer that contributed
nothing to it. The most expensive work in the system would be at the
mercy of its cheapest, most volatile input.

## 9. Hence the partition {#partition}

The escape is that \(U_c\) is not an arbitrary function. For the
populates the language actually has, scanning a union of layers gives
the same answer as scanning each and taking the union —

$$U_c\Bigl(\bigcup_{\ell} C(\ell)\Bigr) \;=\; \bigcup_{\ell} U_c\bigl(C(\ell)\bigr)$$

— so \(M_c\) can be stored in pieces, each keyed on the one input it
read. The expensive, stable piece (the scan of the committed corpus)
is then keyed apart from the cheap, volatile ones, and survives their
churn. Which pieces exist, what each one's name folds, and what that
name guarantees is
[Partitioning a Materialisation](/docs/design/shards).

## Where to read more

- [Executing a Query](/docs/design/evaluation) — the reads that compute §3.
- [Planning from Measured Cardinality](/docs/design/planning) — the probes of §5, and where each read ends.
- [Caching](/docs/design/caching) — the two tiers of §7.
- [Partitioning a Materialisation](/docs/design/shards) — the split of §9.
