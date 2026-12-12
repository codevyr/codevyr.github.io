---
title: "Queries and their Meaning"
description: "Folding a bag of verbs into one predicate and one populate, what a statement stands for, and the full reduction in which the statements of a core constrain each other"
weight: 105
aliases:
  - /docs/design/command-algebra/
---

The rest of this chapter talks as though every command had one
predicate and one function: reads evaluate a predicate \(P(c)\), cache
keys hash a filter predicate \(F_c\), and the
[partition](/docs/design/shards) splits a content map \(f_c\) across
layer slices. A command has no such thing to begin with. It is a *bag
of verbs* — `search("foo") where project("linux")` — and each verb
contributes something different, or several things at once. Building
those single objects out of the bag is the first half of this page.

The second half says what a query *selects*, which is not what its
commands denote. A command's denotation is computable from the command
alone; its selection is not, because the statements of a core constrain
each other both ways. Meaning here is the **full reduction** of a join:
every row kept takes part in a match of the whole core. That decides how
a query is executed ([Executing a Query](/docs/design/evaluation)) and,
because such an answer cannot be named cheaply, what the caches are
allowed to store ([From Result to Cache](/docs/design/derivation)).

Each substatement carries exactly one command, and each command
belongs to exactly one substatement; per-substatement and per-command
are the same indexing, and this page says "command" for both.
Throughout, \(c\) is an assembled command, and subscripting by \(c\)
means *that command's*: \(F_c\) its filter predicate, \(U_c\) its
combined populate, \(f_c\) its content map, \(N_c\) its selection.

## 1. What a verb denotes {#what-a-verb-denotes}

