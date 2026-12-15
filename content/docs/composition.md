---
title: "Composition Model"
description: "Understanding containment relationships between symbols"
weight: 250
---

Askl's composition model allows you to query **containment relationships** between symbols. This is distinct from reference relationships (function calls) and enables powerful architectural queries.

## The containment tree

Containment is a tree the indexer writes down for every file: the module and
directory the file belongs to, the file itself, its declarations, and whatever
those declare in turn — a struct's fields, a closure inside a function, the
declarations a macro generated. The common shape:

```
directory
    └── module
        └── file
            ├── function
            │     └── nested declarations
            ├── type
            │     └── field
            ├── data
            └── macro
```

The tree is not derived from symbol types or byte ranges — a function can
declare a struct, a struct can hold a function-pointer field, and everything a
macro generates shares one byte range — so the indexer records a depth-first
interval per declaration and the engine reads containment from that. The shape
above is only the usual case; [Containment](/docs/design/containment/) has the
model. `type("file_operations") { has field }` works because the struct's
fields sit inside it in that tree.

## Containment and References

A statement in braces can be reached from its parent by four relationships
([Relationship Words](/docs/syntax/#relationship-modifiers)), and a word on
the statement says which. This page is
about the two that every index has: containment and references.

### References (`refs`)

Shows what symbols **call** or **reference** each other.

```askl
"foo" { refs "bar" }   /* foo references bar */
```

### Containment (`has`)

Shows what symbols **contain** other symbols.

```askl
mod("pkg") { has "handler" }   /* handler is IN pkg */
file("/main.go") { has func }  /* Functions IN main.go */
```

### The default: any relationship

A statement with no relationship word is reached by any of them: `"foo" {
"bar" }` keeps `bar` if `foo` references it or contains it, and
`file("/main.go") { func }` finds the file's functions without `has`.
Writing `has` or `refs` on a statement says how that statement is reached,
and only that one: the statements nested below are back to the default
unless a `context` line of their block says otherwise
([A relationship for a block](#relationship-for-a-block)).

## Containers need no `has`

Because a bare scope accepts any relationship, container selectors (`dir`, `file`,
`mod`) list their contents directly. Nothing is set implicitly, and type
selectors never change the relationship:

```askl
/* Functions the module contains — or references; `has` keeps only the contents */
mod("pkg") { func }
mod("pkg") { has func }

dir("/src") { has file }       /* Files in /src */
dir("/src") { file }           /* Those, and the files they include */
dir("/") {}                    /* Directories and files (default child types) */

/* "bar": referenced by main, or declared inside it */
dir("/") { func("main") { "bar" } }
```

A type word on the parent says nothing about the child: a scope with no
type word accepts every type. `dir("/src") { }` is everything under the
directory, and `dir("/src") { has file }` is its files
([a type word and the scopes around it](/docs/syntax/#type-word-scope)).

## Several Children in One Scope

A scope can hold more than one statement, separated by `;` or a newline.
Siblings that name something are required, and they **conjoin**: the parent
has to relate to **all** of them. A sibling without a name is optional and
only lists ([required and optional statements](/docs/syntax/#required-and-optional-statements)).

```askl
mod("api") { has "Encode" ; has "Decode" }
/* modules containing BOTH Encode and Decode */
```

Joining the two names with `or` in a **single** statement disjoins them
instead:

```askl
mod("api") { has "Encode" or "Decode" }
/* modules containing EITHER Encode or Decode */
```

(Two names side by side, `{ "Encode" "Decode" }`, are an error: a statement
holds one expression of each kind, and the error offers `or` and `and`.)

The conjunction is genuine, so a sibling that matches nothing removes the
parent: `mod("api") { has "Encode" ; has "Typo" }` returns nothing.

A `;` between **top-level** statements is a different separator — it ends the
statement instead of adding a sibling, and the two statements' results are
unioned:

```askl
mod("api") { has "Encode" } ; mod("api") { has "Decode" }
/* modules containing Encode, plus modules containing Decode */
```

The same contrast in the reference direction, and the rest of the scope
syntax, is in the
[Syntax Reference](/docs/syntax/#sibling-statements-in-a-scope).

## Practical Examples

### Find Functions in a Module

```askl
mod("api/handlers") { func }
```

Returns the module and all functions physically located within it.

> **Performance Note:** Inside scopes, a bare type word like `func` names no start: the statement is optional, and the engine derives its rows from the neighbouring statements instead of querying all symbols, choosing the cheapest direction from measured cardinality. To explicitly enumerate all functions regardless of context, write the top-level statement `all where func` (budget-bounded).

### Find What Module Contains a Function

```askl
mod { "processRequest" }
```

Returns the function "processRequest" and any modules that contain it.

### Mix Containment and References

```askl
mod("handlers") { "ServeHTTP" {{}} }
```

This query:
1. Selects the "handlers" module
2. Finds "ServeHTTP" functions **contained** in that module (a bare scope accepts containment)
3. Shows the call graph of those functions (two levels deep)

### Compare Container vs Explicit Relationship

```askl
/* Either kind: functions the module contains or references */
mod("pkg") { func }

/* Containment only: what functions are IN the module? */
mod("pkg") { has func }

/* References only: what functions does the module CALL? */
mod("pkg") { refs func }
```

The first is the union of the other two. The worked example below shows,
on the kernel, how far they can drift apart.

### Worked Example: "Defined In" vs "Referenced By"

A real query against the Linux kernel that shows why the distinction matters.
Ask for functions related to the `amdgpu` module that call `drm_dev_enter`:

```askl
mod("amdgpu") { func { "drm_dev_enter" } }
```

With the default relationship (any of them), the middle statement matches
any function the module *references* — which pulls in DRM-core helpers that
amdgpu merely calls or wires up, not functions amdgpu defines:

- `drm_dev_is_unplugged` (a header inline in `include/drm/drm_drv.h` whose
  body is a `drm_dev_enter` call) matches because amdgpu code calls it;
- `drm_show_fdinfo` (in `drm_file.c`) matches because `amdgpu_drv.c`
  references it in a fops initializer (`.show_fdinfo = drm_show_fdinfo`) —
  a function-pointer reference is still a reference.

To ask for functions **defined in** the module instead, say that the middle
statement is reached by containment. Each statement says how it is reached,
so the inner one is written as references:

```askl
mod("amdgpu") { has func { refs "drm_dev_enter" } }
```

This keeps only `amdgpu_*` functions whose bodies call `drm_dev_enter` and
drops the two DRM-core helpers. `has` is about the statement it is written
on and no other: leaving `refs` out gives the same answer here, because a
function cannot contain `drm_dev_enter`, and holding `has` for the whole block
with `context has` would ask for functions *containing* it and find none.

## A relationship for a block {#relationship-for-a-block}

**A relationship word says how the statement it is written on is reached,
and no other; a `context` line holds one** for every statement of its block,
at any depth, not for the statement that owns the braces. A statement that
writes its own word is reached by it, and the statements below it by the
line's again.

```askl
file {
    has "foo" {        /* the file contains foo */
        "bar"          /* the default again: any relationship */
    }
}

file {
    has "foo" {        /* the file contains foo */
        context has
        "bar"          /* HAS: foo contains bar */
    }
}

file {
    context has
    "foo" {            /* the file contains foo */
        refs "bar"     /* a word of its own: foo refers to bar */
    }
}
```

Type selectors (`func`, `mod`, `file`, …) take no part in it: they constrain
the symbol type and leave the relationship as they found it. A statement with
no word on it, and none held for its block, is reached by any relationship.
The full rule, for types, projects and hidings as well, is in the
[Syntax Reference](/docs/syntax/#context).

### Nested Containment

Use nested containers for multi-level containment:

```askl
dir("/src") {
    mod {
        func("handler")
    }
}
```

This finds:
1. The `/src` directory
2. Modules contained in that directory
3. Functions named "handler" contained in those modules

No explicit `has` needed — a statement with no word is reached by
containment too. To ask for containment and nothing else at every level,
write it on a `context` line:

```askl
dir("/src") {
    context has
    mod {
        func("handler")
    }
}
```

## Multi-Instance Symbols

Some symbols have multiple instances:

- A C **function**, **type** or **macro** has one per declaration and
  definition: `vfs_read` is declared in `include/linux/fs.h` and defined in
  `fs/read_write.c`
- A **module** has one instance per file it spans
- A **directory** has one instance per contained file

A statement stands for instances, and `has` reaches the instance its parent
holds: `file("/linux/include/linux/fs.h") { has func("vfs_read") }` is the
declaration. Written with [`symbol`](/docs/syntax/#symbol), a statement
stands for the whole symbol, all its instances together. A module or a
directory is one thing either way, however many files it spans.

When clicking on such nodes in the UI, a popup lists every instance of the
node's symbol, allowing you to navigate to specific files. The graph itself carries only
a count of the instances the result holds; the popup pages the instances
in from the server — in file order, with an exact total, and scoped to the
node's own containment context when a symbol is drawn once per container —
so a kernel module spanning hundreds of files opens as quickly as a
function, and fetching more never re-lays-out the graph. See the
[HTTP API](/docs/api#instances) for the underlying endpoint.

## Use Cases

### Architectural Queries

Find all handlers in a specific package:

```askl
mod("api/v1") { func("Handler") }
```

### Code Organization

See what's in a directory:

```askl
dir("/cmd") { mod { func("main") } }
```

### Dependency Scope

A function refers to what it names, not to the package the name lives in:
`zap.AddCaller()` is a reference to `AddCaller`. So "which functions use a
package" is asked through the package's contents, with a
[label](/docs/syntax/#labels-and-reuse):

```askl
/* The functions of myapp that use something of package "external" */
quiet mod("external") { has @used }
mod("myapp") { has func { refs #used } }

/* The other way round: the packages main names something of */
quiet "main" { refs @named }
mod { has #named }
```

The first statement is computed and not drawn (`quiet`); its label carries
what the package contains, or what `main` names, into the second.

What a *file* imports is a reference of its own, from the file to the package:

```askl
file("main.go") { refs mod }                 /* the packages main.go imports */
file { refs mod("external") }                /* the files that import it */
```

### Refactoring Support

Find functions that should be moved:

```askl
mod("utils") { func("http") }
```

If you have HTTP-related functions in a "utils" module, they might belong elsewhere.
