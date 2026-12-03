---
title: "Getting Started with Codevyr"
description: "Learn Askl query language basics and start analyzing code with Codevyr"
weight: 100
---

Welcome to Codevyr! This guide will teach you the basics of the Askl (Ask Language) query syntax to analyze and visualize your code dependencies.

## What is Codevyr?

Codevyr is a source code analysis platform that uses the Askl query language to help you:

- **Find Functions** - Locate specific functions across your codebase
- **Trace Dependencies** - See what calls what and build dependency graphs
- **Filter Results** - Focus on relevant parts of your code
- **Visualize Architecture** - Understand code relationships through interactive graphs

## Getting Started

### Access the Platform

Visit **[ui.codevyr.com](https://ui.codevyr.com/?utm_source=codevyr.com&utm_medium=docs&utm_campaign=getting_started)** to start using Codevyr.

**Note**: Currently adding new projects is not supported. You can test out Codevyr with pre-existing index of Kubernetes 1.32.3.

1. Start writing Askl queries in the query editor
2. Explore the generated dependency graphs

## Askl Query Language Basics

Askl (Ask Language) is Codevyr's query language for finding and filtering functions in your codebase.

### Basic Queries

#### 1. Simple Function Matching

Find all functions named "main":

```askl
"main"
```

This matches any symbol whose last name component is "main" across your entire codebase.

#### 2. Qualified Function Names

Find functions with specific package and function names:

```askl
"cli.Run"
```

This matches functions where the path contains both "cli" and "Run" tokens (compound pattern matching).

**Note**: Matching is context-sensitive and exact - "cli" will not match "click".

### Dependency Queries

#### 3. Show Function Dependencies (Callees)

Find what functions `cli.Run` calls:

```askl
"cli.Run" {

}
```

This shows `cli.Run` and all functions called by `cli.Run`.

#### 4. Show Function Callers

Find what functions call `cli.Run`:

```askl
{"cli.Run"}
```

This shows all functions that call `cli.Run`.

### Leaving things out with hide

Remove uninteresting functions from results:

```askl
"main" hide(package("builtin"))
```

This finds all "main" functions but leaves out those in the `builtin`
package. A word acts on the statement it is written on, and on no other:
`"main" hide(package("builtin")) { }` hides nothing from what `main`
calls. (The hiding and the name live in one statement — a statement made
*only* of filters has nothing to select and is rejected with a hint.)

#### Hiding for a Block (context)

Make a hiding apply to every statement of the query with a `context` line:

```askl
context hide(package("builtin")) hide(package("test"))

"main"
"cli.Run"
```

A `context` line holds for every statement of its block, wherever it stands —
before the statements or after them. At the top level the block is the whole
query; in braces it is the statements of the braces, so `"main" { context
hide(package("builtin")) }` hides from what `main` calls. A line can also set
a project, a type or a relationship — see [context](/docs/syntax/#context).

What is hidden is not found, not even by its name. To show it again, write
`unhide` — on one statement, or on a `context` line for a block:

```askl
context hide(package("builtin"))

"len" unhide                                   /* builtin's len after all */
"main" { context unhide(package("builtin")) }  /* what main calls, builtin included */
```

## Practical Examples

### Example 1: Explore Main Functions

```askl
"main" {
  
}
```

Shows all `main` functions and what they call.

## Tips for Success

### 🎯 Start Simple

1. Begin with basic function searches: `main`, `init`, `New`
2. Add scopes gradually to explore dependencies
3. Use `hide` to reduce noise

### 🔍 Effective Filtering

- **Package-level**: `package.Function`
- **Multiple terms**: `user.Create` (must contain both "user" and "Create")
- **Hiding**: `context hide(package("builtin"))` to skip the built-in package

### 📊 Reading Results

- **Nodes**: The matched symbols — functions, and also types, fields,
  variables, macros, files
- **Edges**: A reference from one symbol to another. Between two functions
  that is a call; a function also has edges to the types, fields, variables
  and macros its body names
- **Warnings**: ``too many results in `…`: this part of the graph is
  incomplete`` (or ``at least N in `…` ``) means the quoted statement
  matched more than the engine would enumerate — narrow it with a name,
  glob, type filter, `hide(...)`, or `project(...)`
- **More references / More instances**: a node popup showing one of these
  sections means the node has more edges or file locations than one
  response carries — click to page them in; the graph itself is complete

## Next Steps

Once you're comfortable with basic queries:

1. **Experiment** with complex nested scopes
2. **Combine** multiple filters and hidings
3. **Explore** the interactive graph features
4. **Share** interesting queries with your team

## Need Help?

### 🆘 Common Issues

**Q: My query returns too many results**
A: Add more specific filters or use `hide` to reduce noise. Each
command is capped at 100 symbols by default (`truncated` in the
response); a statement that overflows the engine's discovery cap also
carries an "incomplete" warning telling you to narrow it

**Q: My query returns nothing**
A: Read the warning: when the name exists under another type it offers the
spelling that finds it (`Did you mean: file("main.c")?`). Otherwise check
that the parent really refers to the child

**Q: My query errors with "starts from nothing definite"**
A: A query made only of constraints (`func`, `project(...)`) cannot select
anything by itself. Add a name (`"main"`) or a `search(...)`, or take one of
the two forms the error offers: `all where func { some data }` keeps the
functions whose braces find something, `all where func { data }` lists every
function with what its braces find (budget-bounded)

**Q: Function names don't match**
A: Remember matching is exact - check spelling and case

### 📚 Learn More

- Experiment with the interactive platform at [ui.codevyr.com](https://ui.codevyr.com/?utm_source=codevyr.com&utm_medium=docs&utm_campaign=getting_started)
- Try different query patterns on sample projects
- Use the graph controls to navigate complex results

---

**[Start querying your code now →](https://ui.codevyr.com/?utm_source=codevyr.com&utm_medium=docs&utm_campaign=getting_started)**