Each verb denotes a functional contribution. A content verb
**populates**: `search("foo")` denotes a **populate** \(u\) — a
function that takes a corpus slice \(A\) (the content rows of some set
of layers) and returns the **content** it writes for *just that
slice*. That content may be rows *derived from* \(A\) — for `search`,
the byte-range matches found in the slice's text; for `loc`, a
resolved file position — or rows *added outright*, like a new file in
an incremental layer; either way it depends on nothing outside \(A\)
and the verb's own arguments. Writing content is what distinguishes a
populate from a filter, which only keeps or drops rows that already
exist. An added-outright populate is a constant function of \(A\), and
constants are union-additive (\(X = X \cup X\)), so such populates
satisfy the
[layer-decomposability axiom](/docs/design/shards/#decomposition-axiom)
trivially. The names track the code: the engine fills a layer's rows
by running the verb's populate closures. `project("linux")` denotes a
**predicate** on rows. Verbs are the units of *composition*: the
sections below fold them into the command (§2), compose one selection
\(\sigma_{F_c}\) from its filters (§3) and one union of populates from
its content verbs (§4), and evaluation happens at the composed level —
what a command contributes to its statement's materialisation is the
content map \(f_c(A)\) (§5).

## 2. Assembling the command {#assembling-the-command}

A command is its verbs folded in source order. Write
\(\langle v \rangle\) for the one-verb command and \(\triangleright\)
for the fold step:

$$c \;=\; \langle v_1 \rangle \,\triangleright\, \langle v_2 \rangle \,\triangleright\, \dots \,\triangleright\, \langle v_m \rangle$$

\(\triangleright\) merges per verb *tag*, and each tag hardcodes one of two
behaviours: **override** — a verb replaces one with the same tag that was
held for the statement's block by a `context` line (a statement's
`project("b")` in braces whose `context project("a")` line holds `a`), or
**accumulate** — both survive (`search("a") union search("b")`, or filters of
different kinds). Within one statement two terms of one kind — name, type,
project, package, relationship — are refused (`project("a") project("b")`
is an error that offers `or` and `and`), so override never happens between a
statement's own terms. This is the algebra of record update (Z notation's
function override): **associative**, so the fold needs no parentheses,
but **not commutative**, since override gives the later verb
precedence — between what a `context` line holds and what is written; a statement's
own terms commute, since no two of them are of one kind, and so do
`context` lines of one block, since no two of them set one kind. Nothing
else reaches a statement from around it: a word written on a statement acts
on that statement only. \(H(c)\) hashes per-verb inputs in source order
([layer-keys §4](/docs/design/layer-keys/#command-hash)). The adopted
[filter-expressions design](/docs/design/filter-expressions) codifies
this per-tag table into a single law — a record of per-dimension
slots, where positive slots replace and exclusions accumulate — and
extends it over boolean slot *expressions* rather than single verbs.

A verb can carry **several aspects at once**, contributing each to a
different slot of \(c\): `search` both *populates* and contributes a
**selector branch** — its match predicate is an alternative way into the
index (§6), not a narrowing of one; `project` only filters; the aspects
a verb lacks are no-ops in the fold. Which slot a contribution lands in
decides how it combines with its neighbours — branches disjoin, filters
conjoin — so the distinction is not bookkeeping. The rest of this page
combines the surviving contributions, one aspect at a time.

## 3. Filters compose {#filters-compose}

Each filter \(\gamma\) of the assembled command induces a **selection**
\(\sigma_\gamma\): the function keeping exactly the rows that satisfy
\(\gamma\). Selections compose as functions, and composing them is the
same as conjoining their predicates:

$$\sigma_{\gamma_1} \circ \sigma_{\gamma_2} \;=\; \sigma_{\gamma_1 \wedge \gamma_2} \;=\; \sigma_{\gamma_2} \circ \sigma_{\gamma_1}$$

— order never matters, which is why every page writes one combined
predicate \(F_c = \bigwedge_j \gamma_j\) rather than a composition chain.
Nothing here is conjunction-specific: \(\sigma\) is defined for any
Boolean predicate tree — \(F_c\) itself carries And/Or/Not nodes, and
§6 puts a disjunction of selector branches on top of it — and any such
tree normalises to a disjunction of conjunctions. Conjunction is merely
the law by which *separate* filters combine.

\(F_c\) and \(\sigma_{F_c}\) live in different categories — the
predicate is the syntactic object cache keys hash
([layer-keys §2](/docs/design/layer-keys/#filter-hash)), the selection
is the function evaluation applies — and the map from predicate to
selection is many-to-one: equivalent but structurally different trees
induce the same selection while hashing apart. So the predicate carries
strictly more than the selection does, and the surplus is its shape. That
is harmless here — at worst a redundant materialisation — but it is why
the two are never used interchangeably.

## 4. Content verbs union {#content-verbs-union}

Content verbs, by contrast, do *not* compose sequentially: no content
verb reads another's output — their mutual independence is a keying
requirement
([layer-keys §4](/docs/design/layer-keys/#command-hash))
— so several populates combine by pointwise **union**,
\((u \cup u')(A) = u(A) \cup u'(A)\). Write \(U_c\) for the command's
**combined populate**, with \(u_1, \dots, u_n\) the populates its
content verbs contribute (\(n \le m\), one per content verb; a
different letter than the folded verbs \(v_i\)):

$$U_c \;=\; u_1 \cup \dots \cup u_n \qquad U_c(A) \;=\; u_1(A) \cup \dots \cup u_n(A)$$

Applied to a slice \(A\), \(U_c(A)\) is every row any of the command's
populates writes for \(A\) — for `search("foo") union search("bar")`, all
matches of `foo` in \(A\)'s text plus all matches of `bar`, unfiltered.
A command with no content verb is the case \(n = 0\), where the union has
no terms and \(U_c\) is the constant \(\emptyset\) — the unit of union,
and the reason every statement below can quantify over *all* commands
rather than over the content-bearing ones.

## 5. The content map {#content-map}

A statement's materialisation
([terminology](/docs/design/overview/#terminology)) is assembled as the union
of per-command node groups. The content
map defined here is per command — it is what command \(c\) contributes
to that union. What a read of a command's layers *observes*
is computed from an input slice \(A\) in two steps: run each content
verb's populate on \(A\) and union their rows, then keep the rows that
pass the combined filter \(F_c\). The content map \(f_c\) is that
two-step recipe written as one function, composing the two objects the
previous sections built — §4's combined populate and §3's selection:

$$f_c \;=\; \sigma_{F_c} \circ U_c$$

— read right to left: \(U_c\) applies first, the selection after. The reason to name this composite at all: the
[partition](/docs/design/shards) needs *one function per
command* that it can aim at different layer slices and split
across them, and \(f_c\) is that function.

The composition is the *semantic* definition; physically its two factors
apply at different times. Materialisation **stores the populates' output
unfiltered**: no \(\sigma_{F_c}\) runs over the rows being inserted. At
most, \(F_c\)'s object-narrowing part (today: `project(...)`) and any
fused container scope restrict the corpus the populate *reads* —
`search` skips a filtered-out project's content entirely, while `loc`
consults \(F_c\) not at all (its own arguments fix what it reads). The
selection \(\sigma_{F_c}\) then applies at **read time**: every read of
the command's layers conjoins \(F_c\) with the layers' row ids in one
emission query, so reads observe exactly \(f_c\) even though the stored
rows are the unfiltered union.

There is no circularity here: \(F_c\) is **not** a function of the
populates — filters and populates are disjoint slots of \(c\)
([acyclicity](/docs/design/layer-keys/#acyclicity)). A dual-aspect
verb like `search` contributes its populate to the union, while its
match predicate joins the command's predicate \(P(c)\) as a selector
branch (§6), not \(F_c\). Lowercase \(f_c\) is a function on rows;
uppercase \(F_c\) the predicate it applies; the composition order reads
populate-then-filter.

Because a selection acts row by row and a union of additive maps is
additive, \(f_c\) is additive — splittable across disjoint inputs —
whenever each populate \(u_i\) is. (Only that direction: a non-additive
populate whose stray rows the filter happens to discard would leave
\(f_c\) additive anyway, so additivity of the composite proves nothing
about its factors.) What that additivity buys,
and why it is the whole caching story, is the
[layer-decomposability axiom](/docs/design/shards/#decomposition-axiom).

## 6. The command's predicate and its denotation {#denotation}

\(F_c\) is not everything a command asserts about a row. A **selector
branch** — a name pattern, a `search` match, a `loc` position — is not
a filter narrowing a set that already exists but an alternative way in,
and a command may carry several: in `search("open") union search("close")`
the two selectors are OR-ed, so the command matches either (two names are one
name expression, `func("open") or "close"`, one branch). Conjoining branches
would be wrong. A command's own **predicate** is therefore its filters
conjoined with the *disjunction* of its branches,

$$P(c) \;=\; F_c \,\wedge\, \bigl(b_1 \vee \dots \vee b_r\bigr)$$

(the second factor dropped when the command has no branch), and its
**denotation** is what that predicate picks out of \(\mathrm{Inst}\),
the universe of symbol instances the query can see:

$$D(c) \;=\; \llbracket P(c) \rrbracket \;=\; \{\, x \in \mathrm{Inst} \;:\; x \models P(c) \,\}$$

\(D(c)\) is computable from \(c\) alone — no other part of the query
appears in it. That independence is exactly why it is not the answer,
and why it is the right place to start looking for one.

## 7. What a statement selects {#selections}

A query is a forest of *substatements*
([terminology](/docs/design/overview/#terminology)), each holding a
command and a **scope** of child substatements. What a substatement
selects is narrower than its denotation: the lines between it and its
neighbours must hold.

```askl
func("processRequest") {   /* substatement A: functions named processRequest */
    "validate"             /* substatement B: symbols named validate */
}
```

A keeps the instances of `processRequest` that refer to `validate`, and B
the instances of `validate` such an instance refers to. Write \(N_c\) for
command \(c\)'s selection. This section states the law the engine is held
to, in the form its reference evaluator (`askld/src/reference_answer/`)
computes it; the user-facing statement of the same law is
[Instances and the word `symbol`](/docs/syntax/#symbol) and
[Required and optional statements](/docs/syntax/#required-and-optional-statements).

**A statement stands for instances.** A symbol can have several
instances: a declaration and a definition, one definition per driver of a
name the index merges. The conditions in a statement's braces must hold of
*one thing*, and what a thing is depends on the statement. Write
\(\mathrm{sym}(x)\) for the symbol of an instance \(x\) and
\(\mathrm{inst}(s)\) for the visible instances of a symbol \(s\). The
**thing** of a row \(x\) in statement \(c\) is

$$\tau_c(x) \;=\; \begin{cases} \mathrm{inst}(\mathrm{sym}(x)) & \text{if } c \text{ says } \texttt{symbol}, \text{ or } x \text{ is a container row} \\ \{x\} & \text{otherwise} \end{cases}$$

An unmarked statement judges each instance alone, so a declaration and a
definition are two things. A statement written with the word `symbol`
stands for the whole symbol, the union of its instances, and each line of
its braces may be met by a different instance. A container row (instance
type `Containment`) is one place of a module, a directory or a Go
package, one per file: a container is one thing by nature, in all its
places, and `symbol` on it changes nothing.

**Lines.** A child \(c\) is related to its parent \(p\) by the
relationship words \(w\) written on it, all four when none is
([the default](/docs/syntax/#default-relationship)). Write \(u \sqsupseteq
v\) when instance \(v\) lies in the depth-first interval of instance \(u\)
in the same object, as the traversal mode in force reads it
([Containment §4](/docs/design/containment/#modes)), and
\(\mathrm{refs}_w(u)\) for the reference rows that belong to \(u\) and pass
the test of \(w\) (a plain reference belongs to every declaration around
it; a `declares` or `holds` row only to the one it sits directly in). A
row \(x\) of the parent and a row \(y\) of the child are **related** when
some place of the parent's thing holds the child's thing, or refers to the
child's symbol:

$$x \sim_{p,c} y \;\iff\; \exists\, u \in \tau_p(x).\;\; \bigl(\texttt{has} \in w \,\wedge\, \exists\, v \in \tau_c(y).\; u \sqsupseteq v\bigr) \;\vee\; \bigl(\exists\, r \in \mathrm{refs}_w(u).\; \mathrm{tgt}(r) = \mathrm{sym}(y)\bigr)$$

A containment line reaches the **held instance**: \(\tau_c(y)\) is \(y\)
itself unless the child says `symbol` or is a container. A reference line
reaches the **named symbol**, so every instance of it: a reference names
no instance. And the relation reads \(x\) only through \(\tau_p(x)\): the
conditions in a statement's braces hold of one of what it stands for.

**The core.** The required statements of one top-level statement (§9) are
its **core**, joined by the lines \(L\) between them. A row of a core
statement survives when, for every line of the core at that statement, it
is related to a surviving row at the other end:

$$N_c \;=\; \Bigl\{\, x \in D(c) \;:\; \forall\, (c, n) \in L.\;\; \exists\, y \in N_n.\;\; x \sim y \,\Bigr\}$$

with \(\sim\) taken parent to child whichever end \(c\) is. The answer is
the **greatest** solution of this system. The least will not do: every
condition demands a witness, so the all-empty assignment is a solution of
any nested query. A core is a tree (a label use inside the statement that
defines it is refused, so no line closes a cycle), which makes it an
acyclic join, and its greatest solution is the **full reduction**: every
row of every core statement takes part in at least one match of the whole
core. Semi-joins along every line, both ways, until nothing changes,
compute it.

Sibling children therefore **conjoin**: `func { "a" ; "b" }` keeps the
functions that refer to `"a"` *and* to `"b"`, and a child that selects
nothing empties its parent. Disjunction is written inside a *single*
command: in `func { "a" or "b" }` the one child's name expression is a
disjunction (§6). The `;` that conjoins does so only inside a scope:
between top-level statements `;` separates whole answers, which are
unioned into the query's result
([From Result to Cache §2](/docs/design/derivation/#decomposition)) and
impose nothing on each other.

Emptiness is all or nothing inside a core: once one statement is empty,
its neighbours lose every witness, and so on until every one is. The
engine reports it once, where it starts. A statement that matched nothing
gets its no-match warning; a statement whose matches all failed a line
gets one note naming the two ends, and, when the engine has checked that
the query with `symbol` on one end finds results, a second sentence
naming that end:

```text
`"__weak"` matched symbols, but none of them relate to `func("hyperv_cleanup")`. Another instance of the same symbol does: write `func("hyperv_cleanup") symbol`.
```

**Optional statements** are not in the core and narrow nothing. Each is
derived, after its core, from the final rows of its one neighbour toward
the core: its parent when it hangs below the core, its child when it
stands above it. For an optional \(o\) with that neighbour \(n\):

$$N_o \;=\; \bigl\{\, y \in D(o) \;:\; \exists\, x \in N_n.\;\; x \sim y \,\bigr\}$$

again parent to child whichever end \(o\) is. An optional statement below
another optional statement is derived from what that one ended with.

**What a statement keeps.** \(N_c\) decides what matches. What the
statement *keeps*, \(K_c \subseteq N_c\), is the rows that witness its
lines. A line **narrows** its parent when both ends are in the core, or
the parent is an optional statement derived through it; it narrows its
child when both ends are in the core, or the child is an optional
statement derived from it. Write \(x \sim^{\circ} y\) for the relation of
§7 with \(u = x\): \(x\)'s own interval, not every place of its thing.

- A statement with child lines that narrow it keeps the rows that witness
  one of them: \(K_c = \{\, x \in N_c : \exists\, \text{narrowing } (c, n).\; \exists\, y \in K_n.\; x \sim^{\circ} y \,\}\).
  For a row that is its own thing this removes nothing; of a container,
  or of a statement that says `symbol`, it keeps the instances from which
  a line starts.
- A statement with children and no line that narrows it keeps
  \(N_c\).
- A statement without children, reached by a line that narrows it, keeps
  the rows a place of a kept parent thing holds, and the rows of a symbol
  a reference from such a place names. A symbol of it none of whose rows
  is kept this way keeps all its rows. Reached by nothing that narrows
  it, it keeps \(N_c\).

Lines are still followed from things: a place that is not kept still
relates its thing. `mod("amdgpu") { has func("amdgpu_device_init") ; has
func("amdgpu_driver_load_kms") }` keeps the module, whose two functions
are defined in different files, and of its 931 places the two files that
hold them. A node's popup lists every instance of its symbol, paged from
the [instances endpoint](/docs/api#instances), whatever its statement
kept.

**Reads bound the selection.** The engine computes \(N_c\) and \(K_c\)
with reads of the database, each bounded
([Executing a Query](/docs/design/evaluation),
[Bounded Results](/docs/design/bounded-results)). A read that comes back
**whole** returns exactly what it asks for: a statement's own read is
\(D(c)\), a core's read is the \(K_c\) of each of its statements. A read
that comes back **cut** returns a subset: every row it keeps is a row of
the full reduction, rows may be missing, and the statement says "at
least" in its warning. The reference evaluator holds the engine to both:
where the engine's answer is whole its rows are the evaluator's, and
where it is cut every row it draws is one of the evaluator's.

## 8. Labels, `forced` and `quiet` {#labels}

A **label** `@a` on a statement \(s\) holds what \(s\) stood for and
ended with: the thing of each row it kept, whole,

$$H_a \;=\; \bigcup_{x \,\in\, K_s} \tau_s(x)$$

so a container with all its places, and, when \(s\) says `symbol`, every
instance of its symbols. A **label use** `#a` is a statement like any
other. Unmarked, it stands for those instances: its candidates are the
rows of \(H_a\) that pass its own words. Written `#a symbol`, it stands
for their symbols: every visible instance of a symbol of \(H_a\) that
passes its own words. From there the rules of §7 apply unchanged, so

```askl
@a func("hyperv_cleanup") { "hv_set_msr" } ; #a { "__weak" }         /* the use is empty */
@a func("hyperv_cleanup") { "hv_set_msr" } ; #a symbol { "__weak" }  /* kept */
```

on the kernel: the label holds the x86 definition that calls
`hv_set_msr`, and the `__weak` default is another instance of the same
symbol. A label is used only by a later top-level statement. A use inside
the statement that defines it is refused when the query is parsed:

```text
label `c` is defined in this same statement: a label used inside the statement that defines it is not executable yet; define it in an earlier statement, separated by `;`
```

A statement written with `forced` is a component of its own: it is
selected by itself, as a top-level statement is, and its line is drawn to
its parent without requiring anything of it
([forced](/docs/syntax/#forced)). A statement written with `quiet` is
computed like any other and is not drawn, nor are the statements in its
braces.

## 9. Required statements and bindness {#required-and-bindness}

Two related but distinct properties govern how substatements participate in a
query, at two different levels.

The language states the first as one rule (decision 7; the user-facing page
is [Required and optional statements](/docs/syntax/#required-and-optional-statements)):
**a statement is required when it names a start -- a name, a glob, a
source -- is written with `some`, or lies between two that do; the required
statements of a top-level statement are its core; every other statement is
optional.** The engine asks that rule in one place
(`askld/src/statement/role.rs`); this section says what it means for the
composition.

### 9.1. Required and optional (command-level, compositional) {#required-and-optional}

**The role answers: does this command's selection constrain its neighbours?**
A required substatement is in the core, and every line of the core narrows
both of its ends (§7): a parent survives only if it relates to something the
required child kept, and the child only if it relates to a surviving parent.
An optional substatement is a display echo. It is derived after its core from
the final rows of its neighbour toward the core, contributes nodes and edges
to the result graph, and never removes a row from that neighbour, so an empty
match cannot eliminate its parent or its children.

The neighbour is on whichever side the core is. In `{{"a"}}` the leaf is the
core, the inner braces are derived from it and the outer braces from the inner
ones. The same optional command therefore means the same thing whichever side
of the braces it is written on: `X { data }` and `data { X }` both leave `X`
standing when the optional half matches nothing.

A substatement **starts something** when a word of it names a start (a name,
a glob, or a source: a label use, `search(...)`, `loc(...)`, a layer
literal), or it is written with `some`. A name is a name wherever it is
written — an expression of names, `"x" or "y"`, pins a set as tightly as
`"x"` does, and makes its command constraining even though it is a filter;
an `or` names a start only when every part does. Type predicates stay
structural, so bare `func` and `func or data` start nothing. `some` makes a
statement constraining without naming anything: `"vfs_read" { some func }`
keeps vfs_read only if it relates to a function, and the functions are still
derived from vfs_read's rows, never enumerated.

Which of the others are required is decided per top-level statement, on its
**query graph**: a vertex per substatement, an undirected edge per scope
nesting and per label use whose provider is in the same statement (a label
from an earlier statement is an evaluated input, not a neighbour). The
constraining substatements are always required. For the rest:

> A substatement that starts nothing is required iff it reaches two
> different constraining substatements along two routes that share no
> substatement but itself.

Joined at the substatement, two such routes are a simple path between two
constraining substatements, so the required substatements of a statement are
exactly the union of those paths — **one core per statement**. A
substatement that bridges two constraining parts joins them; one that only
hangs off them is a display echo. Plain reachability would not do: in
`"a" { func ; "b" }` both routes from `func` leave through `"a"`, so `func`
bridges nothing and stays optional. (A *minimum* connecting tree would be
NP-hard to find and not unique; the union of all simple paths is unique,
independent of evaluation order, and cheap — a two-unit max-flow per
substatement.)

The consequence worth internalising: a substatement between two constraining
neighbours is required, whichever side they are on. `func { "a" ; "b" }`
asks for the functions that call both — so `func { "nonexistent" ; "b" }`
is empty, not "b's callers": the query asks for nodes matching the
pattern, and there are none. And a substatement **between a required parent
and a required child is required**. In

```askl
all where func {{ "b" }}
```

the outer command is required (`all`), the leaf `"b"` is required, so the
bare middle scope has a route to each and constrains: only callers of `"b"`
that the outer level also relates to survive. Drop the `all where` and the
outer command is a bare type selector: `"b"` is the only constraining
substatement left, nothing has two to bridge, and the same query becomes an
echo that shows *every* caller. Give the outer command a name instead of
`all where` and it is required again, by either route.

Labels make the graph more than a tree. In
`func { "a" { @c } ; "b" { #c } }` — an `a` and a `b` that call the same
callee — the label closes the cycle `func`–`a`–`@c`–`#c`–`b`–`func`, so the
bare `@c` is required as well as `func`. The engine refuses a label use
inside the statement that defines it (§8), so every core it executes is a
tree; the rule already covers the cycle.

### 9.2. Bindness (component-level, outcome) {#bindness}

**Bindness answers: does this component demand instances at all?**
A **component** is one or more statements connected by label
references — the unit at which a query is asked whether it wants
anything. A binding component wants results; a non-binding one is
structure or directive. `context project("ucx")` is non-binding — it
configures the query. Every top-level statement is binding: a top-level
statement that starts from nothing definite is refused, `{{}}` included, and
the refusal offers the
statement started from every match, with `some` in front of the
statements of its braces and without (`func { data }` →
`all where func { some data }` or `all where func { data }`).

A `context` line is non-binding *by construction*, not by inspection: its
words are installed on its block, and it keeps none of its own — not even
the ones the blocks around it hold. That matters once a query has more
than one `context` line, since each is built with the others before it
already in effect; without the rule a later line would carry the earlier
one's constraints and read as a constraint-only component, failing the
satisfiability check it is not subject to.

An **anchor** is a verb that can produce instances on its own: a name
pattern, `search(...)`, `loc(...)`, a layer
literal, or `all` (top level only). Everything else — bare type selectors,
`project(...)`, a `context` line — is a pure constraint, whose denotation is
the whole index and which therefore only ever narrows what an anchor
produced. A component of pure constraints denotes nothing worth
materialising, which is why it is rejected rather than answered.

### 9.3. `all` bridges the two levels {#select-bridges}

`all` (top level only) is the user-visible verb for both properties.
Inside braces `some` makes a statement required, and anchors nothing: it is
read from its neighbours' rows. For `all`:

- at the **component** level it declares the component binding — and since it carries
  an always-true anchor, an `all`-bearing component is always satisfiable
  (`all where …` enumerates everything its filter allows, bounded by the
  read cap: [Bounded Results](/docs/design/bounded-results));
- at its **command** it makes the command required — wanting instances
  *here* means this command's selection participates in the composition,
  so an `all`-carrying command always starts something.

The roles otherwise keep their defaults, and one invariant links the two
levels: **an anchored command is never optional**. Every anchor either is a
constraining selector or carries a name constraint, so an anchored command
starts something (§9.1) outright. That is what keeps the planner and
the composition talking about the same query. Only a statement whose own
words can be read alone is probed
([Planning §3](/docs/design/planning/#anchors)), and every such statement is
required; an optional statement is never probed and never read alone, only
derived from its neighbour's final rows. So no read the planner places
imposes a condition that §7 does not.

## Where to read more

- [Executing a Query](/docs/design/evaluation) — the reads that compute
  §7, in the order the engine makes them.
- [Planning from Measured Cardinality](/docs/design/planning) — probes,
  the estimator, and where each read ends.
- [Bounded Results](/docs/design/bounded-results) — what a cut read keeps
  and says.
- [Partitioning a Materialisation](/docs/design/shards) — the forest
  \(f_c\) is split across, and the theorems the split satisfies.
- [Layer Keys and Hashing](/docs/design/layer-keys) — how \(F_c\) and
  the per-verb inputs become the cache keys \(H(c)\).
