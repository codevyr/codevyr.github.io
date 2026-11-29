---
title: "Planning from Measured Cardinality"
description: "Why syntax cannot predict how much of the index a query touches, and how the engine measures before it reads: anchors, capped id probes, and semi-join refinement with its soundness argument"
weight: 115
aliases:
  - /docs/design/cost-based-execution/
---

Nothing in a query's syntax says how much of the index it will touch.
`func` and `mod("amdgpu")` have the same shape and differ by six orders
of magnitude, and which of them ought to drive a query depends on the
index it runs against rather than on how it was written. So the engine
measures first: it asks the index how large each substatement is —
cheaply, and with a bound on the effort — and lets whatever turns out to
be small drive the rest. This page gives that scheme: anchoring as static
eligibility, probes as exact bounded evaluation, refinement as semi-join
propagation, and the three properties it rests on — probe *exactness*,
refinement *soundness* against the composition semantics, and
*termination*.

## 1. Motivation {#motivation}

A query language has to decide who chooses the plan, and the cheapest
answer is to let the syntax carry it. Split a command's conditions into
*selectors*, which initiate SQL, and *filters*, which contribute WHERE
fragments; let the user pick between them by how a condition is written
(`func` versus `func("name")`, plus an explicit `filter=` toggle). The
tension is that the plan is then fixed before any cardinality is known,
and the user who now owns it does not know the cardinalities either. For

```askl
mod("amdgpu") { func { "drm_dev_enter" } }
```

such an engine cannot see that the leaf denotes a handful of rows and
that everything else should be derived from it. It resolves the bare
`func` condition into millions of ids, one SQL statement returns 2.67 M
rows (1.8 GB), and the query takes 53.7 s. Under the model below the same
query returns the identical result from kilobyte-sized, index-driven SQL
statements.

## 2. Model {#model}

**Substatements and denotations.** A query is a forest of substatements,
each carrying exactly one command; this page indexes by the command
\(c\), following [Queries and their Meaning](/docs/design/semantics).
That page defines the two objects planning starts from — a command's own
**predicate** \(P(c)\), its filters conjoined with the disjunction of its
selector branches, and its **denotation**

$$D(c) \;=\; \{\, x \in \mathrm{Inst} \;:\; x \models P(c) \,\}\,,$$

