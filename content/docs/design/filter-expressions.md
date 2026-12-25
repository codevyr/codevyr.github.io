---
title: "Filter Expressions"
description: "How the words of a statement are parsed, classified and compiled: tests joined with or, and, not; sources joined with union and filtered with where; relationship words; one expression per kind; and what a context line replaces"
weight: 107
---

A statement is a handful of words: `"main" or "Run" project("kueue")`,
`#x where func and not "len"`, `{ calls or holds }`. The
[syntax reference](/docs/syntax/#one-expression-per-kind) says what a user
may write and what each refusal prints;
[Queries and their Meaning](/docs/design/semantics/#assembling-the-command)
says what the assembled command denotes. This page sits between the two: how
the engine turns the words into that command — which shapes the grammar
accepts, how the builder classifies them, what it refuses, and what the
words compile to.

## 1. The grammar owns shapes, the builder owns classes {#surface-syntax}

The grammar (`askld/src/askl.pest`) knows no verb by name. A word is an
identifier with an optional argument list, a string (`"x"`, `g"x*"`), a
label (`@x`) or label use (`#x`), or one of the few words whose parentheses
are not an argument list (`hide( … )`, `unhide( … )`, `any(type)`,
`forced( … )`). Words join into a `compound_filter`:

```pest
or_kw    = @{ "or"    ~ !XID_CONTINUE }
and_kw   = @{ "and"   ~ !XID_CONTINUE }
not_kw   = @{ "not"   ~ !XID_CONTINUE }
union_kw = @{ "union" ~ !XID_CONTINUE }
where_kw = @{ "where" ~ !XID_CONTINUE }
group           = { "(" ~ nl ~ nest_in ~ compound_expr ~ (nl ~ where_kw ~ (nl ~ compound_filter)*)? ~ nl ~ nest_out ~ ")" }
compound_filter = { not_kw* ~ comp_atom ~ ((or_kw | and_kw | union_kw) ~ nl ~ not_kw* ~ comp_atom)* }
statement_term  = _{ where_kw | compound_filter }
```

The keywords are guarded so that an identifier such as `order` does not
split. One grammar rule serves `or`, `and` and `union` alike: which words may
be operands of which is the builder's question, so every misuse reaches code
that can answer it with a span and the form to write instead of pest's list
of expected tokens.

Precedence is not layered into grammar rules. The builder hands the flat
sequence to a Pratt parser: `not` binds tighter than `and`, `and` tighter
than `or`, and, in an expression that holds a source, `union` loosest of all
(`verb/compound.rs`, `verb/source.rs`). Whitespace is no operator, so
operators bind tighter than it: in `func or method "foo"` the `or` forms
first, and `"foo"` is a term beside it.

Three details of the surface follow from the grammar:

- A trailing operator continues a statement onto the next line; a newline
  before an operator ends it. Newlines are free inside parentheses.
- A `(` right after a word is its argument list, spaces included:
  `func ("foo")` is `func("foo")`, not `func` and a group.
- Groups and braces count their nesting, and a query nested more than 64
  deep is refused by the grammar itself (`nesting_too_deep`), before any
  recursive pass over the tree could overflow a stack. A run of `not` is no
  nesting, so `not not` is refused separately before the expression is
  built.

## 2. Three families of terms {#aspect-record}

Each term of a statement is one of three things, and the builder keeps them
apart.

**Tests** are true or false of one candidate: a name or glob, a type word
(`func`, or `func("x")`, which is a type and a name together), `project(…)`,
`package(…)`, and expressions of them under `and`, `or`, `not` and
parentheses. A test expression is built into a `PredicateExpr` tree and
wrapped in one verb, `CompoundVerb`.

**Sources** are sets fixed before any candidate is looked at: a label use
(`#x`, `use("x")`), `search(…)`, `loc(…)`, `layer { }` and `all`
(`Verb::is_source`). A term that holds a source, `union` or `where` goes to
its own builder (`verb/source.rs`), which classifies every sub-expression as
source, filtered source or test, and refuses the mixtures: `union` takes
sources, `and`/`or`/`not` take tests, `where` follows a source, and where
`union` meets `where` parentheses are required. Each refusal prints the
rewrite, which the [syntax reference](/docs/syntax/#sources) tabulates.

A test after `where` filters its source and adds nothing of its own. A name
there would otherwise be a branch of the statement (`#x where "a"` would be
x *and* every `a`), so the builder wraps such a test in `WhereTest`, which
offers only its predicate, as a filter.

**Relationship words** (`has`, `refs`, `declares`, `holds`, `calls`,
`writes`, `takes`, `reads`) say how a statement is reached from its parent.
An expression of them never becomes a `CompoundVerb`: it is consumed as a
single word would be. An `or` of words is a line of either, the union of the
words' edges. `and` and `not` are read on the parent–child pair as a whole
("it both calls and writes it", "it refers to it and never calls it"): one
parent instance and one target symbol, judged over all the lines between
them, which no single row test can decide. A line that states no role leaves
its pair undecided; a pair is kept only where the expression is known true,
and under `no` an undecided pair counts as present. A conjunction no pair
can make true (`calls and not refs`) and a double negation are refused. See
[the pair test](/docs/syntax/#pair-test). A test and a relationship word in
one expression are refused with both readings spelled out (`func or calls` →
`calls func`, or the two statements `func; calls`).

Inside a test expression a word contributes only its predicate. The gate is
per verb, `Verb::compound_admission`: names, globs, type words, `project`
and `package` are admitted; `hide`, `unhide`, `any(kind)`, labels, `some`,
`forced`, `symbol`, `quiet`, `context`, `nested` and `unnest` are refused,
each with a message that says where to write it. Expressions are refused inside a `layer { }`
block outright, since the words there act while they are being built.

## 3. One expression per kind {#dimensions-and-slots}

A test has one or more **kinds**: name, type, project, package; a
relationship expression has the kind relationship (`verb/kind.rs`). An
expression takes every kind of its atoms, positive or negated:
`"main" and not "len"` is one name expression, `"main" or func` is of the
name and the type kind at once.

Once a statement's terms are read, and before its braces are built, the
statement builder checks that no two terms share a kind
(`two_of_a_kind`). Two of one kind side by side are refused, and the
message joins them both ways, with `and` and with `or`. Terms of different
kinds conjoin in any order. Sources, hiding words and statement words have
no kind and are outside this rule.

The builder also refuses a conjunction that can never match, wherever it
stands in the expression (`never_matches`). It is decided on the compiled
predicate, not on the text: each leaf says which columns of a symbol row it
fixes (one leaf name, one type set, one project, a package prefix), the
expression is expanded into a disjunction of conjunctions of those facts,
and the conjunction is refused when every way through it fixes one column
twice, incompatibly. A `not` fixes nothing, so `"a" and not "a"` is not
refused. Packages exclude each other only when neither lies under the
other. The expansion stops at 64 conjunctions; past that nothing is said.

**What anchors.** A term *names a start* when it can drive a read on its
own. A name, a glob and a typed name do; a bare type word, `project` and
`package` do not. For an expression (`first_positive_anchor_kind`): a
conjunction names a start when one of its parts does, a disjunction only
when every part does, and nothing under `not` does. So
`"main" and not g"*Test*"` names a start and `"main" or func` does not;
`func and not g"test_*"` alone at the top level is refused for starting
from nothing, with `all where …` offered.

## 4. What the words compile to {#implementation-notes}

A `PredicateExpr` compiles one-to-one onto the index's filter tree,
`CompositeFilter` (`And`, `Or`, `Not`, `Leaf`): each atom through its own
leaf filter, each operator through the matching constructor. The statement
then folds its terms once (`statement/predicate.rs`) into

$$P(c) \;=\; F_c \,\wedge\, (b_1 \vee \dots \vee b_r)$$

where \(F_c\) conjoins the filter terms — those its block holds, then its
hidden set, then its own — and the \(b_i\) are its branches
([semantics §6](/docs/design/semantics/#denotation)). A test expression
that names a start is one branch; one that does not is a filter term. An
`or` of names is therefore one branch with one no-match probe:
`"mian" or "Rnu"` gets the single warning
`` `"mian" or "Rnu"` matched no symbols ``.

In the filter tree a term that compiles to nothing means *no constraint*:
an `And` drops it and an `Or` widens to it, and under a `Not` it would mean
nothing at all. So every atom admitted into an expression must compile to a
concrete filter (the admission gate of §2), and `Not` and `Or` never meet
the unconstrained case inside one.

## 5. What a `context` line replaces {#slot-cascade}

Nothing carries by itself: a word written on a statement acts on that
statement only, and what holds for a block is written on a
[`context` line](/docs/syntax/#context) of it. Each statement starts from
what its block holds — the `context` lines of the block it is written in
and of every block around it — and adds its own terms
(`ParserContext::derive`, `Command::extend`).

The law between the two:

> A nearer `context` line, or the statement's own term, replaces a farther
> one of the same dimension; terms of other dimensions conjoin; hidings add
> up.

The dimensions that replace are type, project and package
(`verb/mod.rs::Dimension`). A filter term holds its dimension; a named type
selector (`data("x")`), or an expression that names a start, holds none but
still *writes* the type, and what it writes replaces a type its block
holds. So under `context func`, the statement `data or macro` lists data
and macros, exactly as without the line. The relationship and the nesting
mode replace the same way. A statement's own word replaces for that
statement only: the statements in its braces start from the block's
setting again.

Within one block, position decides nothing, so two `context` lines that set
one kind are refused (`ParserContext::admit`); for two tests the message
offers the `or` that joins them on one line. `any(type)`, `any(project)`,
`any(package)` and `any(relationship)` are settings that constrain nothing:
written on a statement or a line, they replace the setting of their kind
the way any other setting does.

Replacement is keyed on the dimension, syntactically, never on whether the
two would conjoin to something empty. A statement can therefore leave its
block's project: under `context project("a")`, a statement that writes
`project("b")` selects in `b`.

## 6. `not` and `hide` {#not-and-ignore}

`not E` is a test of the one statement it is written on, beside its other
tests. A `context` line takes no `not`: the builder refuses it and offers
`hide(E)`, which is what leaves something out of every statement of a block.

`hide` and `unhide` are no tests. They have no kind, go to a separate
aspect of the command, and add up along the nesting in a fixed order — the
blocks farther out first, then a block's lines as written, then the
statement's own words — the last word that covers a symbol deciding
(`statement/hidden.rs`). The resulting hidden set enters \(F_c\) as filter
terms, so every read, probe and scope leaves the hidden rows out before
anything is selected. The user-facing rules and the notices are in the
syntax reference under [hide](/docs/syntax/#hide).

Negation is closed-world, per term, against everything indexed: `not func`
holds of data, macros, files, directories — every symbol whose type is not
a function.

## 7. Worked examples {#worked-examples}

Each line is checked against the dev server; the comment says what the
builder makes of it.

```text
"main" or "Run"                        // one name expression, one branch
"main" and not g"*Test*"               // one name expression; names a start
func and not g"test_*"                 // names no start: refused at top level, `all where …` offered
"open" "close"                         // two name expressions: refused, `and` and `or` offered
"a" and "b"                            // never matches: refused, `"a" or "b"` offered
#x func                                // a test beside a source: refused, `#x where func` offered
"main" { calls or holds }              // one relationship, the union of two
"main" { func and calls }              // refused: `calls func`, side by side
"main" { func or calls }               // refused: `calls func`, or `func; calls`
"main" { context func; data or macro } // the expression writes the type: data and macros
"main" { context project("linux"); project("kueue") func }
                                       // the statement's project replaces the line's: kueue
```

## 8. Why this shape {#state-of-the-art}

Systems that face nested scopes, typed filters and conflicts on one key
fall into a few families: refinement only (XPath steps, jq, Kusto
pipelines), whole-key replacement with the nearest setting winning (CSS,
editorconfig, `RUST_LOG` targets), ordered rules (gitignore, iptables), and
full logic (CodeQL, Datalog). askl's `context` lines are the second family:
a key is replaced whole, the nearest setting wins, and nothing is merged
cleverly. Configuration systems that grew per-key merge rules (array
concatenation here, deep merge there) are a standing complaint, and
gitignore's re-include rules are the warning against making exclusion
clever; askl's hidings only add up, with `unhide` as an explicit, ordered
word.

The three families of terms are kept apart for the reason SQL keeps
`WHERE` apart from `ORDER BY`. find(1) let actions such as `-print` take
part in its `-o`/`-a` expressions as always-true primaries, and
`find . -name '*.c' -o -name '*.h' -print` prints only the `.h` files. In
askl a word that is not a test cannot stand in a test expression, and every
attempt to put it there is refused with the spelling that says what was
meant.
