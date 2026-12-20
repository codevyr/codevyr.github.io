---
title: "Getting Started with Codevyr"
description: "A first session in the Codevyr UI: the screen, the default query, names, braces, relationship words, required and optional statements, and how to read the answer"
weight: 100
---

Codevyr indexes source code and answers questions about it: which functions
call a function, what a module contains, where a field is assigned. You ask in
Askl, a small query language, and the answer is drawn as a graph of symbols
and the lines between them.

Open **[ui.codevyr.com](https://ui.codevyr.com/?utm_source=codevyr.com&utm_medium=docs&utm_campaign=getting_started)**
in a browser. Nothing needs to be installed. Every query on this page can be
pasted into the query editor and run as it stands.

## The screen

A new visitor meets these parts, from top to bottom and left to right:

- **The toolbar.** **Run** runs the query in the editor (also `Ctrl+Enter`).
  The **Query** menu saves the query to a file, opens one, and copies a
  **Share Link** that opens the UI with the same query. The other buttons act
  on the graph: **Hand** and **Select** choose what dragging does (pan, or
  draw a selection box), **Merge** draws symbols of the same name as one node,
  **Redraw**, **Center**, **Fit View** and **Reset Zoom** arrange the view,
  **Search** finds a node by name (`Ctrl+F`), and **Screenshot** saves an
  image of all nodes or of the visible area.
- **Explorer**, on the left: the indexed projects, each a file tree. Click a
  file to open it.
- **Query**, in the middle: the editor. It completes the words of Askl as you
  type and shows what a word means when you hover over it.
- **Graph**, **Problems**, **Report** and **IR**, the tabs under the editor.
  Graph draws the answer. Problems lists the errors and warnings of the last
  run. Report prints the same answer as text, with source lines. IR shows how
  the engine read the query.
- **Code**, on the right: the source files you open from the graph or the
  Explorer.

## The default query

The editor starts with this query:

```askl
context hide(
    package("builtin") or package("fmt") or package("context") or
    package("os") or package("log") or package("runtime") or
    package("internal") or package("ioutil") or package("golang") or
    package("k8s.io/klog")
)

project("kubernetes") "main" {
    context project("kubernetes")
    "cli.Run" {}
}

project("kueue") "main" {
    context project("kueue")
    "NewTokenBucketRateLimiter"
}
```

Read it from the bottom up:

- `project("kueue") "main" { … "NewTokenBucketRateLimiter" }` asks for the
  functions named `main` in the kueue project that relate to a symbol named
  `NewTokenBucketRateLimiter`. Only one `main` in kueue does.
- `project("kubernetes") "main" { … "cli.Run" {} }` asks for the `main`
  functions of Kubernetes that call `cli.Run`, and, through the empty braces
  after `"cli.Run"`, for everything `cli.Run` calls in turn.
- The line `context project("kubernetes")` inside the braces makes the
  project hold for every statement in those braces. The `project("kubernetes")`
  written before `"main"` holds for `main` alone. A word written on a
  statement acts on that statement only.
- The first line, `context hide(…)`, stands at the top level, so it holds for
  every statement of the query. It leaves out the Go standard library and a
  few common libraries, which every `main` calls and which would crowd the
  graph.

Run it. The graph shows twelve functions: eight Kubernetes `main` functions,
`cli.Run`, and `cli.run`, which `cli.Run` calls, then the kueue `main` and
`NewTokenBucketRateLimiter`. Each of the two blocks is a *statement*: a name,
with the words written beside it and the statements in its braces. The
statements at the top level are independent, and their answers are drawn in
one graph.

## The indexed projects

The public instance indexes seven projects: `kubernetes` and `kueue`, written
in Go, and `linux`, `open-gpu-kernel-modules`, `rdma-core`, `ompi` and `ucx`,
written in C. The Explorer lists them.

A query looks in every project unless it says otherwise. Say it on one
statement with `project("…")`, or for a whole block with a `context` line:

```askl
project("kueue") "main"
```

```askl
context project("kueue")
"main"
```

Both find the five functions named `main` in kueue. Without the project,
`"main"` finds 48 symbols across all seven projects, including fields and
directories called `main`.

## Names

A quoted string is a name, and names match exactly, case included:

| Query | Finds |
|---|---|
| `project("kueue") "main"` | every symbol whose last name component is `main` |
| `project("kubernetes") "cli.Run"` | a dotted name: a `Run` with `cli` before it in its path; one function |
| `project("kubernetes") "cli"` | the `cli` module and directory, but not `client`: a name is never a prefix |
| `project("linux") func(g"vfs_read*")` | a glob, written `g"…"`: `vfs_read`, `vfs_readv`, `vfs_readlink` |
| `project("kueue") type("Workload")` | only the type named `Workload`; `"Workload"` alone also finds a function of that name |

A *type word* says what kind of symbol to find: `func`, `type`, `data`,
`field`, `macro`, `mod`, `file` and `dir`. With a name in parentheses it finds
that name of that type, as in `type("Workload")`. In a glob, `*` stands for
any run of characters; in a plain string it is an ordinary character. See
[pattern matching](/docs/syntax/#4-pattern-matching) for the full rules.

## Braces

Braces relate one statement to another. The statement before the braces is
the *parent*, the statements inside are its *children*.

```askl
context project("kubernetes")
"cli.Run" { }
```

`"cli.Run" { }` is `cli.Run` and everything it relates to: the functions it
calls, and the variables it uses. Empty braces list everything.

```askl
context project("kubernetes")
func { "cli.Run" }
```

`func { "cli.Run" }` turns the question around: the functions that relate to
`cli.Run`, which are the eight `main` functions that call it. Write `{
"cli.Run" }` without `func` and the answer also holds the files, directories
and modules those calls sit in, and those that contain `cli.Run`.

```askl
context project("kubernetes")
"main" { "cli.Run" { } }
```

Braces nest. This is a chain: the `main` functions that call `cli.Run`, and
what `cli.Run` calls.

## Relationship words

A child with no word on it is related to its parent in any way the index
records: the parent may contain it, refer to it, declare it (a macro and what
its invocation declared) or hold it (a dispatch slot and the function stored
in it). A *relationship word* on the child narrows that to one:

```askl
context project("kubernetes")
{ has "cli.Run" }
```

`has` keeps containment: the file, the directory and the module that contain
`cli.Run`.

```askl
project("linux") "vfs_read" { refs }
```

`refs` keeps references: every symbol a token of `vfs_read` names, which are
functions, types, fields and macros.

The word stands on the child, because it says how the child is reached from
its parent. `calls` narrows `refs` to the references that are calls:

```askl
project("linux") "vfs_read" { calls }
```

Of the 25 symbols `refs` lists, `calls` keeps the five functions `vfs_read`
calls, `rw_verify_area`, `new_sync_read`, `fsnotify_access`, `add_rchar` and
`inc_syscr`, and the field `file_operations.read`, the slot through which it
calls the file system's own read function. An index that does not record what
each reference does answers a role word with a notice in the Problems tab
instead.

The other words, `declares`, `holds`, `writes` and `takes`, and how to join
them with `or`, are described under
[relationship words](/docs/syntax/#relationship-modifiers).

## Required and optional statements

A child either filters its parent or only lists what the parent relates to.

A child that names something is **required**: the parent is kept only if it
relates to it.

```askl
context project("kueue")
"main" { "NewTokenBucketRateLimiter" }
```

Of the five `main` functions in kueue, one is kept, the one that calls
`NewTokenBucketRateLimiter`.

A child without a name is **optional**: it lists what each parent relates to,
and removes no parent.

```askl
context project("kueue")
"main" { data }
```

All five `main` functions are kept, each with the package-level variables it
uses, if any.

`some` in front of an unnamed child makes it required:

```askl
context project("kueue")
"main" { some data }
```

Now `kueuectl.main`, which uses no package-level variable, is left out. The
rule, with its edge cases, is in
[required and optional statements](/docs/syntax/#required-and-optional-statements).

## Leaving things out

`hide(…)` leaves out what it names. On a `context` line it holds for every
statement of the line's block, which at the top level is the whole query:

```askl
context project("kubernetes")
context hide(package("fmt") or package("os") or package("k8s.io/klog"))
"cli.Run" { }
```

`cli.Run` now relates only to `cli.run`. A `context` line inside braces holds
for the statements in those braces, and not for the parent:
`"cli.Run" { context hide(package("fmt")) }` hides `fmt` from what `cli.Run`
calls. `hide(package("fmt"))` written on `"cli.Run"` itself would hide
nothing, since `cli.Run` is not in `fmt`, and the engine says so.

`unhide` shows again what a hiding left out, on one statement or for a block:

```askl
context project("kubernetes")
context hide(package("fmt"))
"Fprintf" unhide
```

Without `unhide`, `"Fprintf"` would find every `Fprintf` except the one in
`fmt`. See [hide](/docs/syntax/#hide), [unhide](/docs/syntax/#unhide) and
[context](/docs/syntax/#context).

## Reading the result

**Nodes** are symbols: functions, types, fields, variables, macros, files,
directories and modules. A file, directory or module is drawn as a box, with
what it contains in the answer drawn inside it. **Edges** are the lines between them. An edge says that one
symbol refers to, contains, declares or holds the other.

Click a node to go to it. A file or directory opens in the Explorer, and a
symbol with one location opens there in the Code pane. A node with several
places, and any node you right-click, opens a popup. It lists the query
statements that selected the node, every location of its symbol grouped by kind
(definition, declaration, and so on), and a line **More instances (*n* of *m*
shown)** with **Load more** when not all locations came with the answer.
When the node has more references than one answer carries, a **More
references** section pages them in with **Load references**. These paged
lists never change the graph: the graph is complete without them. Click an
edge to see where in the source the reference is, or, when there are several
places, a popup of all of them.

The **Report** tab prints the answer as text: each symbol with its type and
location, and under it what it relates to. Its **Detail** menu chooses how
much source comes along (names, signature, or the whole body).

The **Problems** tab lists what the engine said about the last run. Click a
row to see the part of the query it is about. The warnings you will meet
first:

- **A name that matches nothing.**
  `` `"pritnk"` matched no symbols `` (in `linux`). When a name nearly matches
  others, or exists as another type, the warning adds the spelling to use:
  `project("kueue") func("main.go")` is told
  `` `func("main.go")` matched no symbols. Did you mean: file("main.go")? ``
- **Braces that relate nothing.** When both names exist but the parent does
  not relate to the child, the answer is empty and says
  `` `"NewTokenBucketRateLimiter"` matched symbols, but none of them relate to `"cli.Run"` ``.
- **Another instance would match.** A statement stands for instances: in
  C, a function declared in a header and defined in a `.c` file has two. In
  `project("linux") file("/linux/include/linux/slab.h") { has func { "kfree" } }`
  the header holds only the declarations, so the answer is empty and the
  note adds `` Another instance of the same symbol does: write `has func
  symbol`. `` With [`symbol`](/docs/syntax/#symbol) the statement stands for
  the whole symbol, and the query lists the eight functions whose bodies use
  `kfree`.
- **A `some` that found nothing.**
  `` `some type` found nothing that relates to `"main"`, so `"main"` is left out ``.
- **A cut answer.** `project("linux") { "printk" }` asks for everything that
  refers to `printk`, which is more than the engine reads at once. The graph
  is drawn from what was read, and the warning counts what was kept:
  ``at least N symbols in `project("linux")`: the read that found them
  stopped at its limit, so each is a true match and there may be more.
  Narrow it with a name or glob, a type word, `hide(...)`, `project(...)`,
  or fewer hops``, where N is how many the read kept (a little over 1000).
  Every symbol shown is a true match; more may exist. A statement read by
  itself, such as `g"*_lock"`, says the same of itself: ``at least N
  symbols in `g"*_lock"`: …``. When every symbol was found but a symbol has
  more instances than the read keeps, the warning says so instead:
  `project("linux") "init_module" or "cleanup_module"` says ``all 2 symbols
  in `"init_module" or "cleanup_module"` are here, but not every instance of
  them was read: …``.

The **IR** tab shows how the engine read the last query: each statement,
whether it is required or optional, and the words that hold for it. Hover over
a word to see what it means. Set **Detail** to *IR and execution* to also see
what the engine did on the database.
[Reading an Explanation](/docs/explain) explains every line.

## When something goes wrong

- **"starts from nothing definite".** Every query needs at least one
  statement that names where to start: a name, a glob, or a source such as
  `search("…")`. `func` alone, or `func { package("k8s.io/klog") }`, names
  nothing. The error offers the form that starts from every match, such as
  `all where func { some package("k8s.io/klog") }`; add a name instead when
  you can.
- **A word in the wrong place.** `calls "kfree"` at the top level is refused,
  because a top-level statement has no parent to be reached from. The error
  offers `{ calls "kfree" }` and `"kfree" { calls }`. Two names side by side,
  `"open" "close"`, are refused too; the error offers `"open" or "close"`.
- **Too many results.** A statement shows at most 100 symbols by default. When it finds
  more, the Report tab says so: `project("linux") g"*kmalloc*"` finds 255
  and says ``100 of 255 symbols in `project("linux") g"*kmalloc*"` are
  shown — narrow with a type word (`func`) or `hide(...)` ``; the other
  symbols were found but not shown. The sentence offers the ways that can
  still narrow that statement: here the project is already named, and no
  hop leads to a top-level statement. Narrow the query with a project, a
  type word or `hide(…)`, or raise the limit with
  [`limits(symbols=…)`](/docs/syntax/#limits-verb). A *cut* answer, with the
  warning "at least N symbols", "none found … there may be some" or "not
  every instance of them was read", is different: there the engine did not
  read everything, the count is a lower bound ("100 of at least 1001
  symbols"), and only a narrower query helps.
- **Nothing found.** Read the Problems tab first. If it is empty, check the
  project, the type word and the spelling: names match exactly, and a hidden
  package is not found even by its name.

## Next steps

- [Askl Syntax Reference](/docs/syntax): every word of the language, with
  examples.
- [Composition Model](/docs/composition): containment, and how a scope reads
  it.
- [Function Pointer Dispatch](/docs/dispatch): following calls through struct
  fields and Go interfaces.
- [Reading an Explanation](/docs/explain): what the IR tab and
  `format=explain` print.
- [HTTP API](/docs/api): running queries without the UI.
- [Local Deployment](/docs/local-deployment) and
  [C/C++ Indexing](/docs/c-indexing): running Codevyr on your own code.

**[Start querying →](https://ui.codevyr.com/?utm_source=codevyr.com&utm_medium=docs&utm_campaign=getting_started)**