the symbol instances satisfying it, drawn from \(\mathrm{Inst}\), the
universe of instances the query can see
([semantics §6](/docs/design/semantics/#denotation)). Each nested
substatement also carries a **relationship** to its parent,
\(\mathrm{rel}(c) \subseteq \{\mathrm{REFS}, \mathrm{HAS}\}\), a set of
**edge kinds**: \(\mathrm{REFS}\) is a reference edge, one symbol naming
another; \(\mathrm{HAS}\) is a containment edge, one symbol enclosing
another. The `{ }` default is both kinds, and an edge of either then
counts. A [relationship word](/docs/syntax/#relationship-modifiers) can
narrow \(\mathrm{REFS}\) further, to the references that pass a test
(ordinary, declaring, holding, or stating a role); the test travels with
the edge kind into every read of that edge and changes nothing in the
model.

**Composition.** Execution does not return \(D(c)\); it returns the
**selection** \(N_c \subseteq D(c)\), the fixpoint of the worklist
propagation in which neighbouring substatements constrain each other
through **edge evidence**
([semantics §7](/docs/design/semantics/#selections)). Write
\(\mathrm{sym}(x)\) for the symbol an instance \(x\) belongs to, and
\(\hat{E}_{c,n}\) for the evidence relation between \(c\)'s instances and
neighbour \(n\)'s — the edges of the kinds their nesting asks for,
oriented from \(c\)'s side, so that \(\hat{E}_{c,n}\) is the union of its
per-kind parts \(\hat{E}^{\mathrm{rel}}_{c,n}\). The **constraining
neighbours** of \(c\) — its parent, each strong child, each `use()`
provider — impose one condition each, and a row of \(c\) survives only
with evidence to every one of them; weak neighbours impose no condition of
their own, on either edge — though a weak neighbour may still *supply* a
selection to a substatement that has none
([Weakness and Bindness](/docs/design/semantics/#weakness-and-bindness)).
This page uses one direction of that equation, once per constraining
neighbour \(n\):

$$N_c \;\subseteq\; \bigl\{\, x \in D(c) \;:\; \exists\, y \in N_n.\; (x,\, y) \in \hat{E}_{c,n} \,\bigr\}$$

Each constraining neighbour is thus a necessary condition on \(N_c\) *on
its own*, dropping the others being a weakening — which is what lets the
refinement below pick whichever single one it likes. Evidence is matched
per instance on the side that refers or contains and per symbol on the
side referred to — a reference is evidence for the instance that encloses
it, and for every instance of the symbol it names; containment relates
two instances — and §5's roles match at the same grain for exactly that
reason.

**Monotonicity.** The worklist only ever narrows: at every intermediate
stage the current selection of any substatement is a superset of \(N_c\).
That is a statement about the worklist's own stages; the probe
resolutions below are a separate sequence, and §6 argues about them by
induction on the wave that produced them.

The planning problem: decide, per substatement, whether to materialise
\(D(c)\) independently, derive it from neighbours, and in what order —
using the index itself as the cardinality oracle.

## 3. Static eligibility: anchors {#anchors}

Materialising \(D(c)\) is only *meaningful* for some substatements. A
substatement is **anchored** iff its predicate contains at least one
**anchor** — a verb that can produce instances on its own, defined
together with the completeness rule it feeds in
[semantics §9.2](/docs/design/semantics/#bindness).

What matters to planning is the converse. A command of pure constraints —
bare type selectors, `project(...)`, `preamble` — has a denotation the
size of the index, never worth materialising unconstrained, so such
substatements never probe on their own: they derive, and may resolve in a
refinement wave once a neighbour's role bounds them (§5). Anchoring
answers *may this substatement drive a wave of its own?* Cost, measured
next, answers *should it, and when?*

## 4. Probes {#probes}

**Definition.** A **probe** asks one question about a set \(X\) of
instances: *are there at most \(k\) of them, and if so, which?* For the
cap \(k\),

$$\mathrm{probe}(X, k) \;=\; \begin{cases} \mathrm{ids}(X) & \text{if } |X| \le k \\ \textbf{Capped} & \text{otherwise} \end{cases}$$

One database statement answers both halves: the engine fetches instance
ids for \(X\) and stops after \(k+1\) of them — a `LIMIT k+1` over an
ids-only projection. A \((k{+}1)\)-th row means **Capped** and the fetched
ids are discarded; anything short of it is the whole of \(X\).

Two deliberate choices. First, the probe is an id-fetch, **not**
`COUNT(*)`: the scan cost is identical, but a below-cap probe returns the
set *exactly* — the substatement never evaluates its predicate again.
Second, the projection is ids-only, so a capped probe's cost is bounded
at \(k+1\) id rows regardless of how wide the underlying rows are.

**Wave 0.** After layer materialisation, every eligible substatement
(anchored, with a fusable single-query predicate) probes its denotation
concurrently. Those below the cap become **resolved**, holding
\(\mathrm{ids}(D(c))\); the rest are **capped**.

## 5. Refinement {#refinement}

**Roles.** Write \(\mathrm{res}(\cdot)\) for a substatement's resolved id
set and \(\mathrm{inst}(I)\) for the instances a set \(I\) of ids names —
the coercion that lets an id list stand where §2 speaks of instances. For
an arbitrary set \(S \subseteq \mathrm{Inst}\) and one edge kind
\(\mathrm{rel}\), the **role** \(\rho_{\mathrm{rel}}(S)\) is the
semi-join image of \(S\) under that kind, taken in the direction that
puts the candidate on the left and matched at the grain evidence is (§2):

$$\rho_{\mathrm{rel}}(S) \;=\; \{\, x \in \mathrm{Inst} \;:\; \exists\, y \in S.\; (x, y) \in \mathrm{rel} \,\}$$

where \((x, y) \in \mathrm{rel}\) says that a \(\mathrm{rel}\) edge joins
\(x\) to \(y\): by symbol on the side referred to — a candidate that is
referred to is admitted with every instance of its symbol — and by
instance on the side that refers or contains. The grain matters both
ways. Matched coarser than evidence, a role admits instances the worklist
will drop, and a statement can stay capped for nothing: one container
holding one instance of a symbol with thousands of instances (`init_module`
has one per driver on the kernel) would admit them all. Matched finer, a
refined set could drop an instance the worklist would have kept. Two
properties carry the soundness argument of §6.

- **Domination.** For every \(S\) and every edge kind, the instances that
  something in \(S\) evidences *through that kind* are inside the role:
  \((\hat{E}^{\mathrm{rel}}_{c,n})^{-1}[S] \subseteq \rho_{\mathrm{rel}}(S)\),
  writing
  \((\hat{E}^{\mathrm{rel}}_{c,n})^{-1}[S] = \{\, x \in \mathrm{Inst} : \exists\, y \in S.\; (x, y) \in \hat{E}^{\mathrm{rel}}_{c,n} \,\}\)
  for the inverse image of \(S\) under evidence of that kind.
  The role reads the same edges at the same grain and adds none of
  the conditions a read may impose on top (direct-only containment, the
  result budget), so it can only be the more permissive of the two.
- **Monotonicity.** \(S \subseteq S'\) implies
  \(\rho_{\mathrm{rel}}(S) \subseteq \rho_{\mathrm{rel}}(S')\), the image
  being an existential over \(S\).

**Waves.** For a resolved neighbour \(n\), command \(c\) re-probes the
intersection \(D(c) \cap \rho_{\mathrm{rel}}(\mathrm{inst}(\mathrm{res}(n)))\)
— its own denotation, narrowed to what the neighbour can reach. When the
relationship carries both edge kinds, one conjunctive role would be
unsound (an edge of *either* kind is evidence), so the neighbour
contributes one probe per kind — a **branch** — and \(c\) resolves iff
every branch resolves, its set being the union of the branch results.
Because the branches are
unioned, a resolved set can hold more than \(k\) ids: the cap bounds each
branch, not their union. Each role is itself read under a budget of ten
rows per row of the cap; a role that overflows it makes the probe answer
**Capped** whatever the size of the intersection, so a neighbour too hot
to refine by leaves the statement to the read cap.

With several neighbours bound (below), the probe does not intersect one
role per neighbour, which would need every role to fit its budget alone.
It **walks** one bound neighbour — reads what that neighbour leads to
along every kind the edge accepts, one arm per kind, unioned — and
**tests** each candidate the walk reaches against every other bound
neighbour, in SQL, a candidate passing a test through an edge of either
kind. Only the walk is budgeted: a tested neighbour of any size cannot
make the probe cap. The probe resolves when the walk was read whole and
the survivors fit the cap. Waves iterate to a fixpoint: a substatement
resolved in wave \(i\) can serve as the binding for its other neighbours
in wave \(i+1\), so constraint flows across the tree.

**Binding choice.** Composition is on demand, tightest neighbour first. A
candidate first binds its **smallest** resolved neighbour alone: a role's
evaluation cost scales with the bound set, and when one neighbour can bound
the statement, conjoining a broad one buys no resolving power and costs a
great deal. Only when that attempt caps does the next widen: the two
tightest neighbours, one walked and the other tested, then the other way
round; then the three tightest, each walking in turn; and so on. A
candidate **never repeats an attempt** on the same inputs — which
neighbours, how many ids each, which one is walked. Each round it makes
the first attempt in that order it has not made; once it has made them
all, only a neighbour that resolves later gives it a new one. The refined
result is a larger — still
sound — superset; the worklist narrows the rest. Binding any subset of the
constraining neighbours is sound: by §2 each is a condition \(N_c\) must
satisfy regardless of the others, so refining against some of several
siblings keeps every row the conjunction can keep and merely leaves the
others' conditions to the worklist.

## 6. Properties {#properties}

**Theorem 1 (probe exactness).** Suppose the probed predicate is
**fusable** — all of it goes into the one database statement the cap
truncates, so nothing is filtered after the limit — and the visible layer
set is the same when the probe runs and when the read runs. Then a wave-0
resolution equals \(\mathrm{ids}(D(c))\), and a refinement branch bound
to one neighbour equals
\(\mathrm{ids}\bigl(D(c) \cap \rho_{\mathrm{rel}}(\mathrm{inst}(\mathrm{res}(n)))\bigr)\);
a probe bound to several equals the ids of the instances of \(D(c)\) in
some role of the walked neighbour and in some role of every tested one.
In every case the cap never truncated the returned set (it fired only in
the discarded Capped case), so resolutions are deterministic and complete
for their predicate.

The first hypothesis is why eligibility asks for a single-query predicate
(§4): a limit applied *before* a later condition would return a truncated
set that the condition then thins again, exact for nothing. The second is
why probes run after layer materialisation and against the visibility the
read will use — \(\mathrm{Inst}\) must not move underneath an id list.

**Theorem 2 (soundness).** Every resolved set is a superset of the
selection: \(N_c \subseteq \mathrm{inst}(\mathrm{res}(c))\), provided each
binding it was obtained from is a constraining neighbour of §2.

For wave 0 the proviso holds outright: an anchored command is never weak
([semantics §9.2](/docs/design/semantics/#bindness)), and wave 0 probes
only anchored substatements (§3), so every wave-0 resolution is a strong
neighbour's and hence a conjunct of the composition in its own right. How
many siblings it has does not enter the hypothesis — under a conjunction
each of them is a separate necessary condition, so binding one is a
relaxation and never an overreach.

Refinement waves also probe pure-constraint substatements, which may be
weak, and the binding step does not consult weakness — it does not need to.
A weak substatement has no anchor, so it resolves only through a neighbour
that is already resolved. And it is weak precisely because it reaches
constraining substatements along at most one route
([semantics §9.1](/docs/design/semantics/#weakness)): every constraining
neighbour it could later bind lies on the side it resolved through, where
the neighbour it bound is already resolved and, by permanence (Theorem 3),
is never bound back. Using a weak statement's resolved set to resolve
something further along that route is supplying, which the weakness rule
allows. A candidate with routes to two constraining substatements — the
bare `func` in `func { "a" ; g"x*" }` — is strong, so binding it is a
conjunct of the composition like any other: on ucx,
`func { "ucp_worker_create" ; g"ucp_*" }` answers the 31 symbols the
query asks for, and `func { "nonexistent" ; g"ucp_*" }` answers nothing.

*Proof sketch, by induction on the wave in which a set was resolved.*
Wave 0: \(\mathrm{res}(c) = \mathrm{ids}(D(c))\) by Theorem 1, and
\(N_c \subseteq D(c)\) by definition. Wave \(i+1\): let \(c\) resolve by
binding \(n\), itself resolved in some wave \(\le i\), and take
\(x \in N_c\). Then \(x \in D(c)\), and since \(n\) constrains \(c\), §2
gives \(y \in N_n\) with
\((x, y) \in \hat{E}_{c,n}\). That
relation is the union of its per-kind parts, so the witnessing edge has
some kind \(\mathrm{rel}\), and
\(x \in (\hat{E}^{\mathrm{rel}}_{c,n})^{-1}[N_n]\). The induction
hypothesis gives \(N_n \subseteq \mathrm{inst}(\mathrm{res}(n))\), so
domination followed by monotonicity (§5) yields

$$x \;\in\; (\hat{E}^{\mathrm{rel}}_{c,n})^{-1}[N_n] \;\subseteq\; \rho_{\mathrm{rel}}(N_n) \;\subseteq\; \rho_{\mathrm{rel}}\bigl(\mathrm{inst}(\mathrm{res}(n))\bigr)$$

and hence \(x \in D(c) \cap \rho_{\mathrm{rel}}(\mathrm{inst}(\mathrm{res}(n)))\),
which by Theorem 1 is what that kind's branch enumerates, and \(c\)'s
resolved set, the union of its branches, keeps \(x\). With several
neighbours bound, the same argument for each of them gives \(x\) an edge
of some kind into its role: \(x\) is among the candidates the walk
reaches and passes every test, so the resolved set keeps it. ∎

Soundness is exactly the contract both consumers (§7) require: a resolved
set is *exact in composition* — it may exceed \(N_c\), never undershoot it.

**Theorem 3 (termination).** The refinement loop ends. Two things bound
it. *Permanence*: a resolved substatement keeps the set it resolved to, is
never re-probed, and never returns to being capped, so the number of
unresolved substatements never rises and a resolved neighbour's inputs
never change. And the *retry rule* of §5: a candidate never repeats an
attempt on the same inputs, and the attempts open to it are finitely
many, bounded by its neighbour count. So a wave that resolves nothing does
**not** end the loop — that is exactly when a wider composition is worth
trying — and the loop ends when no candidate has an untried attempt left.
The engine caps the rounds at eight times the number of substatements in
the statement, plus eight, as a backstop; the bound has never been what
stopped a real query.

## 7. Consumers of resolved sets {#consumers}

- **Emission.** A resolved substatement's read conjoins the id list with
  its predicate: the current-instance query becomes a primary-key fetch, while
  the predicate's contributions to the neighbourhood families remain
  byte-identical to the unprobed emission (Theorem 1 makes the conjunction
  a no-op on the current family).
- **Scopes.** The scope builders hand a resolved neighbour's ids to the
  neighbourhood and containment queries in place of a *condition* the
  index would otherwise materialise in full — by Theorem 2 the id set
  over-approximates every row the composition can keep, so nothing valid
  is scoped away. An empty resolved set still scopes (the neighbour
  matches nothing); it never widens to unscoped. This substitution is what
  removed the multi-million-row scope resolution of §1.

The worklist downstream is unchanged; probes only ever hand it smaller,
exact inputs.

## 8. Implementation notes {#implementation-notes}

The probe SQL was validated with `EXPLAIN ANALYZE` against a production
index (5.9 M symbols, 23.3 M references) before any engine work, and the
rule it eventually forced is design rather than tuning: every role — containment
and reference alike — is handed to the database as a materialised
subquery, because otherwise its planner declines to drive the probe from
the small role set and scans the main tables in full instead (seconds,
against milliseconds when the small side drives) — a role only pays if
it is what the read is driven from.

The containment roles were materialised from the start; the reference
roles were not, because measured with a handful of ids they were fast.
That hid a product of two facts. A role holds at most `cap` ids, and the
database estimates a parameterised id array at a fixed ten rows whatever
its length, so a cap-sized role looks a hundred times smaller than it is
and the planner drives from the other side — every symbol in the
project. And `LIMIT k+1` only rescues that plan when rows exist: the
empty answer, which is what a refinement round asks for most, has no
early exit and is paid in full. One such probe took eleven seconds to
return nothing. Materialising the role is a fence rather than a better
estimate — the planner's row count for the materialised set was still off
by a factor of fifty on the measured plan — but it computes the small side
first and joins the real rows, which is all that is needed.

Probes run in combined visibility through the in-RAM SQL cache, so repeat
and refinement probes are cache hits. All id binds are canonicalised
(sorted, deduplicated): id lists otherwise arrive in selection order,
which varies with concurrent completion order, and the cache keys on
rendered binds — non-canonical binds turned identical queries into
guaranteed misses.

## 9. Evaluation {#evaluation}

The §1 query, byte-identical output at both ends:

| Stage | Latency |
|--:|--:|
| syntax-directed baseline | 53.7 s |
| planning from measured cardinality | ≈0.3 s |

Between the two rows lie probes and refinement (§4–§5), the on-demand,
tightest-first composition that stops a broad neighbour from costing
more than it narrows, resolved ids substituted into scopes (§7), and the
two database details of §8 — materialised roles and canonical id binds.

## 10. Configuration {#configuration}

`--probe-cap` / `ASKL_PROBE_CAP` (default 1000) sets the cap \(k\) of §4,
and with it the resolution threshold. `0` disables resolution outright:
every probe caps, and every read stays predicate-driven — the state the
rest of this page argues against, kept reachable so it can be measured.

The same number is the safety cap on every discovery read — selections,
families, derives and filters all carry `LIMIT k+1`, so "resolved" and
"not truncated" name one threshold — and `0` lifts that bound too. What a
read that hits it means for composition is the subject of
[Bounded Results](/docs/design/bounded-results).

## 11. Prior art {#prior-art}

The probe-and-refine loop resembles **semi-join reduction** from
distributed query processing — the SDD-1 line of work, and Bloom-filter
joins after it — where a site is shipped a projection of its neighbour so
that rows with no join partner are discarded before the expensive
operation runs. §5's roles have the same shape: a resolved neighbour's
ids are conjoined into another substatement's predicate, and the
reduction is safe precisely because it only ever over-approximates
(Theorem 2). **Sideways information passing** in Datalog evaluation and
**adaptive query processing** in database engines cover the other half —
using a partially computed result to plan the rest, rather than
committing to a plan before anything is known. What differs here is that
the oracle is the index itself rather than a statistics estimate, and
that a probe may deliberately give up: the cap turns "how many?" into
"few enough to enumerate, or not", which is the only question the
consumers in §7 ask.

## Where to read more

- [Queries and their Meaning](/docs/design/semantics) — the predicate
  and denotation this page plans for, and weakness/bindness.
- [Evaluating the Fixpoint](/docs/design/evaluation) — the worklist
  fixpoint the resolved sets are handed to.
- [Partitioning a Materialisation](/docs/design/shards) — the layer forest probes and
  reads execute against.
