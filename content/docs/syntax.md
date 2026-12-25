---
title: "Askl Syntax Reference"
description: "Complete reference for the Askl query language syntax"
weight: 200
---

Askl is a pattern-matching query language designed for source code analysis. It allows you to find symbols (functions, modules, files), trace dependencies, and build custom views of your codebase.

## Overview

An Askl query consists of **statements** that select and filter code symbols and define relationships between them through **scopes**.

### Basic Structure

```askl
statement1
statement2 {
    nested_statement
}
```

## Core Concepts

### 1. Statements

A **statement** is the fundamental unit of an Askl query. Each statement contains:

- **Words**: One or more words that define what to select or filter
- **Scope**: Nested statements in braces, if any, that define relationships

#### Statement Separation

Newlines separate consecutive statements:

```askl
"foo"           /* First statement */
"bar"           /* Second statement */
```

Semicolons also work as separators (useful for single-line queries):

```askl
"foo"; "bar"    /* Two statements on one line */
```

At the top level the two statements are independent: both run, and their results
are unioned into one graph. **Inside a scope, `;` does something else** — it
separates *sibling* children, and those **conjoin**. See
[Sibling Statements in a Scope](/docs/syntax/#sibling-statements-in-a-scope).

Without newlines or semicolons, words on the same line belong to the same statement:

```askl
func "foo"      /* Single statement: a type and a name, both hold */
```

A statement holds one expression of each kind, so two names on one line are
an error, not two statements: write `"foo" or "bar"` for either, or
`"foo"; "bar"` for two statements (see
[One expression per kind](#one-expression-per-kind)).

A scope `{` must be on the **same line** as its words to attach:

```askl
"foo" { "bar" }  /* "bar" is inside foo's scope */

"foo"
{ "bar" }        /* Two separate statements (scope does NOT attach to "foo") */
```

### 2. Symbol Types

Askl knows eight symbol types:

| Type | Description |
|------|-------------|
| `field` | Struct fields, interface methods (dispatch points) |
| `function` | Functions, methods, procedures |
| `type` | Structs, interfaces, type declarations |
| `data` | Package-level variables, constants |
| `macro` | C/C++ preprocessor macros (`#define`) |
| `file` | Source files |
| `module` | Packages, modules, namespaces |
| `directory` | Filesystem directories |

A type says what a symbol *is*, not where it sits. Which symbol **contains** which — a module its files, a file its declarations, a struct its fields, a function a closure declared inside it — is a tree the indexer writes down and a scope reads; see [Containment](/docs/design/containment/) for the model and [Traversal modes](#traversal-modes) for how far a scope descends it.

### 3. Relationships

A statement in braces is related to its parent, and a word on it can say how.
There are four relationships, one for each mark the report draws, and no edge
is two of them:

| Word | Mark | The parent… |
|------|------|-------------|
| `has` | `▸` | **contains** the child, in the indexer's containment tree |
| `refs` | `→` | **refers to** the child: a token of the parent names it |
| `declares` | `↦` | **declares** the child: an invocation of the macro declared it |
| `holds` | `⇢` | **holds** the child: a slot (a struct field, an interface method) and a function stored in it |

```askl
"foo" { refs "bar" }               /* bar, if foo references it */
mod("mypackage") { has func }      /* Functions contained in module */
file("/main.go") { has "handler" } /* handler, if main.go contains it */
```

Three more words narrow `refs` to the references that say what they do to
their target: `calls`, `writes` and `takes` (also spelled `reads`). All of them
are described under [Relationship Words](#relationship-modifiers).

#### The default is all four {#default-relationship}

A statement in braces with no relationship word on it is reached by **any** of the four: `"foo" { "bar" }` keeps `bar` whether `foo` references it, contains it, declares it or holds it. That is why `mod("pkg") { func }` and `file("/main.go") { "handler" }` work without `has`, and why `"foo" { "bar" }` reads as "foo calls bar" when both are functions, which cannot contain one another. A word says how its own statement is reached, and no other: the statements nested below go back to the default unless a [`context` line](#context) holds a word for their block. Type words — `func`, `mod`, `file`, … — never change the relationship; they only constrain the symbol type.

#### Instances and the word `symbol` {#symbol}

**A statement stands for instances.** A symbol (a function, a macro, a
type) can have several instances: a declaration in a header, a definition in
a source file, one definition per driver of a name they all define. A
statement selects instances, and the conditions in its braces must hold of
one of them. `has` reaches the instance its parent holds. A reference names a
symbol, so it reaches every instance of it.

```askl
context project("linux")
file("/linux/include/linux/fs.h") { has func("vfs_read") { "rw_verify_area" } }
```

This is empty. `fs.h` holds the declaration of `vfs_read`; the definition,
in `fs/read_write.c`, is the instance that calls `rw_verify_area`. When only
another instance would match, the answer's note says so and names the
statement to mark:

```text
`file("/linux/include/linux/fs.h")` matched symbols, but none of them also relate to `has func("vfs_read")`. Another instance of the same symbol does: write `has func("vfs_read") symbol`.
```

**`symbol` makes a statement stand for symbols.** It is a word of the
statement, like `some` or `quiet`, and takes no arguments. The statement then
stands for the whole symbol, all its instances together, and its braces hold
of the symbol: one instance can meet one condition and another the next.

```askl
context project("linux")
file("/linux/include/linux/fs.h") { has func("vfs_read") symbol { "rw_verify_area" } }
/* fs.h, vfs_read and rw_verify_area */
file("/linux/include/linux/slab.h") { has func symbol { "kfree" } }
/* the 8 functions slab.h declares whose bodies use kfree, among them kvfree and kfree_sensitive */
```

The second query reads a header as an API. Without `symbol` it is empty, and
its note offers `has func symbol`. `file("/linux/include/linux/slab.h") {
has func { } }` without the word lists what the prototypes name, not what
the functions do.

Two conditions in one pair of braces must hold of one instance, unless the
statement says `symbol`. The kernel defines `hyperv_cleanup` twice: the x86
definition calls `hv_set_msr`, and a `__weak` default sits in `drivers/hv`.

```askl
context project("linux")
func("hyperv_cleanup") { "hv_set_msr" ; "__weak" }         /* empty: no one definition does both */
func("hyperv_cleanup") symbol { "hv_set_msr" ; "__weak" }  /* hyperv_cleanup, hv_set_msr, __weak */
```

The first says `` `"__weak"` matched symbols, but none of them relate to
`func("hyperv_cleanup")`. Another instance of the same symbol does: write
`func("hyperv_cleanup") symbol`. ``

A Go function has one instance, so there the word changes nothing:
`file("workload_controller.go") { has func("NewWorkloadReconciler") { } }`
in kueue gives the same six symbols with or without it.

**A module, a directory or a Go package is one thing**, with or without the
word, however many files it spans. `mod("amdgpu") { has
func("amdgpu_device_init") ; has func("amdgpu_driver_load_kms") }` keeps the
module, although the two functions are defined in different files. The word
still matters for what a container holds. A [label use](#use-reuse-a-label)
stands for the instances its label found; `#a symbol` for their symbols.

**Strong braces are a filter for a body.** Braces that hold a test (a child
that names a start, or one written with [`some`](#some) or [`no`](#no))
ask only the instances of the statement they follow that have a body; braces
that only list filter nothing. What has a body is what the index records the
text of:

- a definition: a function's, a type's, a variable's (also one written
  without an initializer);
- a macro;
- a file the build read;
- the place of a directory or a module in a file.

A prototype, an `extern`, a forward declaration, a comment and a file no
compilation opened have none, so a required child never asks them. A
prototype in a header is not a caller:

```askl
context project("linux")
file("/linux/include/linux/fs.h") { has func { "kfree" } }         /* empty: fs.h holds prototypes */
file("/linux/include/linux/fs.h") { has func symbol { "kfree" } }  /* the 11 functions fs.h declares whose definitions use kfree */
file("/linux/include/linux/fs.h") { { "kfree" } }                  /* what fs.h's own text uses that uses kfree */
```

The first is empty, and its note names the mark: `` `"kfree"` matched
symbols, but none of them relate to `has func`. Another instance of the same
symbol does: write `has func symbol`. `` The third reaches through fs.h's
references (a reference names a symbol, so it reaches the definitions too):
the four functions it refers to whose definitions use kfree, among them
`putname` and `__register_chrdev`, the macro `__putname`, and `slab.h`, which
it includes. None of the prototypes fs.h declares is among them.

A child that only lists asks nothing, so it lists what a prototype names too.
In `ucx`, `malloc` is a prototype from the C library:

```askl
context project("ucx")
func("malloc") { "size_t" }   /* empty: malloc has no body here to ask */
func("malloc") { }            /* malloc, with size_t, __THROW and __attribute_malloc__ */
```

**Under `symbol` the symbol is asked as a whole.** When one of its instances
has a body anywhere, the lines of all its instances count, the declarations'
too. The kernel defines `cgroup_mutex` with `DEFINE_MUTEX(cgroup_mutex)`,
which names only the macro, and declares it as `extern struct mutex
cgroup_mutex;`:

```askl
context project("linux")
data("cgroup_mutex") { "mutex" }          /* empty: the definition does not name mutex, the extern is not asked */
data("cgroup_mutex") symbol { "mutex" }   /* cgroup_mutex and mutex, through the extern */
```

The first says `` `"mutex"` matched symbols, but none of them relate to
`data("cgroup_mutex")`. Another instance of the same symbol does: write
`data("cgroup_mutex") symbol`. `` A symbol that is only declared everywhere
in the index has no body and is not asked, with the word or without.

**What was not asked is said**, in the warnings, at the statement's words:

| The answer says | What it means, and what to do |
|---|---|
| `` 20 symbols in `has func` are only declared here, so `{ "gfp_t" }` was not asked of them: write `has func symbol` to ask their definitions. `` | The answer is not empty, but the statement met prototypes of functions defined elsewhere that its braces did not ask. Write `symbol` where it says to ask those definitions too. It is said only where a definition exists elsewhere; a count that a read's limit stopped says "at least". |
| `` `func("malloc")` is only declared in this index: it has no body to ask about `{ "size_t" }`. `` | The empty answer is about the index: no instance of the statement has a body to ask, with `symbol` or without. Nothing in the braces changes that; list what its declaration names with `{ }`. |
| `` the `linux` index states no bodies, so `type("file")` could not be asked about `{ has field("f_op") }`: index the project again with a current indexer. `` | The index was written before indexers recorded bodies, so an instance without one may be a definition. The answer stands as far as it goes; index the project again with a current indexer to have it whole (see [what an index states](#what-an-index-states)). |

The first row comes from `file("/linux/include/linux/slab.h") { has func {
"gfp_t" } }`, which keeps the 8 functions slab.h defines whose text
names `gfp_t`; `has func symbol` keeps 28, the 20 declared there and defined
elsewhere among them.

> **Caution: a name the index merges.** Every kernel driver defines its own
> `init_module` and `cleanup_module`, and the index has one symbol for each
> name, with thousands of instances. `symbol` on such a statement asks for
> all of them, and the answer may be cut:
> `file("/linux/drivers/char/ipmi/bt-bmc.c") { has func symbol { } }` says
> ``all 27 symbols in `has func symbol` are here, but not every instance of
> them was read: …``, and the statement in its braces says ``at least N
> symbols in `{ }`: …``. Without the word the same query is the file's
> own functions and what they refer to, read whole.

`symbol` is refused on a [`context` line](#context) (``write `symbol` on each
statement that stands for symbols``), inside a filter expression, and twice
in one statement. Whatever a statement stands for, a node's popup lists every
instance of its symbol, paged ([per-node listings](#paged-listings)).

### 4. Pattern Matching

Name arguments come in two string types:

- **Plain strings** (`"name"`) use exact, case-sensitive matching.
- **Glob strings** (`g"name*"`) opt into wildcard matching — see [Glob Patterns](#glob-patterns-g) below.

A prefix glued to the opening quote selects the string type. The prefix `re"..."` is reserved for future regex support; unknown prefixes are rejected with a parse error.

For plain strings, how a name is matched depends on whether it contains separator characters:

#### Simple Names (Leaf Matching)

A name with **no separators** matches the **last component** of the symbol path. This uses a fast B-tree index lookup:

- `func("handler")` matches functions whose last path component is "handler"
- `"main"` matches symbols named "main" (not "main_helper" or "domain")
- `field("read")` matches fields named "read" across all structs

**Separator characters** depend on the symbol type:
- **Code symbols** (func, type, data, macro, field, mod): `.` `/` `:`
- **Files and directories**: `/` `:` (`.` is NOT a separator — it's part of filenames)

So `file("main.go")` is a simple name (no `/` or `:`) and matches files whose last path component is "main_go".

#### Compound Names (Pattern Matching)

A name with **separators** uses pattern matching across the full symbol path:

- `"cli.Run"` matches symbols containing both "cli" and "Run" tokens in order
- `func("http.Handler")` matches functions with "http" and "Handler" in their path
- `"cli"` will NOT match "click" (exact token matching)

#### Path-based Matching for Files and Directories

The type words `file` and `dir` support additional matching modes:

| Argument | Matching | Example |
|----------|----------|---------|
| Starts with `/` | Exact path match | `file("/src/main.go")` |
| Simple name (no `/` `:`) | Leaf match (last component) | `dir("kueue")` matches directories **named** "kueue" |
| Compound (has `/` or `:`) | Leaf-anchored pattern | `dir("pkg/kueue")` matches "kueue" dirs with "pkg" earlier in path |

For compound dir/file queries, intermediate tokens match anywhere but the last is anchored: `dir("pkg/kueue")` matches directories named "kueue" that have "pkg" somewhere earlier in their path.

To match a token **anywhere** in the path (non-anchored), use `match="contains"`:

```
dir("kueue", match="contains")   // matches any directory with "kueue" in its path
file("main", match="contains")   // matches any file with "main" in its path
```

> **Note:** The `match` parameter has no effect when the argument starts with `/` (exact path match always takes precedence).

#### Glob Patterns (`g"..."`)

A string prefixed with `g` is a **glob pattern**: `*` matches any run of characters (including none). Globbing is opt-in — a `*` inside a plain string is not a wildcard.

```
g"handle*"          // functions starting with "handle"
g"*alloc*"          // anything containing "alloc"
file(g"*.go")       // all Go files
hide(g"*_test")     // leave out test symbols
```

Glob strings work in every name position: bare names, `func()`/`file()`/`mod()`/... (as a start and as a test), `any()` and `hide()`.

**Matching rules:**

- **Anchored**: a glob matches the whole name (the leaf, or for compound patterns the full symbol name). To match anywhere, add explicit wildcards: `g"*handle*"`, not `g"handle"`. For leaf globs you can also pass `match="contains"` to wrap the pattern implicitly.
- **Smart case**: an all-lowercase pattern matches case-insensitively; any uppercase letter makes the match case-sensitive. `g"is*"` matches `IsSorted`, but `g"Is*"` does not match `issorted`.
- **Simple patterns** (no separators) match against the last path component, like plain simple names. Literal characters are normalized the same way symbol names are indexed, so `g"my-app*"` matches a file stored as `myapp_c`.
- **Compound patterns** (containing `.`, `/` or `:`) match the full symbol name, anchored: `g"fmt.Print*"` matches names that start with `fmt.Print`, and `g"/src/*"` matches paths under `/src/`.
- A pattern must contain at least one literal character that survives normalization; bare `g"*"` (and patterns like `g"-*"` whose only literal is stripped) are rejected.

> **Note:** Plain strings remain the right tool for pasted symbol names. A name like `"(*Kubelet).Run"` matches exactly even though it contains `*`, because plain strings never treat `*` as a wildcard.

> **Performance:** Glob matching is served by a trigram index, which needs a run of at least 3 literal characters to narrow the search. Patterns whose literals are all shorter than that (e.g. `g"*ab*"`) fall back to scanning every symbol in scope — prefer a longer literal anchor where possible.

### 5. Argument Types

A word's arguments are typed. There are three primitive types:

| Type | Written as | Example |
|------|-----------|---------|
| String | quoted, optionally with a type prefix | `"vfs_read"`, `g"handle*"` |
| Integer | bare digits, 64-bit signed | `500`, `42` |
| Boolean | the bare keywords `true` / `false` | `true`, `false` |

```askl
search("EXPORT_SYMBOL", whole_word=true, limit=2000)
loc("main.c", 42)
limits(symbols=300)
```

**A quoted value is a string, even when it reads like a number or a flag.**
`limit="500"` passes the *string* `"500"` where an integer is wanted, and
`whole_word="true"` passes a string where a boolean is wanted. Both are errors,
and the error names the spelling to use:

```
search: 'limit' expects an integer, found the string "500" — write limit=500
```

Which type an argument takes follows what it means, not what it looks like.
`case="smart"` stays a string because it is one of three named modes, not a
yes/no.

Literals belong in argument position only. A bare `42` or `true` at the start
of a statement is not a name — to name a symbol called `42`, quote it:
`"42"`.

Every word declares which arguments it takes, and anything else is an error
rather than silently dropped — `func("main", bogus=1)` and `func("a", "b")`
(which reads one name) both fail at parse. Whitespace around `=` is fine:
`limit = 500` and `limit=500` are the same.

## Kinds of Words

A statement is made of **names**, **type words**, **sources**,
**relationship words** and **tests**. Beside them stand the **hiding
words**, the **statement words** (words about the statement itself), and
the **logical** and **set** words that join the others. Inside a
`layer { … }` block stand its **layer literals** (`ephemeral_symbol`,
`ephemeral_instance`, `ephemeral_ref`).

### Names: where a statement starts {#selectors}

**Names add symbols to the result.** They query the database and produce
nodes in the graph. A type word with a name is the type and the name
together. The last three rows are [sources](#sources), which start a
statement too.

| Word | Description |
|------|-------------|
| `"name"` / `g"pattern"` | Select symbols matching a name (exact) or glob pattern |
| `func("name")` | Select functions matching a name |
| `type("name")` | Select types matching a name |
| `data("name")` | Select data symbols (variables, constants) matching a name |
| `macro("name")` | Select macros matching a name |
| `field("name")` | Select field symbols (function pointer dispatch points) matching a name |
| `method("name")` | Alias for `field` — select interface methods / virtual dispatch points |
| `mod("name")` | Select modules matching a name |
| `file("name")` | Select files matching a name |
| `dir("name")` | Select directories matching a name |
| `use("label")` / `#label` | A [source](#sources): the instances a labeled statement selected |
| `search("text")` | A [source](#sources): full-text search, creating a symbol per byte-range match of `text` in indexed source content |
| `all` | A [source](#sources): the whole index at top level, what the parent relates to on the left of `minus` in braces; `all where func` enumerates every function (budget-bounded) |

### One expression per kind {#one-expression-per-kind}

**A statement holds at most one expression of each kind.** The kinds are
name, type, project, package and relationship. Expressions of different kinds
written side by side all hold, in any order: `func "main"` and `"main" func`
are the same, and so are `project("kueue") func("main")` and `func("main")
project("kueue")`. A type word with a name is the type and the name together:
`func("open")` is `func "open"`.

Two expressions of the same kind side by side are an error, and the error
prints both ways to join them:

| Wrong | Write |
|---|---|
| `"open" "close"` | `"open" or "close"` (either), or `"open" and "close"` (both) |
| `"main" not "len"` | `"main" and not "len"` |
| `macro func` | `macro or func` |
| `func("open") data("fops")` | `func("open") or data("fops")` |
| `project("a") project("b")` | `project("a") or project("b")` |
| `has refs` | `has or refs` (either), or `has and refs` (both, [the pair test](#pair-test)) |

```text
two name expressions side by side, `"open"` and `"close"`: a statement holds
one expression of each kind. Join them with `and` (all hold) or with `or`
(any holds): `"open" and "close"`, or `"open" or "close"` (`"open" and
"close"` can never match: a symbol has one name)
```

**A combination that can never match is an error** that gives the `or` to
write: `"a" and "b"` (a symbol has one name), `func and data` (one type),
`project("a") and project("b")` (one project), `package("a/x") and
package("b/y")` (neither lies under the other) — also when it is one part of a
larger expression, as in `("a" and "b") or "c"`. Packages nest, so
`package("k8s.io") and package("k8s.io/klog")` is accepted: it is klog.

`or` joins expressions of any kinds: `"main" or func`, `project("a") or
package("b")`. An `or` is a start only when each of its parts is: `"main" or
func` is main and every function, so alone at the top it selects nothing, as
`func` alone does; inside braces it lists what the parent relates to that is
either.

Inside a scope the contrast with `;` is `or`: `X { A or B }` is one child that
matches either, `X { A ; B }` two children that conjoin
([Sibling Statements in a Scope](/docs/syntax/#sibling-statements-in-a-scope)).
`"open" or "close"` is ONE branch with a single no-match warning; see
[Boolean Operators](#boolean-operators).

Every query group — a *component*: one or more top-level statements with
their nested scopes, joined by label references — must contain at least one
**anchor**: a name (`"foo"`, `g"foo*"`, `func("foo")`),
`search(...)`, `loc(...)`, a layer literal, or `all`. A group made only of constraints
(`func`, `project(...)`, `package(...)`) cannot produce anything on its
own and is rejected with a hint instead of silently returning an empty result.

### Sources: `where`, `union`, `minus`, `intersect`, `all`, `quiet` {#sources}

**A source is a set fixed before any candidate is looked at.** There are
five:

| Source | The set |
|---|---|
| `#x` / `use("x")` | what the statement labelled `@x` selected |
| `search("text")` | the matches of a literal in the indexed source text |
| `loc("file", line)` | the code at one line |
| `layer { … }` | the symbols a layer literal makes |
| `all` | the whole index; in braces, written only left of `minus`, what the parent relates to |

Every other term — a name, a type word, `project(...)`, `package(...)`,
`not …` — is a **test**: something true or false of one
candidate.

**A source is followed by `where` and the tests that filter it.**

```askl
#x where func                          /* the functions among x's rows */
search("TODO") where project("linux")  /* the matches in project linux */
all where func                         /* every function, budget-bounded */
#x where "a"                           /* the rows of x named a */
```

After `where` a name filters too: `#x where "a"` is the rows of `x` named
`a`, not `x` and every `a`. The tests after `where` follow the usual
rules — [one expression per kind](#one-expression-per-kind), and `and`,
`or`, `not` between them: `#x where func and not "main"`. A statement that
writes no source has no `where`: `func "main" project("kueue")` holds its
tests side by side, as always.

**The filter ends at the first word that is not a test.** Relationship
words, labels, `forced` and braces stand outside it and belong to the
statement:

```askl
"p" { #x where func calls }       /* the functions among x that p calls */
@y #x where project("linux") { }  /* labelled, and with a scope */
```

A test after that point, or a second `where`, is refused: a statement has
one filter, and the error gathers the tests into it
(`#x where func where "e"` → `#x where func "e"`).

**`union` joins sources**: its rows are the rows of either.

```askl
#x union #y
search("kmalloc") union search("kzalloc")
#x union search("TODO") { }
```

**Parentheses stand where `union` meets `where`.** A filter after a union
filters the union as a whole, and says so with parentheses:

```askl
(#x union #y) where func     /* the functions among the rows of x or y */
(#x where func)              /* a filtered source in parentheses is that source */
```

`#x union #y where func` is an error that prints the parenthesised form.

#### The set steps: `union`, `minus`, `intersect` {#set-steps}

**The set steps combine sources by their rows.** `minus` and `intersect`
compare **symbols**: a row stays or goes with every row of its symbol.

| Written | Keeps |
|---|---|
| `#a union #b` | the rows of either |
| `#a minus #b` | the rows of `a` whose symbol is not among `b`'s |
| `#a intersect #b` | the rows of `a` and of `b` whose symbol is among the other's (either order gives the same) |

On the kernel, with three labels:

```askl
context project("linux")
quiet @all func(g"vfs_*")             /* the 108 vfs_ functions */
quiet @k func { "kfree" }             /* the functions that refer to kfree */
quiet @r func { "rw_verify_area" }    /* the 24 functions that refer to rw_verify_area */
```

each of these, written after them, answers:

| Written | The answer |
|---|---|
| `#all minus #k` | the 103 vfs_ functions that refer to no kfree |
| `#all intersect #r` | the 10 that refer to rw_verify_area |
| `#all intersect #k intersect #r` | the 2 that refer to both: `vfs_readv`, `vfs_writev` |
| `#all minus #k minus #r` | the 95 that refer to neither |
| `(#all minus #k) intersect #r` | the 8 that refer to rw_verify_area and to no kfree |
| `(#all minus #k) union #r` | 119: the 103, and the 24 of `r`, 8 of them among the 103 |

`quiet` keeps the operands out of the drawing; without it they are drawn
with the result, and the difference cannot be seen.

**`instances( … )` on the right compares exact instances.** `#a minus
instances(#b)` is the rows of `a` that are not rows of `b`; `#a intersect
instances(#b)` the rows in both. The kernel has two definitions of
`hyperv_cleanup`, and both are one symbol:

```askl
context project("linux")
quiet @x func("hyperv_cleanup") { "hv_set_msr" }   /* the definition in arch/x86/hyperv/hv_init.c */
quiet @y func("hyperv_cleanup") { "__weak" }       /* the __weak one in drivers/hv/hv_common.c */
#x minus #y                 /* empty: y holds the symbol */
#x minus instances(#y)      /* hyperv_cleanup, its definition in hv_init.c */
```

`#x intersect #y` is
`hyperv_cleanup` with both definitions; `#x intersect instances(#y)` is
empty, since no instance is in both. The empty `#x minus #y` says what to
write:

```text
every symbol in `#x` is also in `#y`, so `minus` keeps none. `#y` holds other instances of them: write `#x minus instances(#y)` to remove only the same instances.
```

`instances( )` stands on the right of `minus` or `intersect` only.

**Two different set words need parentheses**: `(#all minus #k) union #r`
or `#all minus (#k union #r)`. One word chains, read left to right:
`#all minus #k minus #r` is `#all minus (#k union #r)`, the same 95. An
operand filtered in its own parentheses is filtered alone:
`#all minus (#r where g"*write*")` removes only the 4 functions of `r`
named `*write*` and keeps 104.

**A set expression is the head of its statement.** Its other words —
`where`, `symbol`, a relationship word, `some`, `no` — and its braces act on
the result:

```askl
/* after the three labels above */
(#all minus #k) where g"*read*"              /* 5: vfs_iocb_iter_read, vfs_iter_read, vfs_read, vfs_readlink, vfs_splice_read */
(#all intersect #r) { "fsnotify_modify" }    /* the 5 of the 10 that also refer to fsnotify_modify */
(#all intersect #r) symbol                   /* the same 10, as symbols */
```

Write such words after a parenthesised expression, as above: `#x minus
#y symbol` reads as if `symbol` belonged to `#y`, though it marks the
statement too.

**In braces a set expression is a statement like any other.** It is
[required](#required-and-optional-statements) when it holds a start —
`minus` by its left side, `union` by every operand, `intersect` by either —
so `"a" { #x minus #y }` keeps `a` only when one of its relations is in the
result:

```askl
context project("linux")
quiet @v func(g"vfs_*"); quiet @k func { "kfree" }
dir("/linux/mm") { has func { #v minus #k } }   /* the 10 functions of mm that refer to a vfs_ function that refers to no kfree */
```

In braces, `all` is what the parent relates to, and it is written only left
of `minus`: `{ all minus #w }` lists what the parent relates to outside `w`.

```askl
context project("linux")
quiet "vfs_write" { @w }
"vfs_read" { all minus #w }   /* the 9 that vfs_read relates to and vfs_write does not: new_sync_read, add_rchar, FMODE_READ, … */
```

`"vfs_read" { #w }` lists the other 15, the ones both relate to.

**By symbol is not by name.** The same function in two projects is two
symbols, and a match of `search` is a symbol of its own. When the two sides
are whole and can share no symbol, the answer says so:

```askl
quiet @x project("linux") func("memcpy"); quiet @y project("ucx") func("memcpy")
#x intersect #y   /* empty */
#x minus #y       /* memcpy of linux */
```

```text
`#x` and `#y` come from different projects (`linux`, `ucx`) and share no symbol, so `intersect` keeps none
`#x` and `#y` come from different projects (`linux`, `ucx`) and share no symbol, so `minus` removed nothing
```

and for a `search` operand (`quiet @x func("hyperv_cleanup"); #x intersect
search("hyperv_cleanup")` in `linux`):

```text
`search("hyperv_cleanup")` holds its matches as a symbol of their own, so it shares no symbol with `#x`, and `intersect` keeps none
```

The function that holds a match is `func { has search("…") }`.

**A set step asks nothing of its rows; `no` does.** On the kernel
`#all minus #k` above and `func(g"vfs_*") { no "kfree" }` give the same
103 functions. They differ in two ways:

- `minus` keeps a row that is only declared, since its symbol is not in
  the right side; [`no`](#no) keeps only a parent [with a
  body](#symbol). In `ucx`, `quiet @p func("printf"); quiet @f func {
  "free" }; #p minus #f` is `printf`, and `func("printf") { no "free" }`
  is empty: printf is only declared there.
- `no` tests each parent at any depth below it (`no func { "kfree" }`:
  no function it refers to refers to kfree); a set step works between two
  whole sets, fixed before it runs.

Over one parent, `{ all minus #x }`, with `#x` labelled from that parent's
own lines, says what `and not` between relationship words says ([the pair
test](#pair-equals)). The two differ on a line that states no role and under
several parents.

An operand whose own statement left something out (a symbol only declared,
a folded one, a hidden one) keeps its own notice; the step adds none.

**A cut operand.** When a read stops at its limit, the step still answers
what it can, and says how far:

- A cut left side of `minus`, or a cut operand of `union`, gives a lower
  bound: `(all where func) minus #r` says ``at least 1001 symbols in
  `(all where func) minus #r` ``.
- A cut right side of `minus` is tested per row: each row of the left side
  is asked of the right side's own statement (would it have found that
  row's symbol; with `instances( )`, that row). `quiet @k func { "kfree" }`
  stops at 1,001 symbols and says ``at least 1001 symbols in `quiet @k
  func` ``, yet `#all minus #k` is exact: 103.
- A cut operand of `intersect` is tested the same way against the other
  side's symbols: exact beside a whole side (`#all intersect #k` is
  5), a lower bound when both are cut (`#k intersect #m`, with `quiet @m
  func { "kmalloc" }`, says ``at least 760 symbols in `#k intersect #m` ``).
- The same holds under `no`: `{ no #k }` with a cut `#k` is tested per row
  too (see [no](#no)).

A row that test cannot decide within its budget is **undecided**: it is
not kept, and the answer says it is incomplete. So is every row against a
cut right side that has no such test, a cut `search` or `layer { }`
(`quiet @f func("kfree"); #f minus search("kfree")` says ``none found in
`#f minus search("kfree")` within the read's limit; there may be some``),
and every row of `all` in braces against a cut right side, since `all`
there is not read by itself:

```askl
context project("linux")
quiet @k func { "kfree" }
func("vfs_read") { all minus #k }          /* vfs_read alone: none found in `all minus #k` within the read's limit; there may be some */
quiet "vfs_read" { @rel }; #rel minus #k   /* the 24 that vfs_read relates to */
```

Narrow the left side, or the right side until it is whole, or label what
the parent relates to, as in the last line.

**The refusals**, each with what to write:

| Written | The error says |
|---|---|
| `#all minus #k union #r` | ``` `minus` and `union` meet: write `(#all minus #k) union #r` or `#all minus (#k union #r)` ``` |
| `#x minus #y where func` | ``` `minus` and `where` meet: write `(#x minus #y) where func` ``` |
| `"vfs_read" { minus #w }` | ``` `minus` removes `#w` from what stands on its left, and nothing stands there: write `all minus #w` (what the parent relates to, outside `#w`) ``` |
| `"vfs_read" { all intersect #y }` | ``` `all` in braces is what the parent relates to, and is written only left of `minus`: write its tests alone (`{ func }`) ``` |
| `#x minus func` | ``` `minus` joins sources, and `func` is a test: write `#x where not func` ``` |
| `#x intersect func` | ``` `intersect` joins sources, and `func` is a test: write `#x where func` ``` |
| `"vfs_read" { func minus #w }` | ``` `minus` joins sources, and `func` is a test: write `(all minus #w) where func` ``` |
| `#x minus func { "kfree" }` | ``` `minus` joins sources, and `func { "kfree" }` is a statement: label it (`quiet @k func { "kfree" }`) and write `#x minus #k` ``` |
| `#x symbol union #y` | ``` `symbol` marks a whole statement, and `#x symbol` is one side of `union`: write `(#x union #y) symbol`, or label it first (`quiet @s #x symbol`) ``` |
| `instances(#x) minus #y` | ``` `instances( )` makes `minus` or `intersect` compare exact instances, and stands on their right side only: write `#x minus instances(#y)` ``` |
| `#x minus @k #y` | ``` `minus` joins sources, and `@k` labels a statement: write it in front of its statement (`@k #x minus #y`) ``` |

Two forms are not run yet, and are refused with what to write instead:

| Written | The error says |
|---|---|
| `search("kfree_rcu") minus search("kvfree_rcu")` | ``` `search("kfree_rcu") minus search("kvfree_rcu")` compares two materialised sources, whose rows are not told apart yet: label one of them first (`quiet @s search("…")`) and write `#s` ``` |
| `"vfs_read" { #w intersect (all minus #y) }` | ``` `intersect` compares the symbols of `all minus #y`, what the parent relates to, which are not read by themselves yet: write `all` only as the left side of `minus` here ``` |

**A match of `search` is a symbol of its own**, never a function or a type,
so a type test on it can never hold. The function that holds a match is one
scope away: `func { has search("abc") }`.

**`quiet`** in front of a top-level statement computes it — its labels and
its braces too — and draws nothing of it. Its labels are what it is for:

```askl
quiet @k func { "kmalloc" }; #k where project("linux")
/* the functions that use kmalloc, drawn only where they are in linux */
```

`quiet` stands only at top level and only in front of its statement. What a
drawn statement selects is drawn, whoever else selected it.

**`and`, `or` and `not` join tests, never sources**, and a test beside a
source takes `where`. Each mistake is an error that prints the form to
write:

| Wrong | The error says |
|---|---|
| `#x func` | ``a test beside a source takes `where`: write `#x where func` `` |
| `#x #y` | ``two sources side by side, `#x` and `#y`: join them with `union`: `#x union #y` `` |
| `search("a") or search("b")` | ``` `or` joins tests, and `search("a")`, `search("b")` are sources: write `search("a") union search("b")` ``` |
| `#x or "c"` | ``` `or` joins tests, and `#x` is a source: label the test (`@c "c"`) and write `#x union #c` ``` |
| `#x and func` | ``` `and` joins tests, and `#x` is a source: write `#x where func` ``` |
| `not #x` | ``` `not` takes a test, and `#x` is a source ``` |
| `#x union #y where func` | ``` `union` and `where` meet: write `(#x union #y) where func` ``` |
| `#x where func where "e"` | ``one `where` per statement: write `#x where func "e"` `` |
| `search("abc") where func` | ``a match of `search("abc")` is never `func`: for the `func` holding one, write `func { has search("abc") }` `` |
| `where func` | ``` `where` follows a source (`#x`, `search(…)`, `loc(…)`, `all`) and filters it; a statement that writes no source has no `where`: … ``` |
| `"e" { all where func }` | ``` `all` in braces is what the parent relates to, and is written only left of `minus`: write its tests alone (`{ func }`) ``` |
| `"e" { quiet "a" }` | ``` `quiet` marks a top-level statement as computed but not drawn; … ``` |

### Tests {#filters}

**Tests constrain the selection without adding symbols.** A test is true or
false of one candidate, and removes the symbols for which it is false.

| Word | Description |
|------|-------------|
| `project("name")` | Only include symbols from a specific project |
| `package("path")` | Only include symbols strictly under a package path |
| `func` (no name) | Only include function symbols |
| `type` (no name) | Only include type symbols |
| `data` (no name) | Only include data symbols |
| `macro` (no name) | Only include macro symbols |
| `field` (no name) | Only include field symbols |
| `method` (no name) | Only include field symbols (alias) |
| `mod` (no name) | Only include module symbols |
| `file` (no name) | Only include file symbols |
| `dir` (no name) | Only include directory symbols |
| `any(type)`, `any(project)`, `any(package)`, `any(relationship)` | Cancel the setting of that kind (see [context](#context)) |

> **Note:** A type word like `func` behaves differently based on arguments:
> - Without a name (`func`) → a **test**: constrains the statement it is written in to that type, and no other statement
> - With a name (`func("foo")`) → a **start**: one branch of its statement, carrying its own type
> - `any("foo")` is the name at every type; `any` always takes its argument
> - `all where func` enumerates all functions (budget-bounded)
>
> For namespace scoping use composition (`mod("x") { has "name" }`), a dotted
> name (`"x.name"`) or a glob (`g"x.*"`).

### Hiding words {#hiding-words}

**Hiding words leave symbols out before anything is selected** (see
[hide](#hide)).

| Word | Description |
|------|-------------|
| `hide(E)` | Leave out what `E` selects: on a statement, from that statement; on a `context` line, from every statement of its block (see [hide](#hide)) |
| `unhide(B)`, `unhide` | Show again what `B` selects (bare: everything) of what is hidden before it, on a statement or for a block; the last hiding word that covers a symbol decides (see [unhide](#unhide)) |

### Relationship words {#relationship-words-in-brief}

**A relationship word says how the statement it is written on is reached
from its parent** (see [Relationship Words](#relationship-modifiers)).

| Word | Description |
|------|-------------|
| `has` | The statement is reached from its parent by containment (`▸`) |
| `refs` | The statement is reached from its parent by an ordinary reference (`→`) |
| `declares` | The statement is reached by what a macro's invocations declared (`↦`) |
| `holds` | The statement is reached by what a slot holds (`⇢`) |
| `calls`, `writes`, `takes` / `reads` | `refs`, narrowed to the references that state that role |

### Statement words {#modifiers}

**Statement words change how the statement they are written on is read**,
or, on a `context` line, every statement of its block.

| Word | Description |
|------|-------------|
| `context` | A line whose words hold for every statement of its block (see [context](#context)) |
| `label("name")` / `@name` | Label this statement for reuse |
| `unnest` | List every descendant, folded symbols included |
| `nested` | List exactly one structural level |
| `forced`, `forced(calls)` | The line from the parent is drawn by the query, not read from the index; it requires nothing (see [forced](#forced)) |
| `some` | The statement is required whatever it names (see [Required and optional statements](#required-and-optional-statements)) |
| `no` | The parent is kept only when it has no such child; nothing of the statement is shown (see [no](#no)) |
| `symbol` | The statement stands for symbols, all their instances together, instead of instances (see [Instances and the word `symbol`](#symbol)) |
| `quiet` | In front of a top-level statement: computed, its labels too, and not drawn (see [Sources](#sources)) |
| `limits(symbols=N, listing=M)` | This statement's own limits (see [limits](#limits-verb)) |

> **Which children filter is stated, not inferred from a marker**: see
> [Required and optional statements](#required-and-optional-statements). A
> child that names a start is required and filters its parent, any other is
> optional and lists, `some` makes one required, and `no` turns the test
> around.

### Logical and set words {#logical-and-set-words}

| Word | Description |
|------|-------------|
| `or`, `and`, `not` | Join tests (see [Boolean Operators](#boolean-operators)), and join relationship words (see [the pair test](#pair-test)) |
| `union` | Joins sources: the rows of either (see [the set steps](#set-steps)) |
| `minus` | The rows of the left source whose symbol is not among the right's (see [the set steps](#set-steps)) |
| `intersect` | The rows of both sources whose symbol is among the other's (see [the set steps](#set-steps)) |
| `instances( … )` | On the right of `minus` or `intersect`: compare exact instances, not symbols (see [the set steps](#set-steps)) |
| `where` | Follows a source and puts the tests that filter it after it (see [Sources](#sources)) |

## Boolean Operators

Tests combine with `or`, `and`, `not`, and grouping parentheses
(adopted design: [Filter Expressions](/docs/design/filter-expressions)):

```askl
func or method "foo"                     /* foo, of either type */
project("a") or project("b") "bar"       /* bar in either project */
"open" or "close"                        /* one branch: either name */
all where func and not g"test_*"         /* functions except test_* */
"main" and not (g"kl*" and package("k8s.io/klog"))
```

**Precedence:** `not` binds tighter than `and`, which binds tighter than
`or`; parentheses group. **Operators bind tighter than whitespace**: in
`func or method "foo"`, the type group forms first and `"foo"` is a name
expression beside it. A bare newline still terminates the
statement; newlines are allowed inside parentheses.

**What may appear in an expression.** Tests only: name patterns,
type words (bare or with a name), `project(...)`, `package(...)`.
Everything else is rejected with a hint:
traversal modes (`unnest`, `nested`), `hide( … )`, `unhide( … )`, `any(type)`
and labels are not
tests; `search(...)`, `loc(...)`, layer literals, label uses and `all`
are [sources](#sources), joined with the [set steps](#set-steps) and filtered with `where`;
`some`, `forced` and `symbol` are
words of their statement, written beside the expression (`some "a" or "b"`,
`forced "a" or "b"`, `"a" or "b" symbol`).
Inside an expression a word contributes only its test — `file or dir
{ … }` does not switch the scope to containment; write `has` explicitly.

**Relationship words are an expression of their own.** `has`, `refs`,
`declares`, `holds` and the role words join with each other, with `or`,
`and`, `not` and parentheses (`{ calls or holds … }`, `{ refs and not calls
… }`), and never with a test: `func and has` is an error that says to write
them side by side, and `func or calls` is refused with both readings. `or`
is a line of either; `and` and `not` test the pair of parent and child as a
whole. See [Joining relationship words](#relationship-or) and [the pair
test](#pair-test).

**Three rules keep expressions predictable:**

- An expression takes every kind its parts are, and its statement holds
  no other expression of those kinds ([One expression per
  kind](#one-expression-per-kind)): `("main" or func) data` is two type
  expressions, written `("main" or func) and data`.
- An `or` of names is ONE branch: one query and one no-match warning for
  the whole disjunction — `"a" or "b"` says *either is fine*.  An `or` is a
  start only when each part is (`"main" or func` is not).
- A [`context` line](#context) holds a group for a block **as one
  setting**: `context project("a") or project("b")`, `context func or
  method`. A statement's own term of the same kind replaces the group
  wholesale, for that statement.  A `not E` is a test of the one statement
  it is written on; beside a name it is joined with `and` (`"main" and not
  "x"`). What a whole block leaves out is a `context hide(E)` line.

> **Footgun:** `func ("foo")` — with a space — is still an argument list,
> not `func` AND a grouped name: a `(` after a word binds as
> arguments.

Two shapes are rejected outright rather than guessed at: `not not x`
(remove both), and a line that *begins* with `or` or `and` — an operator
continues a statement onto the next line only when it ends the previous one.

## Type Words {#type-selectors}

Type words target specific symbol types. As explained above, they act as a **start** (with a name) or a **test** (without a name).

### With a name or bare {#selector-vs-filter-behavior}

| Syntax | Role | Behavior |
|--------|------|----------|
| `func("name")` | Start | Queries functions matching "name" |
| `func` | Test | Constrains to functions; derives from its neighbours |
| `all where func` | Source | Enumerates ALL functions (budget-bounded) |

**Why this default?** A bare type word denotes a huge set; on its own it
names no start and selects nothing. The engine decides *how* each statement is
read from measured cardinality (capped probes and semi-join refinement); the
query text does not choose the plan.

### func

Selects function symbols.

```askl
func("handler")         /* Functions matching "handler" */
func("http.Handler")    /* Functions matching both "http" and "Handler" */
all where func          /* All functions (budget-bounded) */
file("/main.go") { func }  /* Functions in main.go (bare: a test) */
```

### type

Selects type symbols (structs, interfaces, type declarations).

```askl
type("Request")          /* Types matching "Request" */
type("http.Request")     /* Types matching both "http" and "Request" */
all where type           /* All types (budget-bounded) */
mod("net/http") { type }  /* Types in module (bare: a test) */
type("Request") { type }  /* Types referenced by Request */
```


### data

Selects data symbols (package-level variables and constants).

```askl
data("Debug")            /* Data symbols matching "Debug" */
data("config.Debug")     /* Data symbols matching both "config" and "Debug" */
all where data           /* All data symbols (budget-bounded) */
mod("config") { data }   /* Data symbols in module (bare: a test) */
```


### macro

Selects macro symbols (C/C++ preprocessor `#define` directives). The calls written in a macro's body are references recorded inside the macro's own containment interval, so `macro("LOG") { func }` lists them, together with the functions its invocations declared; a macro that calls a macro records only what its own body names, one `#define` per layer (see [Traversal modes](#traversal-modes)).

```askl
macro("LOG")              /* Macros matching "LOG" */
all where macro           /* All macros (budget-bounded) */
func("main") { macro }   /* Macros referenced by main */
macro("LOG") { func }    /* Functions called inside LOG's body */
macro("DEFINE_MUTEX") { data }   /* The variables its invocations declared */
```


### field / method

Selects field symbols — struct members that act as function pointer dispatch points (C) or interface method signatures (Go). `method` is an alias for `field`.

Field names use compound naming: `struct_name.field_name` (e.g., `file_operations.read`). A simple name like `field("read")` matches any field whose last component is "read" across all structs, while `field("file_operations.read")` uses pattern matching for a precise match.

```askl
field("read")                      /* Fields matching "read" (broad) */
field("file_operations.read")      /* Precise match */
method("Read")                     /* Interface methods matching "Read" (Go) */
func("vfs_read") { field("read") { func } }  /* Full dispatch chain */
type("file_operations") { has field }         /* All fields of a struct */
{ field("file_operations.read") }             /* Everything that refers to the field: its callers and its assigners */
{ calls field("file_operations.read") }       /* Only who calls through it */
field("file_operations.read") { holds func }  /* Only the functions stored in it */
```

The last two ask by [relationship](#relationship-modifiers): they read the
roles and the `holds` rows an index records
([what an index states](#what-an-index-states)).


### mod

Selects module/package symbols. A bare scope under it accepts either edge kind, so contained symbols are found without `has`.

```askl
mod("util")              /* Modules matching "util" */
mod("k8s.io/api")        /* Modules matching the pattern */
all where mod            /* All modules (budget-bounded) */
mod("pkg") { func }      /* Functions in module (no has needed) */
```


### file

Selects file symbols.

```askl
file("main.go")          /* Files whose last component is "main_go" (leaf match) */
file("/src/main.go")     /* Exact path match */
all where file           /* All files (budget-bounded) */
dir("/src") { has file } /* Files in /src directory */
```

A file refers to the files it includes: in a C index every `#include` is an
[ordinary reference](#refs-ordinary-references) from the including file to
the included one, standing at the directive's operand. A header the compiler
read from outside the project (a system header) is a file of the index too.

```askl
file("/linux/drivers/char/ipmi/bt-bmc.c") { refs file }   /* what bt-bmc.c includes */
file { refs file("/linux/include/linux/ipmi_smi.h") }     /* who includes ipmi_smi.h */
```

So a statement `{ file }` with no relationship word under a directory, a
module or a file answers with the files it contains *and* the files those
include; `{ has file }` is the contents alone, `{ refs file }` the includes
alone.


### dir

Selects directory symbols.

```askl
dir("cmd")               /* Directories named "cmd" (leaf match) */
dir("/src")              /* Exact path match for /src */
all where dir            /* All directories (budget-bounded) */
dir("/") { has file }    /* Files in the root directory */
dir("/") { file }        /* Those, and the files they include */
dir("/") {}              /* Everything under the root directory */
```


### A type word and the scopes around it {#type-word-scope}

**A type word filters the statement it is written in, and no other.**

```askl
func { "module_mutex" }    /* the functions that use module_mutex, whatever it is */
"main" { func { } }        /* the functions main calls, and everything THEY use */
mod("mypackage") { }       /* everything in the module */
mod("mypackage") { func }  /* its functions */
```

In `func { "module_mutex" }` the word `func` is about the users. What is used
may be a variable, a macro or a type, and is found by its name. Nothing is
set for the child scope either: under any parent, a scope with no type word
accepts every type.

To hold a type for every statement of a block, write it on a
[`context` line](#context) in its braces. A statement that writes its own
type replaces it for itself, and `any(type)` is any type there; the
statements below are held to the line again:

```askl
data { context data; { "bar" } }        /* both inner statements are data too */
data { context data; any(type) { "bar" } }    /* the middle one is any type; bar is data */
```

### Required and optional statements {#required-and-optional-statements}

A child either **filters** its parent or only **lists** under it. The rule:
a statement is **required** when it names a start, is written with `some`,
or lies between two that do; every other statement is **optional**.

- A child is **required** when it starts from something definite: a
  name, a glob, or a [source](#sources) (`#x`, `search(…)`, `loc(…)`). The
  parent is kept only if it has such a line to it. Several required
  children must all find something.
- A child is **optional** otherwise (only a type, a project, a package, a
  relationship word, a `not` of a name, or nothing): the parent is kept
  whatever the child finds. `{ calls }` lists what the parent calls;
  `{ not "printf" }` lists what it relates to that is not named printf.
  An `or` starts from something only when every part does: `"p" { "x" or
  macro }` is optional.
- **[`some`](#some)** in front makes an optional child required: the
  parent is kept only if the child finds something. `some` tests the line
  its own statement names, and is read from the parent's rows (`"vfs_read" {
  some func }` does not read every function). Beside a name it changes
  nothing.
- **[`no`](#no)** in front keeps the parent only when it has no such
  child: `func(g"vfs_*") { no "kfree" }` is the vfs_ functions that refer
  to no kfree. Nothing of a `no` statement is shown.
- An unnamed statement between two named ones is required too: in
  `dir("/linux/mm") { has func { calls "kfree" } }` the functions are kept
  only if they call kfree, and the directory only if it has such a
  function.

| Written | Meaning |
|---|---|
| `"main" { "printf" }` | main only if it relates to printf; printf is drawn |
| `"main" { data }` | main, with the data it relates to if any |
| `"main" { not "printf" }` | main, with everything it relates to that is not named printf |
| `"main" { some writes data }` | main only if it writes some data |
| `quiet @k "printf"; "main" { #k }` | main only if it relates to printf, as with the name |
| `"main" { no "printf" }` | main only if it relates to no printf; nothing more is drawn |

**A required child asks only a parent that has a body.** A required or `no`
child is a test, and the braces that hold it filter the statement they
follow to its instances with a body, as
[Instances and the word `symbol`](#symbol) describes: a prototype, an
`extern` or a forward declaration is never kept through it, even where its
signature names the child. An optional child asks nothing, so a statement
whose children all list keeps its prototypes and shows what they name.

**An optional statement that finds nothing says so**, in a note at that
statement, naming the statement it was read from:

```
func("kfree") { data { } }
/* `data` found nothing that relates to `func("kfree")` */
```

The answer is complete: the note only says that the braces added nothing,
and `kfree` is kept, as an optional statement keeps what it is read from
whatever it finds. It is said only when
it is true and nothing else already says why: the statement's read was
whole (not cut at a limit) and kept no row, the statement it was read from
has rows, no [hiding](#hiding-notices) emptied it, and no
[notice about the line between them](#relationship-notices) was said.

A top-level statement, with its children, must start from something
definite somewhere. `func { package("k8s.io/klog") }` names nothing and is
an error that offers both forms that start from every match:

```text
`func { package("k8s.io/klog") }` starts from nothing definite, so it selects nothing: no statement in it names a start (a name such as `"main"`, a glob such as `g"vfs_*"`, or a source such as `search("…")` or `#label`).  To start from every match, write `all where func { some package("k8s.io/klog") }` (each kept only if its braces find something) or `all where func { package("k8s.io/klog") }` (each, with what its braces find)
```

Braces alone (`{ }`, `{{}}`) start from nothing too and are refused the
same way. `some` on a top-level statement is refused: it has no parent to
require it.

### Statements without a relationship word

A statement in braces that writes no relationship word — and is given none by a `context` line of its block — is reached from its parent by every relationship ([the default is all four](#default-relationship)). Type words do not change that:

```askl
/* Files /src contains OR its files include; `has` keeps only the contents */
dir("/src") { file }
dir("/src") { has file }

/* Functions the module contains OR references; `has` keeps only the contents */
mod("pkg") { func }
mod("pkg") { has func }

/* "bar" is kept if main references it or contains it — its callees, in practice */
dir("/") { func("main") { "bar" } }

/* Say how each statement is reached, where the default would be ambiguous */
mod("amdgpu") { has func { refs "drm_dev_enter" } }
```

## Relationship Words {#relationship-modifiers}

**A relationship word selects the edges drawn with its mark.** The report
draws a pair of symbols once, with every relationship the pair has
([reading the report](/docs/api/#query-parameters)); a relationship word asks
for the pairs drawn with one of those marks.

| Word | Mark | Selects |
|------|------|---------|
| `has` | `▸` | containment |
| `refs` | `→` | ordinary references: a token of the parent names the child |
| `declares` | `↦` | what the invocations of a macro declared |
| `holds` | `⇢` | what a slot holds: the functions stored in a struct field, the implementations of an interface method |
| `calls`, `writes`, `takes` (also spelled `reads`) | a word after the type | `refs`, narrowed to the references that state that role |

The four relationships are disjoint — `refs` does not include what a macro
declares or what a slot holds — and a statement with no word is reached by
all four ([the default](#default-relationship)).

**A word says how the statement it is written on is reached from its
parent.** It may stand anywhere among the statement's terms:

```askl
"vfs_read" { calls func }  /* the functions vfs_read calls */
"vfs_read" { calls }       /* everything vfs_read calls */
func { calls "kfree" }     /* the functions that call kfree */
func { "kfree" calls }     /* the same query: the order of terms means nothing */
{ calls "kfree" }          /* whoever calls kfree */
```

**Each child has its own word.** `"a" { calls "b"; has "c" }` keeps `a` if it
calls `b` and contains `c`; a child that writes no word is reached by any of
the four. A word reaches no further than its own statement: a statement nested
below is back to the default unless it writes a word of its own, or a
[`context` line](#context) of its block holds one: `"main" { context calls;
{ } }` is two levels of calls. The words take no arguments.

**A word on a top-level statement is an error**: a top-level statement has no
parent to be reached from. The error offers both directions, in the query's
own terms. `calls "kfree"`:

```
`calls` says how a statement is reached from its parent, and a top-level statement has none: write `{ calls "kfree" }` or `"kfree" { calls }`
```

> **What an index states.** The role words and `declares` and `holds` read
> what the indexer recorded. The published indices record all three; an index
> written by an older indexer may record none, and then the answer says so
> with a notice. See [what an index states](#what-an-index-states) before
> relying on an empty answer.

### has (Containment)

Selects containment: the parent contains the child.

```askl
mod("pkg") { has func }        /* Functions the module contains */
file { has "foo" { "bar" } }   /* a file contains foo; bar is reached from foo by the default again */
```

Containment is read from the depth-first interval the indexer records for every declaration — not from byte ranges or symbol types, which cannot tell apart what a macro generates. See [Containment](/docs/design/containment/).

### refs (Ordinary references)

Selects the references a token makes: a call, a variable used, a type named in a declaration, a macro invoked. Naming another file or package is a reference as well: a C `#include` refers from the including file to the included file, and a Go `import` from the importing file to the package.

```askl
"foo" { refs "bar" }  /* foo names bar */
"foo" { "bar" }       /* any relationship — the same answer for two functions */
file("bt-bmc.c") { refs file }   /* the files bt-bmc.c includes */
file("main.go") { refs mod }     /* the packages main.go imports */
```

`refs` is one of four relationships, not "everything that is not containment":
it leaves out what a macro declares and what a slot holds. Each statement
says how it is reached:

```askl
{ has "foo" { refs "bar" } }
/* foo found via containment, bar found via references */
```

### declares and holds {#declares-holds}

Two relationships are recorded by no token of their source:

- **`declares`** — an invocation that supplies a declaration's name declares
  it. `DEFINE_MUTEX(lock)` makes `DEFINE_MUTEX ↦ lock`
  ([what a macro declared](/docs/c-indexing/#declares)).
- **`holds`** — a dispatch slot and a function stored in it. `.read = my_read`
  makes `file_operations.read ⇢ my_read`; a Go interface method holds the
  methods that implement it ([dispatch](/docs/dispatch/)).

```askl
macro("DEFINE_MUTEX") { declares data }        /* what the macro generates */
macro("DEFINE_MUTEX") { refs }                 /* what its body names */
field("file_operations.read") { holds func }   /* the functions stored in the slot */
```

Only a macro declares and only a slot holds. Asked of anything else nothing
is reached, and the answer says why. `"vfs_read" { holds func }`:

```
`holds` related nothing: only a slot holds (a field, or an interface method), and `"vfs_read"` selects none
```

### Role words: calls, writes, takes {#role-words}

A reference can state what its token does to the target. The report prints
those words after the type (`→ handler  (func, takes)`), and the same words
ask for them:

| Word | The token… |
|------|------------|
| `calls` | is the callee of a call, including a call through a struct field |
| `writes` | is assigned or initialised |
| `takes` | is used without being called or written: a function's address passed, stored or returned |
| `reads` | the same as `takes`, as it reads for data and fields: the value is used |

`takes` and `reads` are one role with two spellings. One token can state
several roles: `counter++` both writes and reads `counter`, and either word
finds it.

```askl
func { calls field("platform_driver.probe") }    /* who calls through the slot */
{ writes field("platform_driver.probe") }        /* who assigns it */
func { takes "my_handler" }                      /* who passes the function around */
```

A role word narrows `refs`: it never matches containment, a `declares` or a
`holds`. Three laws keep its answers honest:

- **An unstated role is unknown, never "no".** A reference that states nothing
  is matched by no role word. An index written before roles existed states
  nothing at all; in an index that does state them, some references still
  state nothing, for example a type named in a declaration, a macro
  invocation, or a name in a `#define` body that was only read as text.
  Invoking a function-like macro is not a call. The answer says what
  it passed over ([notices](#relationship-notices)), and `refs` lists
  everything.
- **`calls` is literal.** `vfs_read` calls the slot `file_operations.read`;
  it does not call `my_read`. The functions behind the slot are one more hop,
  and the hop is written:

  ```askl
  "vfs_read" { calls field { holds func } }   /* across an ops table */
  "vfs_read" { calls { func } }               /* a bare middle statement crosses it too */
  ```

- **A role is one role.** `{ writes "hook" }` does not list a function that
  only calls `hook`.

### Joining relationship words: `or`, `and`, `not` {#relationship-or}

**Relationship words join with `or`, `and` and `not`, and parentheses
group.** `or` is a line of either: a pair matches if any of its edges does.

```askl
{ calls or has "kfree_sensitive" }        /* whoever calls it or contains it */
"vfs_read" { calls or holds func }
"vfs_read" { has or refs }                /* what it contains or refers to */
{ has or refs or declares or holds "x" }  /* the default, spelled out */
func or data { calls or holds "x" }       /* a type group on the parent, a relationship group on the child */
```

`and` and `not` ask about the pair as a whole, not about one line:
`"vfs_read" { calls and reads field }` is what `vfs_read` both calls and
reads, and `"vfs_read" { refs and not calls }` what it refers to and never
calls. See [the pair test](#pair-test).

On one statement a type expression and a relationship expression stand side
by side (`calls or holds func or data`). They never mix inside one
expression. Joined with `and`, they are the two side by side:

```
`func` is a type, `calls` a relationship: write them side by side: `calls func`
```

Joined with `or`, `func or calls` would be a test on each child: "keep a
child that is a function or that is reached by a call". It is refused, and
the error offers both spellings that run: the two side by side for a
child that is both, and two sibling statements for either:

```
"main" { func or calls "a" }
/* `func or calls` joins a test and a relationship word with `or`, which is not
   supported yet: it would keep a child that `func` selects or that is reached
   by `calls`. For a child that is both, write `calls func "a"`; for either,
   write two statements: `func "a"; calls "a"` */
```

**A statement says its relationship once.** Two relationship expressions in
one statement — next to each other or apart — are an error, as two type words
are ([One expression per kind](#one-expression-per-kind)):

```
two relationship expressions side by side, `has` and `refs`: a statement
holds one expression of each kind. Join them with `and` (all hold) or with
`or` (any holds): `has and refs`, or `has or refs`
```

### `and` and `not`: the pair test {#pair-test}

**`and` and `not` between relationship words test the pair, not one line.**
The pair is one instance of the parent and one target symbol, and the
expression is judged over all the lines between them:

- The parent instance is one with a body (the [body rule](#symbol)). Under
  `symbol` it is the symbol as a whole. A container (a file, a directory, a
  module) is itself, and its lines are the lines of what it contains, at any
  depth.
- `A and B` is true when the pair has a line of `A` and a line of `B`: the
  same line, or two different ones.
- `not A` is true when the pair has a line and none of its lines is an `A`.
- `A or B` stays what it is: a line of either.

```askl
context project("linux")
"vfs_read" { calls and reads field }                       /* file_operations.read: vfs_read reads the slot, then calls through it */
func(g"*_probe") { calls and writes "read" }               /* 4 probe functions, each assigns its own .read slot and calls through it */
"vfs_read" { refs and not calls }                          /* file.f_op, file.f_mode, file_operations.read_iter, and 15 undecided (below) */
func(g"io_*") { refs and not calls "kfree" }               /* io_free_alloc_caches, io_futex_cache_free, io_rsrc_cache_free: they pass kfree along */
file("/linux/fs/read_write.c") { has and not refs func }   /* the 30 functions the file contains and nothing in it refers to */
file("/linux/fs/read_write.c") { calls and has func }      /* the 62 functions the file both contains and calls */
"vfs_read" { context refs and not calls; field }           /* on a context line: the same three fields */
```

The expression works wherever a relationship word does: on a listing, on a
child that names a start, under `some` and `no`, and on a `context` line.

**An empty `and` says what `or` would list.** When an `and` keeps nothing and
the same words joined with `or` find something, the answer says so.
`"vfs_read" { calls and has }`:

```text
nothing `"vfs_read"` relates to is both `calls` and `has`, so `calls and has` keeps none: `calls or has` lists either
```

#### A bare `not` is literal {#bare-not}

**`not calls` is what the parent relates to at all, by any of the four
relationships, and never calls.** It is neither `no calls` (the parent calls
nothing) nor `writes or takes` (some line that is not a call). On
`read_write.c` the three read differently:

```askl
context project("linux")
file("/linux/fs/read_write.c") { not calls func }                /* 49 functions: the file contains or names each, and calls none of them */
file("/linux/fs/read_write.c") { no calls func }                 /* empty: the file calls some function */
file("/linux/fs/read_write.c") { has or writes or takes func }   /* every function with a line that is not a call, called elsewhere in the file or not */
```

#### What a true pair shows {#pair-shows}

**With `has` in the conjunction, a true pair shows the instances the parent
contains; with reference words only, every row of the symbol.** `has` beside
a reference word is true of a pair when the parent contains an instance of
the target. In the header `fs.h`:

```askl
context project("linux")
file("/linux/include/linux/fs.h") { calls and has func }   /* dentry_open with its prototype in fs.h only */
file("/linux/include/linux/fs.h") { calls func }           /* dentry_open with the prototype and its definition in fs/open.c */
```

In `func(g"io_*") { refs and not calls "kfree" }` above, `kfree` is shown
with all four of its instances.

**`nested` chooses which rows of a true pair are shown, never what the pair
is.** It shows one level down, as on any listing; `has` and the references
still count at any depth:

```askl
context project("linux")
dir("/linux/fs/proc") { nested has and not refs file }   /* the 34 files directly in fs/proc that nothing in the directory refers to; fd.h and internal.h are included */
dir("/linux/fs/proc") { nested has and not refs func }   /* empty: no function sits one level below a directory */
```

#### A role a line does not state {#pair-unknown}

**A line that states no role leaves its pair undecided.** On the kernel
index, references to types, constants and macros state none
([role words](#role-words)), so whether `vfs_read` calls `EBADF` is not
known. A pair is shown, and a parent kept, only where the expression is
known to be true; the answer shows what is known and counts the rest.
`"vfs_read" { refs and not calls }` shows three fields and says:

```text
`refs and not calls` passed over 15 symbols that `"vfs_read"` names without stating a role: `EBADF`, `EFAULT`, `EINVAL` and 12 more. Whether they are what `refs and not calls` asks for is not known; `refs` in its place lists them, and a type word (`refs and not calls func`) asks only what states a role
```

A type word leaves out the targets that state no role:
`"vfs_read" { refs and not calls func }` is empty, since `vfs_read` calls
every function it refers to, and passes over nothing.

**Under `no`, an undecided pair counts as present**, so the parent is left
out, as [unknown inside `no`](#no) always is:

```askl
context project("linux")
func(g"vfs_*") { no refs and not calls "EBADF" }   /* 96 of the 108 vfs_ functions */
```

```text
12 symbols in `func(g"vfs_*")` are left out: each refers to `"EBADF"` without stating a role, so `no refs and not calls` could not be decided for it. `no refs "EBADF"` asks for no reference at all.
```

#### Where it is another spelling, and where not {#pair-equals}

**Where the child names one symbol, the pair test is the two sibling
lines.** `refs and not calls "x"` is `{ refs "x" ; no calls "x" }`: the same
parents, and the same handling of a role that is not stated. Both give the
same three io_ functions:

```askl
context project("linux")
func(g"io_*") { refs and not calls "kfree" }
func(g"io_*") { refs "kfree" ; no calls "kfree" }
```

It differs where nothing else can say it:

- **The child is several symbols** (a type word, a glob, a name that several
  symbols share). The pair asks "of one target"; two lines ask "of some
  target, and of no target":

  ```askl
  context project("linux")
  func(g"vfs_*") { some calls and not reads field }    /* 6: vfs_get_link, vfs_get_tree, vfs_llseek, vfs_mmap, vfs_mmap_prepare, vfs_readlink */
  func(g"vfs_*") { some calls field ; no reads field }  /* empty: each of them reads some other field */
  ```

  The six each call through a slot they never read (no test for `NULL`
  first).
- **A listing.** Two lines cannot pair one target with one parent.
- **Under `no`.** `func(g"vfs_*") { no refs and not calls func }` is the vfs_
  functions that call every function they refer to: 107 of the 108. The one
  left out is `vfs_get_super`, which refers to `set_anon_super_fc` and does
  not call it (`func("vfs_get_super") { refs and not calls func }`).

**Over one parent, the [set steps](#set-steps) say the same**, with a label
for the lines to remove:

```askl
context project("linux")
quiet file("/linux/fs/read_write.c") { @r refs func }; file("/linux/fs/read_write.c") { has (all minus #r) where func }   /* the same 30 as has and not refs func */
quiet file("/linux/fs/read_write.c") { @c calls func }; file("/linux/fs/read_write.c") { (all minus #c) where func }    /* the same 49 as not calls func */
```

They differ in two places:

- **A line that states no role.** `minus` asks nothing of its rows, so it
  keeps a target whose lines state no role as "not called"; the pair test
  shows what is known and counts the rest.
  `quiet "vfs_read" { @c calls }; "vfs_read" { refs all minus #c }` lists 18,
  where `"vfs_read" { refs and not calls }` shows 3 and counts 15.
- **Several parents.** A label forgets which parent a row came from, so
  `minus` removes a target when any parent refers to it. The pair test asks
  each parent its own question:

  ```askl
  context project("linux")
  dir("/linux/fs/proc") { has file { has and not refs func } }   /* per file: 73 functions, most of them prototypes in internal.h, which refers to none of them */
  ```

#### C: exported functions {#pair-exported}

**`has and not refs func` on a C file leaves out every exported function.**
The `f` in `EXPORT_SYMBOL(f)` is a reference from the file to `f` (it takes
`f`), so the pair (file, `f`) has a line. On `read_write.c` the 30 above are
only the syscall stubs (`__x64_sys_read`, `__ia32_sys_write`, …), and
`kernel_read`, which the file exports, is not among them. For the file's
functions it never calls, write `has and not calls func`:

```askl
context project("linux")
file("/linux/fs/read_write.c") { has and not calls func }   /* 45, kernel_read and kernel_write among them */
```

#### What is refused {#pair-refusals}

| Written | The error says | Write instead |
|---|---|---|
| `"vfs_read" { calls and not refs }` | `` `calls and not refs` can never match: a call is a reference. Keep one of them `` | `calls`, or `refs and not calls` |
| `"vfs_read" { calls and not calls }` | `` `calls and not calls` can never match: no pair has a call between its two and none. Keep one of them `` | `calls`, or `not calls` |
| `"vfs_read" { not has and not refs and not declares and not holds }` | `` `not has and not refs and not declares and not holds` can never match: these are all the ways two symbols relate. Remove one of them `` | the words you mean; for a parent that relates to no such child, [`no`](#no) |
| `"vfs_read" { not (not calls) }` | `` double negation: `not not` cancels itself — remove both `` | `calls` |
| `"main" { func or calls "a" }` | `` `func or calls` joins a test and a relationship word with `or`, … `` (above) | `calls func "a"`, or `func "a"; calls "a"` |
| `"vfs_read" { has refs }` | `` two relationship expressions side by side, `has` and `refs`: … `` (above) | `has and refs`, or `has or refs` |

### What a word passed over: notices {#relationship-notices}

**A word that passed over what its statement would otherwise have reached says
so**, once per statement, in the response's warnings. The notices exist so
that a short or empty answer is not read as a fact about the code.

**The index states no roles.** A role word, in a project whose index states
none, as an index written by an older indexer does. On such an index of the
kernel, `func { calls field("platform_driver.probe") }` says:

```
the `linux` index states no roles; `calls` cannot match there. `refs` in place of `calls` lists its references
```

**The index has no such rows.** `declares` or `holds`, asked of a macro or a
slot, in a project whose index records neither. On the same older index,
`macro("DEFINE_MUTEX") { declares data }` says:

```
the `linux` index has no `declares` rows: nothing in it records what a macro declares
```

**Only a slot holds, only a macro declares.** Asked of something else:

```
`holds` related nothing: only a slot holds (a field, or an interface method), and `"vfs_read"` selects none
`declares` related nothing: only a macro declares, and `field("file_operations.read")` selects none
```

The next four are said on an index that states roles or has `declares` and
`holds` rows. They are quoted from the engine's test index, whose names are
short.

**References that state no role were passed over.** In an index that states
roles, some references still state none. `"caller" { calls }`:

```
`calls` passed over 2 symbols that `"caller"` names without stating a role: `maybe`, `plain`. Whether it calls them is not known; `{ refs … }` lists them
```

It counts distinct symbols, names up to three, and counts only function,
field and data targets: for a type or a macro a missing role is not an
omission.

**A slot holds it.** A role word found nothing, and the target is stored in a
slot. `{ calls "my_read" }`:

```
nothing calls `"my_read"` directly; `slot` holds it (`⇢`): `{ calls field { holds "my_read" } }` goes through the slot
```

**`refs` lists only ordinary references.** `refs` found nothing, and the pair
is related by `holds` or `declares`. `field("slot") { refs "my_read" }`:

```
`refs` lists only ordinary references (`→`); `field("slot")` holds 1 symbol that `"my_read"` matches (`⇢`): `my_read`. `{ holds … }` or `{ … }` lists it
```

**An optional statement passed over a slot.** This one is about a test, not a
relationship word. `"via" { func }` lists the functions `via` calls, and `via`
also calls through a field, which `func` leaves out together with the
functions stored in it:

```
`func` passed over 1 slot that `"via"` calls through: `slot`; follow it: `"via" { calls field { holds func } }`
```

The query it gives runs as written. It counts only slots that hold something
the statement asks for and does not already list, and it is not said under
`has`, `declares`, `holds`, `writes` or `takes`, where no call is asked for.

Where a slot holds more than one read takes (on the kernel,
`file_operations.read` holds thousands of functions) and the statement has
statements in its braces, what the slot holds is not checked against them:
the notice is said at once, with "at least", and says so. Following the slot
may or may not list more than the answer does; the query it offers tells:

```
`func` passed over at least 1 slot that `"vfs_read"` calls through: `file_operations.read`; what it holds was not checked against the statements below, there is too much to check. To follow it, write `calls field` in place of this statement, and this statement, with `holds`, in its braces
```

Under an `or`, a notice is said of the words it is true of: `calls or refs`
says nothing about unstated roles, because `refs` lists those references
anyway.

An optional statement that finds nothing and gets none of these notices
gets the plain one, `` `X` found nothing that relates to `P` `` (see
[Required and optional statements](#required-and-optional-statements)).

### What an index states {#what-an-index-states}

What an index states is observed when it is uploaded, per project: whether any
reference states a role, whether it has `declares` or `holds` rows, and
whether it states its bodies.

**The published indices state roles and have `declares` and `holds` rows.**
The role words answer on the kernel, Kubernetes, kueue and UCX:
`"vfs_read" { calls }` in `linux` is the five functions `vfs_read` calls and
the slot `file_operations.read` it calls through, and
`func { calls field("platform_driver.probe") }` is the function that calls
through that slot. On these indices:

- `refs` lists only ordinary references. What a macro declared is listed by
  `declares`, what a slot holds by `holds`, and both by a line with no word:
  `macro("DEFINE_MUTEX") { declares data }` and `macro("DEFINE_MUTEX") { data }`
  list the mutexes, `field("file_operations.read") { holds func }` and
  `field("file_operations.read") { func }` the implementations. When `refs`
  leaves a scope empty because the pair is related by `declares` or `holds`,
  the notice "`refs` lists only ordinary references" says so.
- Some references still state no role (a type named in a declaration, a macro
  invocation); a role word passes over them and
  [says so](#relationship-notices).

**An index written by an older indexer may state none of the three.** On it
`calls`, `writes`, `takes` and `reads` match nothing and say
``the `linux` index states no roles`` (with the project's name); `declares`
and `holds` find nothing and say the index has no such rows; and what a macro
declared and what a slot holds are recorded as ordinary references, which
`refs` lists. Index the project again with a current indexer to have them.

**An index states its bodies** when its indexer records the text of every
instance that has a body and of no other (see
[what the C indexer records](/docs/c-indexing/#bodies)). An index written
by a current indexer states them, and on it a required child asks only what
has a body ([Instances and the word `symbol`](#symbol)). On an index that
does not, an
instance without a recorded body may still be a definition: a statement
whose braces could not be asked of it is answered as far as it goes, and
says ``the `linux` index states no bodies, so `type("file")` could not be
asked about `{ has field("f_op") }`: index the project again with a current
indexer`` (with the project's name and the statement's words).

**A line with no word lists all four relationships on either kind of index**,
so a query written without a word gives the same answer on both.

### Traversal modes: `nested` and `unnest` {#traversal-modes}

A scope asks a containment question, and there are three answers it can want.
All three are the same walk over the index's containment tree; they differ only
in what they list. See [Containment](/docs/design/containment/) for the model.

| mode | lists |
|---|---|
| `nested` | exactly one structural level |
| *(default)* | every descendant, at any depth, except folded symbols |
| `unnest` | every descendant |

**The default is not "direct".** Containment is a real chain — module contains
directories, directories contain files, files contain declarations — so a
module's *direct* children are files, and `mod("amdgpu") { func }` would return
nothing. The default instead reaches every level and leaves out one kind of
thing: **folded symbols**.

**A symbol is folded when nobody wrote it down in normal code**, meaning in
text outside every `#define` body. Normal code writes a symbol down by

- declaring it with text of its own — an ordinary function, struct or variable;
- typing its whole name where a macro declares it — `lock` in
  `DEFINE_MUTEX(lock)`;
- typing its name in a reference, or the part of a pasted name a caller
  chooses — `send` in `MCA_PML_CALL(send(buf))`, which names the field
  `pml_send`.

What is left is what the preprocessor made for itself: `__compiletime_assert_123`,
the constructor behind an initializer macro, the fields of a generated struct
that nobody reads, a function reached only through an X-macro list.

```askl
mod("amdgpu") { func }                         /* the functions people wrote or use */
mod("amdgpu") { unnest func }                  /* those, and everything macros generated */
mod("amdgpu") { "__compiletime_assert_123" }   /* a named symbol is always found */
```

Folding is a property of the *symbol*, decided over the whole project: a
`kh_put(tbl, h, k)` in one file unfolds `kh_put_tbl`, which a
`KHASH_INIT(tbl, …)` in another file generated. An index whose producer never
folds anything — Go has no preprocessor — lists everything.

**Folding hides; it does not disconnect.** It decides what is *listed* and
plays no part in what contains what. In

```c
void f(void) { BUILD_BUG_ON(sizeof(struct x) > 4); }
```

the macro generates a declaration that sits inside `f`, and the `struct x`
typed in its argument sits in `f` too: whoever wrote the invocation typed it,
and the compiler read it there. `"f" { }` lists `x`, and the generated
declaration is simply absent from the list. Upward is the same: `{ "x" }` lists
`f`, its file and its directory. A folded declaration that *does* contain
something — a generated `kh_put_x` that nobody calls by name, using the
`my_hash` handed to `KHASH_INIT(x, int, my_hash)` — is passed over the same
way, and the file still lists `my_hash`.

**An optional statement says what it left out.** Containment survives folding; a call
chain does not. `SYSCALL_DEFINE3(read, …)` generates `__x64_sys_read`, which
calls `__se_sys_read`, which calls `__do_sys_read` — and nobody ever types the
middle name, so it is folded. `"__x64_sys_read" { }` therefore lists no callee,
and `{ "__do_sys_read" }` no caller. So that this does not read as "calls
nothing", an optional statement that passed over folded symbols says so in its
warnings:

```
`{ }` leaves out 1 folded (macro-generated) symbol: `__se_sys_read`. Add `unnest` to list it, or name it
```

```askl
"__x64_sys_read" { unnest }          /* the hop is listed */
"__x64_sys_read" { unnest { } }      /* and what it calls */
unnest { "__do_sys_read" }           /* upward: on the statement that lists */
```

The warning counts symbols, names up to three, and reports only what the
statement would otherwise have listed: `file("/a.c") { has func }` mentions the
folded functions of the file and not its folded types. An optional statement that a limit
cut says "at least N symbols" instead ([lower bounds](#incompleteness)), and
is not asked what else it left out.

**Naming a symbol ignores folding.** A statement that names what it wants —
exactly or by glob — is not an enumeration, so `"f" { "__compiletime_assert_123" }`
returns the declaration although `"f" { }` does not list it.

**What a macro calls is reached by edges, not by folding.** Macro edges are
*layerwise*: each layer records only what its own body names, so

```c
#define DEV_PRINT(x) do { printk(x); } while (0)

void handler(void) { DEV_PRINT(threshold); }
```

gives three edges — `handler -> threshold`, `handler -> DEV_PRINT`, and
`DEV_PRINT -> printk` — and `handler -> printk` is a two-hop traversal, exactly
as it would be for a chain of functions. A wrapper around a wrapper chains the
same way: `handler -> FATAL -> ERR -> MSG -> output`, one edge per `#define`.

```askl
macro("DEV_PRINT") { "printk" }        /* what the macro's body calls */
func("handler") { macro }              /* the macros it invokes */
```

**What a macro declares is an edge from the macro.** An invocation that
supplies a declaration's name declares it, so

```c
static DEFINE_MUTEX(lock);
struct hooks { HOOK(struct ops_ret, open); };
```

gives `DEFINE_MUTEX -> lock` and `hooks -> HOOK -> hooks.open -> ops_ret`. The
variable does not lead to the macro; the file that wrote the invocation does.

```askl
macro("DEFINE_MUTEX") { }             /* every mutex declared with it */
{ "lock" }                            /* its users, and DEFINE_MUTEX */
macro("UCS_PROFILE_FUNC") { func }    /* the functions declared through it */
macro("KHASH_INIT") { unnest }        /* including the ones nobody calls by name */
```

The two kinds of edge a macro has are two relationships: what its invocations
declared is [`declares`](#declares-holds), what its body names is `refs`. The
default scope lists both.

```askl
macro("DEFINE_MUTEX") { declares data }   /* only what it declared */
macro("DEFINE_MUTEX") { refs }            /* only what its body names */
```

An index written by an older indexer records a declaration as an ordinary
reference; on it `declares` finds nothing and `refs` lists the mutexes too
([what an index states](#what-an-index-states)).

A macro that only declares a symbol *again* does not lead to it:
`EXPORT_SYMBOL(foo)` has no edge to `foo`. A macro is one node, so a path
through it joins invocations that have nothing to do with each other. See
[C indexing](/docs/c-indexing/#declares).

A name the macro *pastes together* belongs to whoever completed it. With
`#define CALL(a) ops.do_ ## a`, the caller of `CALL(send(x))` chose `send`, so
the edge to `ops.do_send` is the caller's, direct, and `CALL` has none. See
[C indexing](/docs/c-indexing/) for the rule.

**`nested`** narrows to exactly one structural level, and ignores folding. It
is how to ask for a container's own contents and nothing deeper:

```askl
file("main.c") { nested }              /* the file's own declarations, nothing deeper */
```

Because it is literal about levels and ignores folding, in the `BUILD_BUG_ON`
example `"f" { nested }` lists the generated declaration as well as `x`: both
sit directly in `f`. It does not look *inside* a macro either. A generated
declaration is placed where the compiler read it, not under the macro, so
`macro("X") { nested }` returns `X`'s edges: what its body names and what its
invocations declared, folded or not.

**`unnest`** lists everything, folded or not:

```askl
func("main") { unnest }             /* everything inside main */
```

Upward derivation uses the same knob. A bare `{ "x" }` surfaces every container
of `x` whose symbol is not folded; `nested` asks for just the one container `x`
literally sits in, and `unnest` for all of them:

```askl
{ "data_d" }            /* func_a, its file, its directory */
nested { "data_d" }     /* func_a */
```

> **Where the mode goes.** A traversal mode belongs to the statement whose
> reach it bounds. For downward traversal that is the statement *inside* the
> braces — `file("main.c") { nested }`, not `file("main.c") nested { }` — and
> for upward derivation it is the statement that owns the scope. A mode
> written on a statement acts on that statement only (`context nested` in
> braces holds one for every statement of them), and modes do not combine:
> the last one written wins.

**A mode decides whether folded symbols take part in a statement that names
nothing, never what a relationship means.** `unnest` acts on any unnamed
statement — one that lists, or one that lies between two statements that
name something: folded symbols stay out by default, and `unnest` brings them
in. `nested` lists one level on a statement that lists; on a statement
between two names it changes nothing, and its lines mean what their words
mean: `has` is containment at any depth. On a statement that names something
no mode changes anything. Under `and` and `not` between relationship words,
too, `nested` chooses which rows of a true pair are shown and never what the
pair is ([what a true pair shows](#pair-shows)).

```askl
dir("dir_root") { has file { has "data_d" } }          /* the file between them */
dir("dir_root") { has nested file { has "data_d" } }   /* the same: `nested` does not make `has` one level */
func("func_b") { has func { has "data_g" } }           /* nothing: the function between them is folded */
func("func_b") { has unnest func { has "data_g" } }    /* the folded gen_g between them, and data_g */
```

The folded notice ("leaves out N folded (macro-generated) symbols … Add
`unnest` to list them") is said of a statement that lists, where `unnest`
does list them. On a statement between two names it is not said: what
`unnest` lets in there is kept only if it relates to the statements around
it, and the notice cannot tell that without a read of its own.

**Under [`no`](#no) the same law holds.** A `no` statement that names
something tests folded symbols too, as any name finds them. One that names nothing leaves them out, as a listing does, so
`no calls func` ("calls no function") does not test the folded functions,
and says so where that changed which parents are kept. `unnest` on it tests
them:

```askl
context project("linux")
func(g"__x64_sys_*") { no calls func }          /* 454 kept: what calls only folded functions is kept */
func(g"__x64_sys_*") { unnest no calls func }   /* 233 kept: the folded callees are tested too */
```

The first says `` at least 65 symbols in `func(g"__x64_sys_*")` are kept
although they relate to folded (macro-generated) symbols: `no calls func`
did not test them. Add `unnest` to test them (`unnest no calls func`), or
name one. `` `unnest` does not look through a macro in between: that is two
lines, not a folded symbol.

### any (Any Symbol Type)

`any` is the type word that constrains **no** type. It behaves exactly like
`func`, `data` or `mod` — the same two forms — except that the type it asks
for is "all of them".

`any` always takes its argument. To drop, for one statement, a type a
[`context` line](#context) holds, write `any(type)` on it:

```askl
data { context data; any(type) { "bar" } }   /* the middle statement matches all types, not just data */
```

**`any("name")`** names a start, and matches that name at whatever type carries
it — where `func("ioctl")` finds only the function, `any("ioctl")` also finds
the macro and the struct:

```askl
any("ioctl")               /* the name, at every type */
any(g"ioctl_*")            /* globs work here as anywhere else */
func { { func "bar" } }     /* an untyped intermediate hop needs no `any` */
```

> **Note:** `any` with no argument is an error. Use `all` to enumerate.

## Other Words

### all (The Whole Index) {#all}

`all` takes no arguments. It is the [source](#sources) that holds the whole
index, and `where` filters it. A statement that starts from `all` names a
start, so it is [required](#required-and-optional-statements). Alone, it
enumerates what the filter after `where` allows, up to the read's limit:
`all where func` says ``at least 1001 symbols in `all`: the read that found
them stopped at its limit, …`` and shows 100 of them. With statements in its braces it is read
as any statement is. When what the filter allows fits the result budget
(`all where func("main") { some func }`), those rows are the start, exactly
as if `all where` were not written. When it does not fit and a statement in
its braces names a start (`all where func { "kfree" }`), `all` is not
enumerated: its rows are the ones reached from that statement, tested by the
filter after `where`, and a reach that stops at its budget says "at least
N". When nothing in its
braces names a start (`all { some func }`), the read starts from a
statement that writes a test of its own (here the functions; `all` itself
only when nothing does, as in `all { some }`) and reads at most 10,000 rows
of it and of each step from it: only rows that relate are shown, and a read
that stops at that budget says "at least N" of every statement.

A test that a [`context` line](#context) holds for a statement counts as a
test of its own: `all { context func; some }` starts from `some`, the
functions. A `context` line above `all` holds for `all` too, so it makes
neither statement narrower than the other: `context func; all { some }` and
`context project("linux"); all { some }` start from `all`, as `all { some }`
does, and `context project("linux"); all { some func }` starts from
`some func`, as `all { some func }` does.

```askl
all                                       /* Everything visible, budget-bounded */
all where func                            /* All functions, budget-bounded */
all where project("linux")                /* Everything in project linux, budget-bounded */
all where g"test.*"                       /* Everything under namespace test */
```

In braces `all` is what the parent relates to, and it is written only on
the left of [`minus`](#set-steps): `"vfs_read" { all minus #w }`. Anywhere
else in braces it would only repeat a shorter form (`{ all where func }` is
`{ func }`), and it is refused:

```text
`all` in braces is what the parent relates to, and is written only left of `minus`: write its tests alone (`{ func }`)
```

### some (required whatever it names) {#some}

`some`, in front of a statement in braces, makes it required whatever it
names: the parent is kept only if it relates to some
row of the statement, by the line the statement names. The rows are drawn,
as a named child's are. At top level the form that starts from every match
is [`all where …`](#all); in braces it is `some`.

```askl
"main" { some writes data }   /* main only if it writes some data */
"foo" { some dir }            /* foo only if it relates to a directory */
func("vfs_read") { some }     /* vfs_read only if it relates to anything */
```

A `some` that fails says why, in the response's warnings:

```
"vfs_read" { some data }
/* `some data` found nothing that relates to `"vfs_read"`, so `"vfs_read"` is left out */
```

See [Required and optional statements](#required-and-optional-statements).

### no (required to find nothing) {#no}

`no`, in front of a statement in braces, keeps the parent only when it has
**no** such child. It is read from the parent's rows (the callers of
`kfree` are never listed), and nothing of the `no` statement is shown:

```askl
context project("linux")
func(g"vfs_*") { no "kfree" }   /* the 103 of the 108 vfs_ functions that refer to no kfree */
```

What the word in front of a statement in braces does to its parent:

| In front | The parent is kept when | Shown |
|---|---|---|
| `some`, or the statement names a start | it has a body, and the statement finds something it relates to | what was found |
| nothing, and the statement names no start (a listing) | always | what it relates to |
| `no` | it has a body, and the statement finds nothing it relates to | nothing of the `no` statement |
| [`forced`](#forced) | always | a line drawn to every row of the statement |

"It has a body" is the [body rule](#symbol): a prototype, an `extern` or a
function only declared is never kept through `no`. In `ucx`,
`func("printf") { no "kfree" }` is empty and says `` `func("printf")` is
only declared in this index: it has no body to ask about `{ no "kfree" }`.
`` Write `symbol` on the parent to ask a symbol as a whole.

**Braces act on the statement they follow.** `no "b" { "c" }` is "no b that
relates to c", and `"a" { no "b" { no "c" } }` is "every b of a relates to
c":

```askl
context project("linux")
func("kvfree") { no func { "kmalloc" } }   /* kvfree: no function it refers to refers to kmalloc */
func("kvfree") { no func { "kfree" } }     /* empty: a function it refers to refers to kfree */
func("kvfree") { no func { no "kfree" } }  /* empty: is_vmalloc_addr, which it refers to, refers to no kfree */
```

A `no` statement that keeps its parent has no rows, so in its braces only
what takes part in the test is allowed. The rest is refused, and the error
says what to write instead:

| Written | Refused with | Write instead |
|---|---|---|
| `func(g"vfs_*") { no func { data } }` | `` `data` under `no` only lists, and nothing under `no` is shown: write `some data` to make it part of the test `` | `no func { some data }` |
| `func(g"vfs_*") { no @k "kfree" }` | `` `@k` under `no` would label rows the answer never shows: label a statement outside `no` `` | a label on a statement outside `no` |
| `func("vfs_read") { no "kfree" { forced "vfree" } }` | `` `forced "vfree"` under `no` would draw from rows the answer never shows: write `forced "vfree"` or `{ forced "vfree" }` beside the `no` statement `` | one of the two forms below |

The two forms beside the `no` statement draw from different rows:

```askl
context project("linux")
func("vfs_read") { no "kfree" ; forced "vfree" }       /* vfs_read, with a line drawn from it to vfree */
func("vfs_read") { no "kfree" ; { forced "vfree" } }   /* vfs_read, the 24 symbols it relates to, and a line from each of them to vfree */
```

`no` on a top-level statement is refused (`` `no` keeps a parent only when
it has no such child, and a top-level statement has no parent: to test a
parent, write the statement in its braces ``), and so are `no` on a
`context` line, beside `some` and beside `forced`.

**`no "b"` is not `some … and not "b"`.** `"a" { no "b" }` keeps an a that
relates to no b at all. `"a" { some func and not "b" }` keeps an a that
relates to some function other than b, whether or not it also relates to b:

```askl
context project("linux")
func("kvfree") { no "kfree" }                  /* empty: kvfree refers to kfree */
func("kvfree") { some func and not "kfree" }   /* kvfree, with is_vmalloc_addr and vfree */
```

The first says `` every `func("kvfree")` relates to `"kfree"`, so `no
"kfree"` keeps none ``. Beside another line of the parent the sentence
names the rows that passed it: `func("kvfree") { "vfree"; no "kfree" }`
says `` every `func("kvfree")` that passes its other tests relates to
`"kfree"`, so `no "kfree"` keeps none ``. Where no row passed the other
lines, their own note is said instead.

**A container is asked through what it holds.** A directory, a file or a
module relates to what its contents relate to, so
`dir("/linux/mm") { no "kfree" }` is empty and says `` every
`dir("/linux/mm")` relates to `"kfree"`, so `no "kfree"` keeps none ``:
some function in mm refers to kfree. For the functions of mm that do not,
write the hop: `dir("/linux/mm") { has func { no "kfree" } }` (``at least
976 symbols in `has func` ``: the read stops at its limit).

**`no calls "x"` means no direct line.** A call through a macro or a helper
is a longer path, and a longer path is written one statement per hop.
`evdev_read` reaches `schedule` through two macros:

```askl
context project("linux")
func("evdev_read") { no calls "schedule" }                              /* evdev_read: it calls no schedule directly */
func("evdev_read") { refs macro { refs macro { calls "schedule" } } }   /* the path: wait_event_interruptible, __wait_event_interruptible, schedule */
func(g"vfs_*") { no calls func { calls "kfree" } }                       /* the 101 vfs_ functions that call no function that calls kfree */
```

The longer path works under `no` as well, a middle hop included:
`func("evdev_read") { no refs macro { refs macro { calls "schedule" } } }`
is empty, because that path exists.

**`no` over a label.** `{ no #k }` keeps a parent that relates to no row
of `k`. A label holds what its statement found, so it differs from writing
that statement under `no`: a callee that is only declared is not in `k`
(its body could not be asked), and does not block the parent, while under
`no` it is unknown, and unknown is never a yes (below):

```askl
context project("linux")
quiet @k func { "kfree" }
func(g"vfs_*") { no #k }                   /* 102 vfs_ functions */
func(g"vfs_*") { no func { "kfree" } }     /* 101: one refers to a function only declared */
```

`k` stops at its read's limit (``at least 1001 symbols in `quiet @k func` ``),
yet `{ no #k }` is exact: under `no`, a cut label is tested per row by its
own statement (would it have found what the parent relates to), as a cut
right side of [`minus`](#set-steps) is. A row that test cannot decide is
left out, and the answer says "at least N".

`func(g"vfs_*") { no "kfree" }` and `#all minus #k` (in
[the set steps](#set-steps)) give the same 103 functions; a set step asks
nothing of its rows, so `minus` keeps a function only declared, where `no`
does not.

**Unknown inside `no` is never a yes.** What the braces under `no` reach is
unknown when it has no body anywhere in the index (a function declared and
defined nowhere): it counts as found, so the parent is not kept. A callee
with a prototype and a definition is judged by its definition. A reference
that states no role counts as a line under `no calls`, and a pair that
`and` or `not` cannot decide counts as present under `no refs and not
calls` ([the pair test](#pair-unknown)). A `no` statement
without braces (`no "b"`) asks nothing of its rows: a b only declared is a
b. Where a read stops at its limit, the parents it could not decide are left
out and the answer says "at least N".

```askl
context project("ucx")
func(g"ucs_*alloc*") { no func { "ucs_fatal" } }   /* 25 of the 36 functions */
```

Ten of them call a function `ucx` only declares, so whether that function
calls `ucs_fatal` is unknown, and the answer says `` 10 symbols in
`func(g"ucs_*alloc*")` are left out: each relates to a `func` that is only
declared in this index, so `{ "ucs_fatal" }` could not be asked of it. ``

**What `no` did not test is said**, in the warnings, at the `no`
statement's words:

| The answer says | What it means, and what to do |
|---|---|
| `` `"kfreee"` matched no symbols, so `no "kfreee"` kept every `func(g"vfs_*")` `` | A name under `no` (or in its braces) found nothing, so nothing was tested: check the spelling. |
| `` 10 symbols in `func(g"ucs_*alloc*")` are left out: each relates to a `func` that is only declared in this index, so `{ "ucs_fatal" }` could not be asked of it. `` | What they relate to has no body anywhere, so the test is unknown, and unknown is never a yes. |
| `` 1 symbol in `func(g"vfs_*")` is left out: it refers to `"WARN_ON"` without stating a role, so `no calls` could not be decided for it. `no refs "WARN_ON"` asks for no reference at all. `` | The index does not say whether that reference is a call (invoking a macro states no role). Run the form it names to leave out every parent that refers to it at all. |
| `` 2 symbols in `func(g"vfs_*")` are kept although they relate to what `hide(g"*inode*")` (line 2) hides: `no calls func` did not test it. Write `unhide` on it (`no calls func unhide`) to test everything. `` | `no` tests only what is not [hidden](#hide); said only when hiding changed which parents are kept. |
| `` at least 65 symbols in `func(g"__x64_sys_*")` are kept although they relate to folded (macro-generated) symbols: `no calls func` did not test them. Add `unnest` to test them (`unnest no calls func`), or name one. `` | A `no` statement that names nothing leaves folded symbols out ([traversal modes](#traversal-modes)); said only when that changed which parents are kept. |
| `` every `func("kvfree")` relates to `"kfree"`, so `no "kfree"` keeps none `` | The empty answer is the test's: every parent asked has the line. |
| `` every `func("kvfree")` that passes its other tests relates to `"kfree"`, so `no "kfree"` keeps none `` | The same beside other lines of the parent (`func("kvfree") { "vfree"; no "kfree" }`): rows passed those lines, and `no` left out each of them. |
| `` 3 symbols in `dir` are kept although they hold files the index did not read: `no "kfree"` did not test those files. `` | A file no compilation opened has no lines to test. |

The hidden row comes from

```askl
context project("linux")
context hide(g"*inode*")
func(g"vfs_*") { no calls func }          /* 12 kept, 2 of them only because hidden callees were not tested */
func(g"vfs_*") { no calls func unhide }   /* 10 kept */
```

A parent that is only declared gets the sentences of
[the body rule](#symbol), quoting the braces (`{ no "kfree" }`). A call
through a macro or a slot under `no` gets no notice: it is not a direct
line.

**`no` names no start.** A statement whose only name is under `no` starts
from nothing definite and is refused, with the form that starts from every
match:

```text
`func { no "kfree" }` starts from nothing definite, so it selects nothing: no statement in it names a start (a name such as `"main"`, a glob such as `g"vfs_*"`, or a source such as `search("…")` or `#label`).  To start from every match, write `all where func { no "kfree" }`
```

`all where func { no "kfree" }` is every function that refers to no kfree,
read within its budget: on the kernel it says `` at least 1001 symbols in
`all where func`: the read that found them stopped at its limit, … `` and
shows 100 of them.

### Name selection (quoted strings)

Selecting by name is written directly as a quoted string — there is no
functional form:

```askl
"main"          /* Symbols whose last name component is "main" */
"http.Handler"  /* Symbols with both "http" and "Handler" in their path */
g"user.*ate"    /* Glob pattern (see Pattern Matching above) */
```

### loc (Location Anchor)

Creates an ephemeral symbol at a specific file location — an anchor for
"start from this line":

```askl
loc("main.c", 42)                    /* file path (suffix match), 1-based line */
loc("main.c", 42, project="linux")   /* restricted to one project */
loc("drm_drv.c", 120) { func }       /* what does this line's code call? */
```

The path is a string; the line is a bare integer ≥ 1 — `loc("main.c", "42")` is rejected.

### hide (Leave Out) {#hide}

`hide(E)` leaves out what `E` selects. **Written on a statement it covers
that statement only; on a [`context` line](#context) it covers every
statement of the line's block, at any depth.** "This node and everything
below it" is the two together:

```askl
"main" hide(package("fmt")) { }                               /* main is no fmt symbol; its callees may be */
"main" { context hide(package("fmt")) }                       /* main's callees, without fmt */
"main" hide(package("fmt")) { context hide(package("fmt")) }  /* neither */
context hide(package("builtin") or package("fmt")); "process" { }  /* the whole query */
```

Inside `hide( … )` stand the tests a statement writes — a name, a glob, a
type word, `project(…)`, `package(…)` — joined with `and`, `or`, `not`.
What a name hides is what the name selects: `hide("foo")` hides the symbols
whose **leaf** is `foo`, as `not "foo"` does, so `"foo.bar" hide("foo")`
keeps `foo.bar`. A plain string stays literal, so a
wildcard needs a glob: `hide(g"kl*" and package("k8s.io/klog"))`.

`hide(E)` holds no kind: hidings add up, on one statement, on one line, on
several lines and along the nesting, and a second `hide` never replaces the
first. `not E` and `hide(E)` are two mechanisms: `not E` is a test of
the one statement it is written on, beside its other tests (see
[Boolean Operators](#boolean-operators)).

**Hiding comes before selecting.** What is hidden is not found by any
statement it covers, not even by its name: under a top-level
`context hide(package("fmt"))`, `"Sprintf"` is the Sprintf of every other
package. A statement that finds nothing because of a hiding gives an empty
answer, not an error. Hiding is local to its statement or block and says
nothing about the drawing: a symbol that one block hides and another
statement selects is in the answer, with every line the index has between it
and the other symbols shown.

#### unhide (Show Again) {#unhide}

`unhide(B)` shows again what `B` selects of what is hidden before it; a
bare `unhide` shows again everything hidden before it. It follows the same
rule as `hide`: **on a statement it covers that statement only, on a
`context` line every statement of its block**. It matches by set, of any
kind — `klog` out of a hidden `package("k8s.io")` — and it never selects.

```askl
context project("kueue") hide(package("fmt") or package("os"))

"main" {
  "setupControllers" { context unhide(package("os")) }        /* os again below it: os.Exit */
  "setupScheduler"   { context hide(package("k8s.io/klog")) }  /* and klog hidden too */
}
```

```askl
context hide(package("fmt"))
"Sprintf" unhide                 /* finds fmt's Sprintf: shown again for this statement */
```

**Hiding words are applied in order, and the last word that covers a symbol
decides.** The order is: the blocks farther out first; within a block, the
hiding words of its `context` lines as written — the lines in the order they
stand, the words of a line left to right; then a statement's own words, as
written. Starting from everything visible, each `hide(X)` hides what `X`
selects, each `unhide(B)` shows what `B` selects, and a bare `unhide` shows
everything:

| Written | What is hidden |
|---|---|
| `context hide(package("os")) unhide(package("os"))` | nothing: `os` is shown |
| `context unhide(package("os")) hide(package("os"))` | `os` |
| `context hide(package("k8s.io")) unhide(package("k8s.io/klog"))` | `k8s.io`, except `klog` |
| `context unhide hide(X)` | what was hidden outside is shown again, then `X` is hidden |
| `context hide(X) unhide` | nothing: everything is shown |

A `context` line still holds for every statement of its block wherever it
stands among them; written order matters only among hiding words. The same
words in another order are another hidden set.

An `unhide` with nothing hidden before it is never refused, at the top level
either: it gets a notice (below).

#### What the engine says about hiding {#hiding-notices}

Hiding never refuses a query that runs. Where it is the reason for what an
answer holds, the response's warnings say so, once per statement, and only
when it is true:

- **A statement that hiding emptied** names the hiding that hid what it
  would find and offers `unhide` on the statement, and, when the hiding
  stands farther out than the statement's own braces, the `context` form
  for its block. It is said only when the statement, run without its hidden
  set from the rows its parent has, would have found rows, and the hiding
  left out every one of them:

  ```askl
  context hide(package("test")); "d"
  /* `"d"` is empty because `hide(package("test"))` (line 1) hides what it
     would find: `test.d`. Write `unhide` on it (`"d" unhide`) to find it here */
  ```

  In braces, under a hiding of an outer block, it adds "or `context
  unhide("b")` in the braces of `"c"` for every statement there". The
  name's "matched no symbols" warning then suggests no other spelling:
  every spelling would be hidden as well.
- **An `unhide` that reaches nothing** says so: "`unhide("b")` (line 1)
  shows nothing again: no `hide` comes before it" (at the top level too),
  "`unhide` (line 1) before it already shows everything", or "what it
  selects is never what `hide(package("test"))` (line 1) hides" when the
  words tell that the two cannot meet (two packages, neither under the
  other).
- **A `hide` on a statement that cannot matter there**, because it hides
  nothing the statement would find, offers the `context` form in its braces:
  `"main" hide(package("fmt")) { }` is told "`hide(package("fmt"))` on
  `"main"` hides nothing `"main"` would find: a word on a statement covers
  that statement alone. To hide it in its braces, take it off `"main"` and
  write `context hide(package("fmt"))` on a line of them".
- **A general child that lists what a named sibling hides below**: siblings
  are independent, so in `"main" { "setupProbes" { context
  hide(package("net/http")) }; { { } } }` the general child lists
  `setupProbes` and, below it, what `net/http` holds. It is told:
  "`setupProbes` is also listed by `{ { } }` (line 1), which does not hide
  `package("net/http")` as `"setupProbes"` does in its braces: write `not
  "setupProbes"` there".

### context (Lines for a Block) {#context}

**Nothing carries by itself.** A word written on a statement — a type, a
project, a package, a relationship word, a limit, a nesting mode, a `hide`,
an `unhide` — acts on that statement only. What holds for a block is written as a line of
its own inside that block: a `context` line. It holds words a statement
could write for itself, and they hold for **every statement of its block, at
every depth**. At the top level the block is the whole query; in braces it
is the statements of the braces, and **not** the statement that owns them.
Several kinds may stand on one line, and `hide( … )` leaves out what it
names:

```askl
context project("kueue") hide(package("fmt") or package("k8s.io/klog"))

"main" { "Run" { } }   /* this and every other statement: kueue, without fmt and klog */
```

```askl
"main" {
  context calls
  { }                  /* two levels of calls: the line holds at every depth */
}
```

A `context` line is a line of its own; it may stand anywhere among the
statements of its block, before them or after them, and holds for all of
them. Its words follow `context` on the same line: a newline or a `;` ends
it, so in `"main" { context calls; { } }` the braces hold a line and one
statement. Braces that hold only `context` lines are empty braces: `"main" {
context calls }` is one level of calls.

#### What a context line holds {#context-carries}

```askl
context has
file("/main.go") { func { } }    /* func and the statement below it are reached by containment */
```

```askl
context func
"main" { { } }                   /* main's callees and theirs, functions only */
```

```askl
project("kueue") "main" {        /* main, in kueue */
  context project("kueue")
  "Run" { }                      /* Run and its callees, in kueue too */
}
```

A relationship word on a top-level line is for every statement in braces: a
top-level statement is reached from nothing.

#### One setting of each kind; the nearer replaces

One setting of each kind is in force for a statement: a nearer `context`
line, or the statement's own word, replaces a farther one of its kind. A
statement's own word replaces it **for that statement only**; the statements
in its braces are given the block's setting again:

```askl
"main" {
  context calls
  refs "x" { }                   /* x is reached by refs; what x relates to, by calls */
  "y" { context refs; { } }      /* below y, refs */
}
```

Two `context` lines of one block that both set a project (or a type, a
package, a relationship, a limit) are refused, whichever comes first —
position decides nothing. To look in either of two projects, write one
setting: `context project("a") or project("b")`. Lines of different kinds
compose, and hidings add up along the nesting: a `hide` never replaces
another (an [`unhide`](#unhide) shows part of it again).

`any(type)`, `any(project)`, `any(package)` and `any(relationship)` cancel
the setting of their kind: on a `context` line for the block, on a statement
for that statement. They hold the kind as a setting does, so a nearer line
of the kind replaces them, and a setting and its cancellation in one block
are two settings of one kind:

```askl
"main" {
  context func
  { context any(type) }          /* main's callees are functions; theirs, anything */
}
```

```askl
context project("myproject")
context hide(package("test"))          /* both hold for every statement */
"main" { context hide(package("mock")) }  /* main's callees: neither test nor mock */
```

#### A context line is not a statement

A `context` line configures its block; it never produces rows of its own.
What follows from that is an error rather than a silent surprise:

**It takes no names or sources.** A name (`"main"`, `func("main")`, a glob)
and a source (`#x`, `search(…)`, `loc(…)`, `all`) are what a statement starts
from; on a `context` line they would have nothing of their own to select.

```askl
context project("myproject") "main"    /* error: a name cannot be put in a context */

context project("myproject")           /* write it as its own statement */
"main"
```

**It takes no labels.** A label names *one* statement's result set, and
"every statement of a block" is not one result set. Labels belong on the statements a
`context` line holds for:

```askl
context @lib                           /* error: a context line is not a statement */

context project("myproject")           /* label the statement instead */
func("main") @lib
#lib { }
```

**It takes no `not E`.** `not E` is a test of the statement it is written on;
what is left out of every statement of a block is `hide(E)`.

**It has no braces.** `context { … }` and `context project("p") { … }` are
refused. `context` begins its line: a word in front of it is refused rather
than lost.

### project (Project Test) {#project-project-filter}

Keeps the symbols of one project (useful in multi-project setups).

```askl
project("myproject") "main" {}    /* main from myproject; what it relates to, from any project */
context project("myproject"); "main" {}   /* everything from myproject */
```

#### Filtering a project vs. narrowing the request

`project(...)` is a **test**: the query runs across every project the
request can see, and keeps the rows belonging to the named one. Which projects
are visible at all is a property of the **request**, not of the query text:

- HTTP: `POST /query?projects=linux,rdma-core`
- MCP: the `projects` argument of `askl_run`

Narrowing there is the cheaper of the two — the other projects stop existing
for that run, instead of being filtered out afterwards — and it leaves the
query text portable across workspaces. Omit it and every indexed project is
visible. An unknown project name is an error rather than an empty
result.

The two compose in the obvious way: narrowing to `linux` and then asking for
`project("rdma-core")` returns nothing, because `rdma-core` is not visible to
that request.

### package (Package Path Test) {#package-package-path-filter}

Keeps only symbols strictly under a package path. Written on a statement it
filters that statement; on a [`context` line](#context) every statement of
its block. It composes in [boolean expressions](#boolean-operators), and
`hide(package(…))` leaves a package out.

```askl
package("k8s.io/klog") "main" {}          /* main, under k8s.io/klog only */
"main" and not (g"kl*" and package("k8s.io/klog")) {}
```

### search (Full-text Content Search)

Full-text search over the raw source bytes of every indexed file. Each occurrence of the query becomes an ephemeral symbol anchored at that byte range, and what follows (`{ }`, `has`, `refs`, etc.) can compose with it just like any other source.

**Signature:**

```askl
search(query, case="smart", whole_word=false, limit=500)
```

- `query` — positional, always given; the string to search for. **≥ 3 characters.**
- `case` — a string, since it is tri-state: `"smart"` (default), `"sensitive"`, or `"insensitive"`.
- `whole_word` — boolean: `false` (default, substring match) or `true` (word-boundary match).
- `limit` — integer ≥ 1, default `500`, applied **per project**: each visible project contributes at most `limit` matches, and when any project hit it the result says so, so you know to narrow: `search("kfree", limit=5)` says `` at least 5 matches in `search("kfree", limit=5)`: the read that found them stopped at its limit, so each is a true match and there may be more. Narrow it with more specific text, `whole_word=true`, or `where project("name")` ``.

> ⚠️ **No regex support.** The query is matched as a *literal string* in every mode. `search("foo.*bar")` looks for the exact seven-character sequence `foo.*bar`, not a regex. `search("[a-z]+")` looks for the seven-character sequence `[a-z]+`. This is the most common surprise for users coming from `grep` / `ripgrep`; document your queries accordingly.

**Smart case (default).** Matches ripgrep's convention: if the query is all-lowercase the match is case-insensitive; if it contains any uppercase character it becomes case-sensitive. So `search("foo")` matches `foo`/`Foo`/`FOO`, but `search("Foo")` matches only `Foo`. To override, pass `case="sensitive"` or `case="insensitive"` explicitly.

**Whole-word vs substring.**

| `whole_word` | Behaviour |
|---|---|
| `false` (default) | `search("foo")` matches `foo`, `foobar`, `xfoo`, `foo_bar` — any substring occurrence. |
| `true` | `search("foo")` matches only occurrences bounded by non-word characters on both sides. Word characters are `[A-Za-z0-9_]`, so `foo_bar` counts as one word (no match on `foo`), but `foo.bar` splits on the dot and both `foo` and `bar` match. |

**Composition examples:**

```askl
search("mana_ib_reg_user") where project("kubernetes")
    /* Search only inside the kubernetes project */

search("HandleFunc", case="sensitive")
    /* Case-sensitive substring search */

search("open", whole_word=true) {}
    /* For every occurrence of the word "open", pull its children (via has/refs) */

search("EXPORT_SYMBOL", whole_word=true, limit=2000) where project("linux")
    /* Higher limit for a common macro */

search("kmalloc") union search("kzalloc")
    /* Either literal: search is literal, so join two searches with union */
```

See **[search()](/docs/design/search)** for the full architecture — the four SQL variants, the pg_trgm / tsvector pipeline, the byte-offset PL/pgSQL helper, and the correctness invariant across filter compositions. The results `search()` produces live on a per-query **ephemeral layer**; see **[Layers](/docs/design/layers)** for that data model and **[Caching](/docs/design/caching)** for how repeat and composed queries are kept cheap.

### forced (Draw a Line Yourself) {#forced}

`forced` is a word of the statement it is written on: the line from the
statement's parent is drawn by the query, from every symbol the parent
selects to every symbol the statement selects, whether or not the index
has one.

```askl
"parent" {
    forced "child"
}
```

The word may stand anywhere among the statement's terms, and what follows
it is an ordinary statement: `forced project("other") func "child"`,
`forced "a" or "b"`, `forced #label`. A forced statement keeps its own
braces, read from the index as any other: `"vfs_read" { forced "kfree" { } }`
lists what `kfree` relates to.

**A drawn line requires nothing.** The forced statement is selected by
itself, as a top-level statement would be. It narrows neither end: the
parent keeps every symbol it has whatever the forced statement matches,
and the forced statement is shown even where the parent matched nothing.
It bridges nothing either, so `func { "a"; forced "b" }` lists the
functions that relate to `a`; a parent with only a forced child still
needs a name of its own.

**A drawn line states what its `forced` says, and nothing otherwise.**
`forced(calls) "child"` draws a call. The words are `calls`, `writes`,
`takes` / `reads`, `holds` and `declares`, joined with `and`
(`forced(calls and writes) "child"`); `refs` is the same as no word. A
role word and a relation word are two rows, as the index would store them.
**No relationship applies to a drawn line**: what its `forced( … )` states
is what is drawn. A relationship word beside `forced`, before or after it,
is refused, offering the one spelling:

```
"parent" { calls forced "child" }
/* `calls` beside `forced`: a drawn line states what its `forced( … )` says,
   and a relationship word says nothing more of it: write `forced(calls) "child"` */
"parent" { has forced "child" }
/* `has` beside `forced`: containment cannot be drawn (…): write `forced "child"` */
```

and a `context` relationship of the block does not reach a forced statement:
`"parent" { context calls; forced "child" }` draws its line. The block's
other context — project, type, package, hiding — holds for what the forced
statement selects, as for every statement of the block.

**Refused:** `forced` on a top-level statement (a line needs a parent to
start from); a relationship word beside `forced`; `or`, `not` and `has`
inside `forced( … )` (a drawn line is a fact, not a test, and containment
is the tree the answer nests by); `forced` inside a filter expression;
`forced` twice in one statement.

**When to use:**
- Function pointer calls not detected by analysis
- Complex runtime relationships
- Simplified architectural views
- Working around analysis limitations

## Labels and Reuse

### label (Define a Label)

Labels a statement for later reuse with `use` (or the `#` shortcut).

**Long form:**
```askl
label("handlers") "handler" {}
```

**Shortcut syntax:**
```askl
@handlers "handler" {}
```

The `@` prefix is shorthand for `label("...")`. A label names the one
statement it is written on; a `context` line holds none.

### use (Reuse a Label)

References a previously labeled statement.

**Long form:**
```askl
label("handlers") "handler" {}
"main" { use("handlers") }    /* Reuse the handlers selection */
```

**Shortcut syntax:**
```askl
@handlers "handler" {}
"main" { #handlers }    /* Reuse the handlers selection */
```

The `#` prefix is shorthand for `use("...")`.

A label use is a [source](#sources): filter it with `where` and join it with
`union`, `minus` or `intersect` ([the set steps](#set-steps)). Under a parent it is [required](#required-and-optional-statements), as a
name is: `"main" { #handlers }` keeps `main` only if it relates to one of the
handlers.

```askl
@handlers "handler" {}
@workers "worker" {}
#handlers where project("backend") { }   /* the handlers in backend, and what they call */
#handlers union #workers                 /* the rows of either label */
```

A label use is a statement like any other: it stands for the instances its
label's statement found, each judged alone, and `#a symbol` stands for their
symbols ([instances and `symbol`](#symbol)).

```askl
context project("linux")
@a func("hyperv_cleanup") { "hv_set_msr" } ; #a { "__weak" }         /* the second statement is empty */
@a func("hyperv_cleanup") { "hv_set_msr" } ; #a symbol { "__weak" }  /* hyperv_cleanup, hv_set_msr, __weak */
```

The label holds the x86 definition, the one that calls `hv_set_msr`; the
`__weak` one is another instance. The first query draws what its first
statement found, and its note says `` `"__weak"` matched symbols, but none of
them relate to `#a`. Another instance of the same symbol does: write `#a
symbol`. ``

**Drawn to a label:**

```askl
label("handlers") "handler" {}
"main" { forced #handlers }  /* Draw a line from main to every handler */
```

### Ordering: labels reference earlier statements

A label is used only by the top-level statements **after** the one that
defines it (statements are separated by `;` or a newline). A statement in
braces is as late as its top-level statement. This holds for every label:
a `#x` or `use("x")`, and a `@x` inside a `layer { … }` block. Each
top-level statement is answered whole before the next starts, so a label
holds its statement's final rows, narrowed by everything in its braces:
`@x "a" { "b" }` holds only the `a` that relate to `b`, for a `#x` and for a
`@x` in a later layer alike.

```askl
@handlers "handler" {} ; "main" { #handlers }   /* OK — label defined earlier */
```

A label a later statement defines is refused:

```text
label `handlers` is defined by a later statement: a label is used only by the statements after the one that defines it; move that statement before this one, separated by `;`
```

A label used inside the top-level statement that defines it
(`func { "a" { @c func } ; #c }`) is refused as **not executable yet**: the
engine cannot run it today, which may change.

```text
label `c` is defined in this same statement: a label used inside the statement that defines it is not executable yet; define it in an earlier statement, separated by `;`
```

The rule exists because top-level statements are the query's only time
axis: each statement runs to its answer before the next starts, so an
earlier statement's label names a set that is complete and fixed; a label
is never narrowed by the statements that use it.

## Shortcuts

Askl provides shortcut syntax for labels and reuse, using the `@` and `#` prefixes:

| Shortcut | Equivalent | Description |
|----------|-----------|-------------|
| `@foo` | `label("foo")` | Labels the current statement as "foo" |
| `#foo` | `use("foo")` | Uses the labeled statement's results |

**Example:**
```askl
@handlers func("Handle") {}
"main" { #handlers }

/* Equivalent long form: */
label("handlers") func("Handle") {}
"main" { use("handlers") }
```

> **Note:** Comments are `/* ... */` or `//` to the end of the line. `#` is the use-shortcut, not a comment.

## Query Examples

### Basic Call Graph

```askl
"main" {{}}  /* main and two levels of callees */
```

### Who Calls This Function?

```askl
{ "targetFunction" }  /* All callers of targetFunction */
```

### Module Contents

```askl
mod("mypackage") { func }  /* All functions in module */
```

### Type Queries

```askl
type("Request")             /* Find a type by name */
type("Request") { type }   /* Types referenced by Request */
mod("net/http") { type }   /* All types in a module */
```

### Data Queries

```askl
data("Debug")               /* Find a data symbol by name */
func("main") { data }      /* Data symbols referenced by main */
mod("config") { data }     /* All data symbols in a module */
```

### Directory Contents

```askl
dir("/src") { has file }   /* All files in /src */
dir("/src") {}             /* Directories and files in /src */
```

### Mixed Relationships

```askl
mod("pkg") { "handler" {{}} }
/* Module pkg, functions named "handler" within it, and their call graph */
```

### Filter by Project and Type

```askl
context project("backend"); mod("api") { func("Create") }
/* Create functions in api module of backend project */
```

### Exclude Test Code

```askl
context hide(package("test") or package("mock"))
"main" {{}}  /* Call graph excluding the test and mock packages */
```

### Asking by Relationship

These ask for one [relationship](#relationship-modifiers) instead of all four.
The ones with a role word, `declares` or `holds` read what the index records
([what an index states](#what-an-index-states)); the line with no word beside
each lists what the worded lines list, together.

```askl
/* Who calls through a slot, and who assigns it */
func { calls field("platform_driver.probe") }
func { writes field("platform_driver.probe") }
func { field("platform_driver.probe") }          /* both, together */

/* What a macro declares, and what its body names */
macro("DEFINE_MUTEX") { declares data }
macro("DEFINE_MUTEX") { refs }
macro("DEFINE_MUTEX") { data }                   /* the data of either kind */

/* A call across an ops table */
"vfs_read" { calls field { holds func } }
"vfs_read" { field { func } }                    /* no words: the same chain, and more */

/* A call chain, four deep */
"a" { context calls; "b" { "c" { "d" } } }

/* Only the contents, at every level */
file("/main.go") { context has; func { } }
```

## Scope Types

### Callee Scope

Shows what the parent symbol calls:

```askl
"parent" { "child" }  /* parent calls child */
```

### Caller Scope

Shows what calls the nested symbol:

```askl
{ "target" }  /* Functions that call target */
```

### Nested Scopes

Multi-level relationships:

```askl
"a" { "b" { "c" } }  /* a calls b, b calls c */
```

### Sibling Statements in a Scope

A scope may hold several statements, separated by `;` or a newline. The
required ones **conjoin**: the parent survives only where it relates to *each*
of them. An optional sibling still only lists: in `"main" { "a" ; data }` the
parent must relate to `a`, and its data is listed if it has any.

```askl
func("handler") { "validate" ; "log" }
/* handlers that call BOTH validate and log */
```

One child whose names are joined with `or` disjoins instead — that is the
whole difference between the two spellings:

```askl
func("handler") { "validate" or "log" }
/* handlers that call EITHER validate or log */
```

A sibling that matches nothing empties the conjunction, exactly as a lone child
would: `func("handler") { "validate" ; "typo" }` returns nothing at all. The
parent need not have a name: `func { "validate" ; "typo" }` returns nothing
too, because a bare `func` between two required siblings joins them into
one query — the functions calling both — rather than leaving two independent
answers.

The warnings point at the cause. A name that matches nothing gets its own
no-match warning and nothing else is reported. When every statement matches
but nothing relates to all of them, the query gets one note naming two
statements that do not meet, for example `` `"my_read"` matched symbols,
but none of them relate to `"via"` `` for `"via" { "my_read" }`, or
`` `"e"` matched symbols, but none of them relate to `func` `` for
`func { "b" ; "e" }`. The statement named last stands for its rows as the
rest of the query narrows them: here, the functions that call `"b"`. Where
the engine cannot prove which pair is the empty one, the query comes back
empty with no note.

A `;` between **top-level** statements is not this operator. It ends the
statement rather than adding a sibling; both statements run and their results
are unioned into one graph:

```askl
func("handler") { "validate" } ; func("handler") { "log" }
/* handlers calling validate, plus handlers calling log */
```

## Result Limits and Truncation {#result-limits}

Askl bounds work and responses at every level, and always says so when a
bound was hit. Two different kinds of limit exist, and they mean
different things:

### The result budget (per statement) {#result-budget}

Every **statement** gets its own result budget — by default 100 distinct
symbols. Statements never compete for one shared budget: in

```askl
mod("amdgpu") { func };

"sysfs_remove_file_from_group"
```

the read of `func` stops at its limit (it [says so](#incompleteness):
``at least 1001 symbols in `func`: …``), and the answer shows 100 of the
symbols it kept, while the statement `"sysfs_remove_file_from_group"` shows
every symbol it names — a statement that names a symbol always shows it, no
matter how large a neighbouring statement's fan-out is. When any statement
has more symbols than its budget, the response's `truncated` flag is set,
and the symbols shown are the first by file path, offset and id among
those the statement kept. When the statement's read was cut, which symbols it
kept, and so which are shown, can differ from one run to the next.

The words documented as *budget-bounded* elsewhere on this page —
`all` and bare enumerations — are read to the [read cap](#incompleteness)
like any statement, and the answer shows this budget of what they kept.
`search` is bounded by its own per-project `limit=` instead; its matches
meet the per-statement symbol cap only when the response is assembled.

#### Raising the limits: the word `limits()` {#limits-verb}

`limits(symbols=N, listing=M)` overrides the defaults on the statement it
is written on, and on that statement only; on a [`context` line](#context)
it holds for every statement of the line's block. At least one of `symbols` or `listing` must be given; `0` means
unlimited.

- `symbols` — distinct symbols (nodes) the statement's selection may ship.
- `listing` — rows in any single per-node listing: instances per node
  and distinct out-edges per node. An edge's call sites are never capped;
  the UI pages them from the edge endpoint. See
  [per-node listings](#paged-listings).

```askl
mod("amdgpu") { context limits(symbols=300); func }
/* the module's <=300 functions, instead of the default 100 */

func("handler") limits(listing=200)
/* show up to 200 instances and 200 out-edges on each handler node */
```

Because it rides in the query text, a shared `#q=` link carries its own
limits. A statement's own `limits()` wins over a `context` line's, and a
nearer line over a farther one, per field.

### Discovery caps and lower bounds {#incompleteness}

Separately from the result budget, every read that keeps a statement's rows
is capped for safety: it keeps the rows of at most 1000 symbols (the *read
cap*), and at most 10,000 rows. A read that stops at its limit says so, in
one sentence for every statement it cut. A statement read by itself whose
read found more than the read cap of symbols says:

```text
at least 1001 symbols in `g"*_lock"`: the read that found them stopped at
its limit, so each is a true match and there may be more. Narrow it with a
name or glob, a type word, `hide(...)`, `project(...)`, or fewer hops
```

The warning quotes the statement it is about; a query can earn several.
The response is then marked `incomplete`, and every count in it is a lower
bound: the report prints "100 of at least 1001 symbols", never "of 1001".

When the statements of one nested query are read together and that read
stops at its limit, each statement it cut says the same of what it kept:
`all where func("main") { some func }` says ``at least 1001 symbols in
`some func`: …``. An optional statement whose own read stops at its limit,
or whose neighbour's did, says it too:
`file("/linux/drivers/char/ipmi/bt-bmc.c") { has func symbol { } }` says
``at least N symbols in `{ }`: …``, and one that kept nothing says ``none
found in `<statement>` within the read's limit; there may be some``.

Every row shown for that statement is a true match of the whole query;
rows may be missing. The response is marked `incomplete` as above.

A read can also find every symbol and still stop at its limit of rows,
when the symbols have more instances than it keeps. It says that instead:
`project("linux") "init_module" or "cleanup_module"` (each name has
thousands of instances, one per driver) says

```text
all 2 symbols in `"init_module" or "cleanup_module"` are here, but not
every instance of them was read: the read stopped at its limit of rows, so
a line from an instance it left out may be missing. Narrow it with a name
or glob, a type word, `hide(...)`, `project(...)`, or fewer hops
```

This is stronger than the result budget: the symbol set itself may be
missing entries, and a capped statement's partial answer is never used
to narrow its neighbours. The fix is what the warning says — a narrower
query — not pagination.

The warning is said only when a limit cut something out of the answer.
What an optional statement leaves out for what it is does not count: on the kernel
`macro("EXPORT_SYMBOL_GPL") { }` lists one symbol and says nothing,
although the macro also refers to 20,817 [folded](#traversal-modes)
ones. Ask for those with `unnest` and the same query is cut at the cap,
and says so: ``none found in `unnest` within the read's limit; there may
be some``.

### Per-node listings are paged, not warned {#paged-listings}

Once the symbol set is settled, what each node *carries* (its instance
list, its edge listing) is capped for payload size and marked truncated
in the response (`instances_truncated`, `edges_truncated`). That is an
invitation to fetch more — the UI shows "More references" / "More
instances" in the node popup, and clients can page the
[references and instances endpoints](/docs/api#references) directly. It
never means the graph is wrong.

## Query Rules and Validation

### A statement must start somewhere

Every top-level statement, with its nested scopes, must start from
something definite at some nesting level: a name, a glob, or a source
(`#label`, `search(…)`, `loc(…)`, `all`).  `some` makes a child
required but starts nothing.

**Valid examples:**
```askl
"foo" {}            /* Direct selection */
{"foo"}             /* Selection in scope */
{{{"foo"}}}         /* Deeply nested selection */
all where func      /* Every function, budget-bounded */
```

**Invalid examples** (refused, offering the forms that start from every
match):
```askl
func                /* Constraint only: which functions? */
project("linux")    /* Constraint only: everything in linux is not a selection */
func { file }       /* A whole statement of constraints */
func { some file }  /* `some` makes `file` required, and starts nothing */
"a"; func           /* The second statement starts from nothing */
{{{{}}}}            /* Structure alone starts from nothing */
some func           /* `some` on a top-level statement: it has no parent */
```

The refusal quotes the statement and offers it started from every match:

```text
`func { file }` starts from nothing definite, so it selects nothing: no statement in it names a start (a name such as `"main"`, a glob such as `g"vfs_*"`, or a source such as `search("…")` or `#label`).  To start from every match, write `all where func { some file }` (each kept only if its braces find something) or `all where func { file }` (each, with what its braces find)
```

### Scopes Filter Results

Scopes only show results if the actual relationship exists. If `parent` doesn't call `child`, no results are displayed:

```askl
"parent" { "child" }  /* Empty if parent doesn't call child */
```
