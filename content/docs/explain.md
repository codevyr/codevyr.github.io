---
title: "Reading an Explanation"
description: "What askld prints for format=explain: the IR of a query, what the engine did with it on the database, the line shape, a worked example, and every token with its meaning"
weight: 220
---

An *explanation* is what `askld` prints when you ask it how it answered a
query instead of for the answer itself. It shows what the engine built from
the query and every step it then took on the database. Read it when a query is
slow, when it returns less than you expected, or when you want to know which
statement the engine started from.

You ask for it with `format=explain` on [`POST /query`](/docs/api#query):

```sh
curl -s 'http://localhost:3002/query?format=explain' \
  -H 'Content-Type: text/plain' \
  --data-binary 'dir("/linux/mm") { some func { "kfree" } }'
```

The answer is plain text. Two parameters change what it holds:
`sections=ir` prints only the first block (below), computed from the query
without running it, and `legend=true` ends the explanation with a
[legend](#legend) of every word it printed. Both are listed with the other
[query parameters](/docs/api#query-parameters).

## The two blocks {#blocks}

An explanation starts with the line `askl explain` and the query, each line
numbered. Then come two blocks.

- **`== IR ==`** is everything the parsed query determines. *IR* stands for
  *intermediate representation*: the form the engine turns a query into before
  it reads anything. This block holds every statement of the query with its
  record (where it is written, whether it is required, the words it wrote, the
  context it is under), the conditions that join statements, the operands
  that feed them, and one line per core. It holds nothing about a run: no
  counts, no times, no rows. The same query always prints the same IR block.
- **`== execution ==`** is everything that happened on the database, in the
  order it happened: the caps and budgets of the request, the reads made
  before the query ran, then for each top-level statement how the engine
  started it and how it finished it, the value each statement ended with, the
  reads made after every statement ran, and the answer or the error. A timed
  explanation (the server's always is) ends with the request's time and its
  slowest SQL statements.

A *statement* is one run of words of the query with its braces; a *top-level
statement* is one that no braces hold. A statement is *required* when its
parent can only keep a row if the statement has rows too: it names where to
start (a name, a glob, a source), it is written with `some`, or it lies
between two such statements. Every other statement is *optional*: it is
shown with what its parent kept and removes nothing. The required statements
of one top-level statement, read together, are its *core*.

## The line shape {#lines}

Every line has the same shape: **an operation, then the one thing it is
about, then named attributes, then ` : ` and its type.**

```text
%16 = read %2 step=rows:%14 cached_read persistent miss #0144aabe1e390ccb limit=58 rows=57 took=1.662ms : whole
```

Here `%16` is the value's name, `read` the operation, `%2` the subject (the
statement the read was for), everything up to ` : ` the attributes, and
`whole` the type.

- A line that starts with `%n = ` names a *value*, numbered in the order
  printed: the IR's values first, so an execution line can name a statement,
  a condition or a probe by its number. `Rk = ` names a read the engine
  planned (a *placed read*), `Sk = ` a stage read it planned for a core too
  big for one read. Other lines name nothing: a core, a stop.
- The *operation* is the first word (`statement`, `condition`, `read`,
  `probe`, `core`, …). The *subject* follows it: value numbers (`%2`), the
  query's own words in backticks, or one word.
- An *attribute* is `key=value` (`rows=150`) or a bare word that is a flag
  (`nolimit`, `fenced`). `n+` is a count that stopped early: more than n.
  `n/b` is a count against its budget. `%m(k)` is value `%m` with k
  instances. `#…` is the shape of a SQL statement: the first 16 hex digits of
  a hash of its text, the same for every run of that statement.
- The *type* comes last, after ` : `. In the IR it is the row type
  (`Set<Instance>`, or `Set<Symbol>` for a statement written with
  [`symbol`](/docs/syntax/#symbol)); in the execution it says what a read returned: `whole`
  (every row it asked for), `cut` (a limit cut rows out: a lower bound) or
  `runtime` (decided only when read).
- A line indented five spaces belongs to the line above it: a field of a
  statement's record, an arm of a walk, a test fused into a read, what a
  compiled read kept. A line indented seven spaces is an entry of a
  statement's context.
- A line ending in a colon is a heading (`probes:`, `placement:`,
  `start of %2:`). A heading is printed only when something stands under it.

Every word outside backticks is a *token*: one lowercase word that names one
thing, listed with its meaning in the [vocabulary](#vocabulary). The only
other text is the query itself under `query:`, the notices under
`warnings:` and the failure under `error:`, printed as the user gets them.

## A worked example {#example}

This explanation comes from a development server with the Linux kernel
indexed. The query asks for the functions under `mm/` that refer to `kfree`.

```text
askl explain
query:
   1 | context project("linux"); dir("/linux/mm") { some func { "kfree" } }

== IR ==
%1 = context `context project("linux")` line=1
%2 = statement `dir("/linux/mm") { … }` line=1 : Set<Instance>
     in       top
     role     required why=start
     own      `dir("/linux/mm")`
     relates  none
     context
       project `project("linux")` line=1
%3 = statement `some func { … }` line=1 : Set<Instance>
     in       %2
     some
     role     required why=some
     own      `func`
     relates  has|refs|declares|holds bare
     context
       project `project("linux")` line=1
%4 = statement `"kfree"` line=1 : Set<Instance>
     in       %3
     role     required why=start
     own      `"kfree"`
     relates  has|refs|declares|holds bare
     context
       project `project("linux")` line=1
%5 = condition %3 in=%2 edge=has|refs|declares|holds visits=Reference,Instance bodies : Set<Instance>
%6 = condition %4 in=%3 edge=has|refs|declares|holds visits=Reference,Instance bodies : Set<Instance>
core %2 %3 %4 lines=%5,%6

== execution ==
limits: read=1000 keeps=10000 probe=1000 edge=100 symbols=100
budgets: target=30000 extent=500000 all=10000 tests=48 depth=8

preparation:
%7 = read cached_read plain miss #bfc7f4e051b644ca nolimit took=0.487ms

start of %2:
probes:
%8 = probe %2 : Set<Instance, whole> 150
%9 = read %2 step=probe:%8 cached_read plain miss #a823b47e4bff1393 nolimit took=2.007ms
%10 = probe %4 : Set<Instance, whole> 4
%11 = read %4 step=probe:%10 cached_read plain miss #50b5d64b60df0c1e nolimit took=1.610ms
counts:
%12 = read %4 step=count cached_read plain miss #8626da72a95a2e54 nolimit took=38.619ms
%13 = read %4 step=count cached_read plain miss #80244efea0e09da0 nolimit took=3.563ms
placement:
core %2 %3 %4 root=%2 why=cheapest rows=150
     alternative %2 work=150/500000,~150/500000,~150/500000
     alternative %4 work=4/500000,30001..~30001/30000,8/500000 : cut
R1 = read %2 driver=own work=150/500000 kept=150 known=measured,measured actual=57 : whole
R2 = read %4 driver=own work=4/500000 kept=4 known=measured,measured actual=4 : whole
R3 = read %5 driver=walk from=%2 work=~150/500000,~150/500000 kept=? known=guess,unknown actual=145 walked=103893/500000,13931/500000 : runtime
     arm refs kind=extent budget=500000 visits=Reference
     arm has kind=extent budget=500000 visits=Instance
     test %3 depth=1
     test %6 depth=2
     ids %4 fenced

reads of %2:
compiled:
core %2 %3 %4 root=%2
%14 = compiled %2
     kept %2 how=ids : Set<Instance, whole> 57
     kept %3 how=walk along=%5 from=%2 : Set<Instance, whole> 145
     kept %4 how=ids along=%6 from=%3 : Set<Instance, whole> 4
%15 = read %2 step=compiled:%14 cached_read plain miss #18b9780c3d4fa47b nolimit took=279.284ms
%16 = read %2 step=rows:%14 cached_read persistent miss #0144aabe1e390ccb limit=58 rows=57 took=1.662ms : whole
%17 = read %3 step=rows:%14 cached_read persistent miss #de0bbb78f97431e5 limit=146 rows=145 took=2.488ms : whole
%18 = read %4 step=rows:%14 cached_read persistent miss #0144aabe1e390ccb limit=5 rows=4 took=1.224ms : whole
%19 = read %4 step=rows:%14 cached_read persistent miss #6dd7c0d42956573b limit=1001 rows=181 took=2.695ms : whole
%20 = read %2 step=rows:%14 cached_read persistent miss #17adc25f033687c1 limit=1001 rows=475 took=27.082ms : whole
%21 = read %3 step=rows:%14 cached_read persistent miss #6dd7c0d42956573b limit=1001 rows=475 took=11.167ms : whole
%22 = read %4 step=rows:%14 cached_read persistent miss #6e27c34ff7f4f9ac limit=1001 rows=0 took=0.984ms : whole
%23 = read %3 step=rows:%14 cached_read persistent miss #17adc25f033687c1 limit=1001 rows=181 took=49.941ms : whole
%24 = read %2 step=rows:%14 cached_read plain miss #455f43fc0dc60017 nolimit took=1.403ms
%25 = read %2 step=rows:%14 cached_read persistent miss #7094a47168d73c64 limit=1001 rows=123 took=5.104ms : whole
%26 = read %3 step=rows:%14 cached_read plain miss #455f43fc0dc60017 nolimit took=1.243ms
%27 = read %3 step=rows:%14 cached_read persistent miss #6e27c34ff7f4f9ac limit=1001 rows=123 took=2.215ms : whole
%28 = read %3 step=rows:%14 cached_read persistent miss #7094a47168d73c64 limit=1001 rows=0 took=3.829ms : whole

results:
value %2 symbols=1 : Set<Instance, whole> 57
value %3 symbols=145 : Set<Instance, whole> 145
value %4 symbols=1 : Set<Instance, whole> 4

after the statements:
%29 = read step=notices cached_read plain miss #07d3fd81ee72ae52 nolimit took=0.138ms
%30 = read step=notices cached_read persistent miss #f943556e336374ce limit=1001 rows=57 took=0.997ms : whole
%31 = read step=notices cached_read plain miss #d3e9b8cecab7d88c nolimit took=29.209ms
%32 = read step=notices cached_read persistent miss #5c127780c4bbecdd limit=1001 rows=55 took=1.111ms : whole
%33 = read step=notices cached_read plain miss #908dbeaf133d8b90 nolimit took=15.358ms
%34 = read step=notices cached_read persistent miss #00291d615321b25a nolimit took=26.237ms
%35 = read step=notices cached_read plain miss #b9e525a6fbcf7478 nolimit took=41.003ms
%36 = read step=answer cached_read persistent miss #0e0632e67cad4ea2 nolimit took=34.247ms
%37 = read step=answer cached_read persistent miss #3ff7ece912e8cf58 nolimit took=2.812ms

answer:
     totals instances=205 symbols=146 shown=101 references=455 edges=209 containment=104
warnings:
     none

time:
     request took=548.263ms statements=28 summed=587.719ms
slowest:
     slow %15 took=279.284ms for=%2 step=compiled:%14 cached_read plain #18b9780c3d4fa47b
     slow %23 took=49.941ms for=%3 step=rows:%14 cached_read persistent #17adc25f033687c1
     slow %35 took=41.003ms step=notices cached_read plain #b9e525a6fbcf7478
     slow %12 took=38.619ms for=%4 step=count cached_read plain #8626da72a95a2e54
     slow %36 took=34.247ms step=answer cached_read persistent #0e0632e67cad4ea2
```

## How to read it, top to bottom {#reading}

**The IR block.** `%1` is the `context` line: it is numbered where it is
written, but it is not something the engine reads. What it sets shows in the
records of the statements it holds for: each of `%2`, `%3` and `%4` has the
entry `project` under its `context` field. Then the three statements, in the
order they are written, each with its record:

- `%2`, `dir("/linux/mm")`, is at the top (`in top`). It is required because
  it names where to start (`why=start`).
- `%3`, `some func`, is in the braces of `%2` (`in %2`), written with `some`,
  and required for that reason (`why=some`). No relationship word was
  written before it, so it relates to `%2` by every relationship the bare
  braces admit (`has|refs|declares|holds bare`).
- `%4`, `"kfree"`, is in the braces of `%3` and names a start.

`%5` and `%6` are the conditions: `%5` is how `%3` is reached from `%2`,
`%6` how `%4` is reached from `%3`. Both end with `bodies`: each is a test,
so it starts only where its parent has a body (a definition, a file that was
read, the place of a directory), never at a declaration or a comment; see
[Instances and the word `symbol`](/docs/syntax/#symbol). The last line says
that the three statements form one core joined by those two conditions.

A statement written with `no` is not a condition but an `antijoin`, the test
that removes from its parent every row from which a line runs to what the
statement found. For `func(g"vfs_*") { no "kfree" }` the IR ends with

```text
%3 = statement `no "kfree"` line=1 : Set<Instance>
     in       %2
     no
     role     required why=start
     own      `"kfree"`
     relates  has|refs|declares|holds bare
     context
       project `project("linux")` line=1
%4 = antijoin %3 in=%2 edge=has|refs|declares|holds visits=Reference,Instance bodies : Set<Instance>
core %2
core %3
```

The `no` statement is a core of its own, resolved by itself before its
parent is tested, and nothing it finds is drawn.

A [set step](/docs/syntax/#set-steps) is an instruction of its statement's
head. For `quiet @all func(g"vfs_*"); quiet @k func { "kfree" }; #all minus
#k` the statement `#all minus #k` reads its two labels as operands, and
`minus` compares them by symbol (`by=symbols`; with `instances( … )` on the
right, `by=rows`):

```text
%5 = statement `#all minus #k` line=1 : Set<Instance>
     in       top
     role     required why=start
     own      `#all` `#k`
     relates  none
     context
       project `project("linux")` line=1
%6 = operand %5 source=label text=`#all` from=%2 : Set<Symbol>
%7 = operand %5 source=label text=`#k` from=%3 : Set<Symbol>
%8 = minus %6 %7 by=symbols : Set<Instance>
```

Under `results:`, the `step` line says how the step ran:

```text
value %3 symbols=1001 : Set<Instance, cut> 1001
value %5 symbols=103 : Set<Instance, whole> 268
step %8 left=108 right=1001 out=103 tested=108 found=5 notfound=103 : whole
```

`k` was cut at 1001 symbols, so absence from it says nothing by itself:
each of the 108 symbols on the left was asked of `k`'s own statement
(`tested=`), 5 of them it would have found and `minus` removed them
(`found=`), 103 it would not (`notfound=`), and the result is whole. A
symbol that test could not decide would be counted as `undecided=` and
make the result `cut`.

**The execution block.** `limits:` gives the request's caps: a read that
keeps a statement's rows keeps the rows of at most 1000 symbols (`read=`),
within 10000 rows (`keeps=`); a probe resolves a statement of at most 1000
symbols (`probe=`); each symbol lists at most 100 edges (`edge=`); and the
answer shows at most 100 symbols of each statement (`symbols=`). `budgets:` gives how
far a walk may go before the engine gives up on it, and how many tests one
read may hold (`tests=`) and how deep they may nest (`depth=`). A core whose
one read would go past those two is not refused: it is read in stages, each
statement by itself from the ids of its whole neighbours, round by round
(`stages of …:`, `round 1:`, the stage reads `S1`, `S2`, …), and then once
as any other. A stage cut by a limit is read again with the statements
around it as one read (a *ring*, `stage=ring`), growing one statement
further at a time while that read stays within the limits of one read; a
stage still cut then makes every statement of the core say "at least N". `preparation:` is the one read made before the query
started.

`start of %2:` is how the engine started the tree of `%2`. First the
`probes:`: `%8` asked how many instances `%2` selects on its own words
and got exactly 150 (`Set<Instance, whole> 150`); `%9` is the
SQL statement that probe issued. `%10` and `%11` do the same for `%4`: 4
instances. Then the `counts:`: two SQL statements that counted how far a
walk from `%4` would go. Then the `placement:`, the plan the engine made
from those numbers: read the core from `%2` (`root=%2`), because of the
statements the core can be read from, its read works the least
(`why=cheapest`). The `alternative` lines under it are the ways that were
compared, the chosen one included, each with the work of its walks as rows
over their budget: a read from `%4` would walk at least 30001 references of
a budget of 30000, so it is known to be cut (`: cut`), and one known to be
cut comes last. `R1` to `R3` are the planned reads: `%2` and `%4` each by their
own words, and the condition `%5` by a walk from `%2` with two arms (along
references and along containment), testing `%3` and `%6` inside that walk and
binding the ids of `%4` into it.

Each planned read also says what the engine expected of it before it ran,
and what it then kept. `work=` is how much it expected to read, as rows over
the budget they are read under, one per arm; `kept=` how many rows it
expected to keep; `known=` how it knew each of the two, the work first:
`measured`, `bound`, `atleast`, `guess` or `unknown`; `actual=` what the read
kept in the end. `R1` was measured: 150 rows of a budget of 500000. For `R3`
the work is a guess (`~150/500000` for each arm) and the rows kept are
unknown (`?`), so whether it comes back whole is decided when it runs
(`runtime`). It kept 145. `walked=` is what its walks then visited, in the
same form as `work=`: 103893 references and 13931 contained rows, each of a
budget of 500000. The guess of 150 was far off; it only ordered the reads,
and the budget is what bounded this one.

`reads of %2:` is how the engine finished that tree. The core was read in
one compiled read, `%14`, issued for its root. What it kept: 57 instances of
`%2`, 145 of `%3` (walked from `%2` along `%5`) and 4 of `%4`. `%15` is the
compiled read itself, and `%16` to `%28` read back the rows it kept
(`step=rows:%14`). Every read in this run was answered by the database, not
by the result cache (`miss`).

`results:` gives each statement's final value: `%3` ended with 145
instances of 145 functions, all of them whole (no cap cut them). `after the
statements:` holds the reads that collected notices and drew the answer's
edges, and `answer:` the answer's size: 205 instances of 146 symbols before
the symbol cap, of which it shows 101 (`shown=`), and the references, edges
and containment read among those. There were no warnings.

`time:` says the request took 548 ms of wall time while its 28 SQL
statements took 588 ms summed (statements run concurrently, so the sum can
be larger). `slowest:` lists the five that took longest: here the compiled
read `%15` took 279 ms, so that is the one to look at first.

## The legend {#legend}

With `legend=true`, the explanation ends with a `legend:` section: one line
per token the explanation printed, each with its meaning, and no other
token. An excerpt, for a query like the one above:

```text
legend:
     op    core                 a core: the required statements of one top-level statement, read together, joined by their conditions (lines=)
     field role                 its role, required or optional, and for a required statement why it is required (why=)
     role  required             it must have rows for its parent to keep a row: it names a start, is written with some, or lies between two that do
     key   why=                 why it is so: one of the words written after why=
     key   why=cheapest         of every statement the core can be read from, the one whose read works the least (rows over the budget they are read under, summed; a range certainly below another first, else measured, else guessed, unknown the largest), a tie to the lower number; rows=: its own count
     word  cached_read          a read through the result cache
     mode  whole                it holds every row it asks for
```

Each line is the group, the token and its meaning, separated by runs of
spaces. The *group* says where on a line the token stands, so the same word
in two places is looked up in the right one:

- `op`: the operation, the first word of a line;
- `field`: a field of a statement's record, the first word of an indented
  line under a statement;
- `role`: the word after the field `role`;
- `entry`: the kind of a context entry, the first word of a line indented
  under the field `context`;
- `key`: a key, written `key=`, and each word written after it, `key=word`,
  listed right under its key;
- `word`: a bare word: a flag, a read's path, its cache branch, or whether
  the cache answered it (a flag can also stand after a key; it is
  listed here);
- `mode`: the mode in the type, after ` : ` or inside `Set<…>`.

The lines are sorted by group, in that order, and then by token. A query
that does not parse, or is refused before the engine builds its IR, printed
no token and gets no legend; a query that failed while executing has its
legend after its `error:`.

## Vocabulary {#vocabulary}

Every token the explanation can print, with its meaning, by group.

<!--
Copied from askl/askld/explain/legend.txt (the engine's full legend, a golden
file held by the test `the_full_legend_is_the_golden_file`): one table row
per line of that file, in its order, token and meaning unchanged. Regenerate
this section from that file whenever it changes.
-->

### Operations (`op`) {#vocabulary-op}

| Token | Meaning |
|---|---|
| `alternative` | one of the ways the choice on the line above was chosen among, each printed, the chosen one too, in the order compared: on a core, a statement it can be read from (root=); on a stage read, a neighbour it can be walked from (from=), or a statement its core can be read from; on a ring, a cut statement it can be read around; with what the estimator said its read works (work=), and the type cut when it is known to be cut; none when fewer than two were compared or nothing was known of any |
| `antijoin` | the test by which a statement written with no removes from its parent (in=) every row from which a line runs to what the statement ended with; the statement is resolved by itself first, and nothing it finds is drawn; under a compiled read, the antijoin that read tested of its parent's rows, driven from them, and how the statement was read (how=ids: whole by itself, a test from the smaller side; how=walk: walked to from the parent's rows), nothing of it kept |
| `arm` | one arm of a walk: the relation it walks (refs or has), its kind, its budget, the row type it visits and, when counted, how many it reaches |
| `compiled` | the compiled read of a core, issued for its root: one SQL statement that walks outward from the root, keeps the rows every condition admits, and reads each statement back out from what its neighbour kept |
| `condition` | the link by which a statement is reached from its parent (in=) when both are statements of one core, as a read of its own |
| `context` | a `context` line: numbered among the statements, no instruction of the IR; what it holds shows in the records of the statements it holds for |
| `core` | a core: the required statements of one top-level statement, read together, joined by their conditions (lines=) |
| `edgecapped` | how many shown symbols have more out-edges to shown symbols than the edge cap |
| `emptied` | the condition that emptied a compiled core which kept nothing, with the statement the fact is said on and the statement it names |
| `ids` | a statement read whole whose ids are bound into the read above without driving it |
| `intersect` | a set step of a statement's head: the rows of each value whose key (by=) is among the other's |
| `kept` | what the compiled read kept of a statement, and how the statement was read |
| `minus` | a set step of a statement's head: the rows of the first value whose key (by=) is not among the second's |
| `operand` | a source of a statement: a label's value, a materialised layer, or every row |
| `populate` | one SQL statement of a layer's populate transaction |
| `probe` | a probe of a statement: a read kept to the probe cap as a statement's read is to the read cap (its symbols, then their rows) that finds the instances the statement selects: whole when it has at most the probe cap in symbols and their rows fit 10 × the probe cap |
| `read` | a read: named Rk, a read the placement planned; named Sk, a stage read the placement planned for a core read in stages; named %n, one SQL statement the engine issued |
| `request` | the request's wall time, and what its statements took summed (they may overlap) |
| `slow` | one of the SQL statements that took longest |
| `statement` | a statement of the query, numbered in pre-order: its own words, the line they start on, its row type |
| `step` | a set step as it ran: how many symbols its two values held (left=, right=) and its result (out=), ? where they were not read, and whether the result is whole or cut |
| `stop` | a statement the placement cannot read, and why |
| `test` | an instruction fused into the read above as a test, nested depth= levels down |
| `totals` | the size of the engine's answer: its instances and symbols before the request's symbol cap, how many symbols it shows, and the references, edges and containment read among those; before the listing cap |
| `union` | a set step of a statement's head: the rows of either value |
| `unplaced` | the instructions the placement left unplaced because their core stopped |
| `value` | a statement's value: the instances it selected in the end |

### Record fields (`field`) {#vocabulary-field}

| Token | Meaning |
|---|---|
| `context` | the record of its block: what the context lines of the blocks around it hold for it |
| `drawn` | written with forced: a relation to its parent that is drawn and requires nothing |
| `in` | the statement whose braces hold it; top when none does |
| `no` | written with no: its parent keeps a row only when it has no such child; resolved by itself, and not drawn |
| `own` | the terms it wrote itself |
| `quiet` | written with quiet: computed but not drawn, and neither are the statements in its braces |
| `relates` | its relationship to the statement it is in |
| `role` | its role, required or optional, and for a required statement why it is required (why=) |
| `some` | written with some: required, whatever it names |

### Roles (`role`) {#vocabulary-role}

| Token | Meaning |
|---|---|
| `optional` | shown with what the statement next to it toward its core kept: its parent, or, when it stands above its core, its child; it removes nothing from it |
| `required` | it must have rows for its parent to keep a row: it names a start, is written with some, or lies between two that do |

### Context entries (`entry`) {#vocabulary-entry}

| Token | Meaning |
|---|---|
| `all` | the all setting in force |
| `hidden` | a term of the hidden list |
| `label` | a label in force |
| `limits` | the limits in force |
| `nesting` | the nesting setting in force: unnest or nested, from a context line |
| `package` | the package setting in force |
| `project` | the project setting in force |
| `relationship` | the relationship a context line holds for the block |
| `shown` | a term shown again by unhide |
| `type` | the type setting in force |

### Keys and the words after them (`key`) {#vocabulary-key}

| Token | Meaning |
|---|---|
| `actual=` | on a placed read, how many rows of the statement its kept= counts the executed read kept after the rest of its read narrowed them: at most what it kept itself, so it contradicts kept= only by exceeding its upper end |
| `all=` | the budget of a core nothing names a start of: the most rows its driver and each walk from it read |
| `along=` | the condition it was read along |
| `budget=` | the budget it is held to: an arm's in the rows it visits, a stop's in tests or levels |
| `by=` | what a set step compares a row by |
| `by=rows` | the row itself: the right side is written instances( … ), its exact instances |
| `by=symbols` | its symbol: a row stays or goes with every row of its symbol |
| `containment=` | how many containment edges |
| `count=` | how many rows a count read counted for the arm (n+: more than n) |
| `depth=` | how many levels down tests nest: a test's level; under budgets:, the most one read may nest; on a stop, how deep a read would nest |
| `driver=` | what drives the read |
| `driver=ids` | the ids of its operands, joined when more than one |
| `driver=kept` | the final rows of its neighbour from=, the next statement toward its core |
| `driver=materialised` | the rows its source materialised into its layer |
| `driver=own` | its own words, through the index |
| `driver=value` | the value of a label's statement, read whole |
| `driver=walk` | a walk from a statement read whole, one arm per relation |
| `edge=` | on a condition, the relationship words its test admits; under limits:, the edge cap per symbol (0: none) |
| `edges=` | how many edges the references are drawn as |
| `extent=` | the budget of an extent walk and of each drive from a walk into the tables, in rows |
| `for=` | the statement it was issued for |
| `found=` | on a set step, of the symbols tested=, how many the cut value's statement would have found |
| `from=` | the value it is read from |
| `how=` | how it was read |
| `how=cutlabel` | the rows a cut label gave it, bound as a test of its rows (with along=, both ways) and read back out against what was kept of from=: every statement of the core is then cut |
| `how=cutstaged` | the rows a cut stage kept of it, handed on cut: bound as a test of its rows (with along=, both ways) and read back out against what was kept of from=; every statement of the core is then cut |
| `how=ids` | its ids read whole; with along=, tested along that condition both ways and read back out against what was kept of from= |
| `how=own` | its own rows |
| `how=perrow` | tested per row of from= along the condition along=, not walked: at most per= rows per row and arm, then, for the rows left undecided, what the decided rows did not read of total= per arm; read out from what was kept of from= to the read cap |
| `how=staged` | its ids, given by a whole stage of its core (a core too big for one read): with along=, tested along that condition both ways and read back out against what was kept of from= |
| `how=walk` | walked along the condition along=, read back out from what was kept of from= |
| `in=` | the statement it is reached from |
| `instances=` | how many instances the answer holds |
| `keeps=` | under limits:, the most rows a statement's read keeps (10 × the read cap; a probe's, 10 × the probe cap); a read past it with every symbol found has not read every instance of them, a lower bound of rows |
| `kept=` | on a placed read, what the estimator said it keeps of the statement it reads (a walk: the statement it reaches) before it ran: n measured, l..h or ..h a bound, l.. at least l, ~g a guess, ? unknown |
| `kind=` | the kind of the walk |
| `kind=extent` | a walk of an extent: its budget is in the rows it visits |
| `kind=target` | a walk from a target: its budget is in references |
| `known=` | on a placed read, how its work= and its kept= are known, in that order: measured, bound, atleast, guess or unknown |
| `known=atleast` | at least a lower end above zero, from counts; no upper end (a guess beside it is printed ~g) |
| `known=bound` | at most an upper end, from counts, and at least a lower end when one is given |
| `known=guess` | only a guess: no upper end and no lower end above zero; never checked |
| `known=measured` | exactly: counted, or read whole |
| `known=unknown` | nothing is known of it |
| `left=` | on a set step, how many symbols its first value held |
| `limit=` | the limit its rows are compared with: as many rows as the limit means it was cut |
| `line=` | the line of the query it is written on, as numbered under query: |
| `lines=` | the conditions that join the statements of the core |
| `neighbour=` | the statement the fact names |
| `notfound=` | on a set step, of the symbols tested=, how many the cut value's statement would not have found |
| `out=` | on a set step, how many symbols its result held |
| `per=` | how many rows one row may read per arm |
| `probe=` | the probe cap, in symbols: a probe resolves a statement of at most this many symbols whose rows fit 10 × this |
| `read=` | the read cap, in symbols: every read that keeps a statement's rows (its own read, a compiled core's, a derive's) keeps the rows of at most this many symbols, every row of each, within keeps= rows; past the cap in symbols it is cut, past keeps= with every symbol found not every instance of them is read (a derive, which counts its symbols over rows read to keeps=, is cut) |
| `receiver=` | the statement the fact is said on |
| `references=` | how many references |
| `right=` | on a set step, how many symbols its second value held |
| `root=` | the statement the core is read from |
| `rows=` | how many rows: on a placed core, its root's; on a read, how many it returned (?: it never returned) |
| `shown=` | how many of the answer's symbols it shows under the symbol cap |
| `source=` | where its rows come from |
| `source=all` | every row |
| `source=label` | the value of the statement that defines the label |
| `source=materialised` | the rows a source materialised into an ephemeral layer |
| `source=undefined` | a label that no statement defines |
| `stage=` | when it runs beside its statement |
| `stage=after` | read after the core: an optional statement |
| `stage=before` | read before its statement: an operand |
| `stage=ring` | a ring of a core too big for one read: a cut stage's statement read in one read with the pending statements around it (its tests), from from=, bound by the ids of the whole statements beyond them; whole, each of them is whole |
| `stage=staged` | a stage of a core too big for one read: the statement read by itself, walked to from=, bound by the ids of the other statements it is next to that are whole (or, with none, of those handed on) |
| `statements=` | how many SQL statements |
| `step=` | the step it was issued in |
| `step=after` | an optional statement read from the final rows of the statement it names (after:%n), its neighbour toward its core, once its tree's cores are final |
| `step=answer` | the edges and the containment drawn between the answer's rows |
| `step=compiled` | the compiled read it names (compiled:%n), issued for its root |
| `step=count` | a count of a walk, made to choose a compiled core's root |
| `step=given` | the rows its source gives it: its labels' rows that pass its own words, read by id, before its tree is placed (a label use in no core of two statements: after its tree's cores); or its layers' rows that pass its own words, to the probe cap |
| `step=marked` | whether the empty core of the compiled read it names (marked:%n) has a match with `symbol` written on the statement: the check of its note's last sentence |
| `step=materialise` | making the statement's ephemeral layers |
| `step=notices` | the warnings and notices said once every statement ran |
| `step=own` | the statement's own read |
| `step=probe` | issued for the probe it names (probe:%n) |
| `step=rows` | what the compiled read it names (rows:%n) kept of the statement, read back with its families |
| `step=spared` | whether the empty core of the compiled read it names (spared:%n) has a match with one of its `no` lines not tested: whether a row passed the lines beside it |
| `step=stage` | the stage read it names (stage:Sk): the statement read by itself, a stage of a core too big for one read |
| `summed=` | what they took summed |
| `symbols=` | how many symbols; under limits:, the symbol cap per statement: the answer shows at most this many symbols of each statement and reads its edges among them (0: none) |
| `target=` | the budget of a walk from a target, in references |
| `tested=` | on a set step with a cut value whose absences it uses (the right side of minus) or completes (an operand of intersect), how many symbols in hand it asked of that value's own statement, read from their rows: found= of them it would have found (removed by minus, kept by intersect), notfound= it would not |
| `tests=` | how many tests: under budgets:, the most one read may hold; on a stop, how many a read would hold |
| `text=` | the source as written |
| `took=` | how long it took |
| `total=` | how many rows all rows together may read per arm |
| `undecided=` | on a set step, how many symbols of its first value it left undecided and did not keep (n+: at least n, rows past the probe cap were not in hand): its second value is the right side of minus and was cut, so absence from it is unknown, and the per-row test (tested=) could not decide them within its budget, or no such test exists; the result is cut |
| `unfinished=` | how many never finished |
| `visits=` | the row types its read visits |
| `walked=` | on a placed read, how many rows each arm of the executed read walked, in the form of work= (per arm, in order, rows/budget): n exactly, l.. at least l when the walk stopped at its budget (l is the budget plus one), ? where the read walked nothing to a budget on that arm (a statement given by id, a leaf tested per row); printed only when some arm walked |
| `why=` | why it is so: one of the words written after why= |
| `why=between` | it lies between two statements that are required because they name a start or are written with some |
| `why=budgeted` | nothing names where to start: of the core's statements, the one whose own read the estimator finds smallest drives the core (by what is known of the sizes, then one with a test of its own before the same words without it, then the first written); its rows and each walk from them are read to the budget all= (rows=count/budget) |
| `why=cheapest` | of every statement the core can be read from, the one whose read works the least (rows over the budget they are read under, summed; a range certainly below another first, else measured, else guessed, unknown the largest), a tie to the lower number; rows=: its own count |
| `why=depth` | one of its reads would nest its tests deeper than the budget a read may nest |
| `why=first` | nothing is known of the work of any statement the core can be read from: the first written that names a start |
| `why=no` | written with no: it starts its own component, resolved by itself before its parent is tested |
| `why=some` | written with some: required, whatever it names |
| `why=start` | it names where to start: a name, a glob, or a source that is not all |
| `why=tests` | one of its reads would hold more tests than the budget a read may hold |
| `work=` | on a placed read, what the estimator said it reads before it ran: per arm of a walk (one for an own read), in order; on an alternative, per read its way would make (its own rows first when it reads them, then each arm of each walk from rows in hand, outward), in order; the rows over the budget they are a share of, rows/budget; the rows n measured, l..h or ..h a bound, l.. at least l, ~g a guess, ? unknown |

### Bare words (`word`) {#vocabulary-word}

| Token | Meaning |
|---|---|
| `bare` | no relationship word was written: the edge read is the bare one |
| `bodies` | the line selects its parent: it starts only where what the parent stands for has a body: at an instance that has one (a definition, a file that was read, a place of a container), never at a declaration or a comment; under `symbol`, at any instance of a symbol one of whose instances has one |
| `cached_read` | a read through the result cache |
| `calls` | the relationship word calls: asks for the references whose token is the callee of a call, a call through a struct field too |
| `carried` | the words reach the braces below too |
| `declares` | the relationship word declares: asks for what the invocations of a macro declared |
| `direct_load` | a read that bypasses the result cache |
| `ephemeral` | the ephemeral half of a layered read |
| `fenced` | read apart, as a materialised part of the SQL statement: on an arm, read no further than its budget |
| `fetch_more` | a page fetched after the first |
| `has` | the relationship word has: asks for containment, the parent contains the child |
| `hit` | the result cache answered it |
| `holds` | the relationship word holds: asks for what a slot holds, the functions stored in a struct field or the implementations of an interface method |
| `layer_populate` | a statement of a layer's populate transaction |
| `miss` | the database answered it |
| `nolimit` | no limit: it returns what it asks for |
| `none` | nothing: no statement, no term, no relationship, no walk counted |
| `ordered` | it returned as many rows as its limit, in order |
| `persistent` | the persistent half of a layered read |
| `plain` | the plain branch: no layer |
| `reads` | the relationship word reads, the same as takes as it reads for data and fields: asks for the references whose value is used |
| `refs` | the relationship word refs: asks for ordinary references, a token of the parent names the child (not what a macro declares or a slot holds) |
| `takes` | the relationship word takes: asks for the references whose token is used without being called or written, a function's address passed, stored or returned |
| `top` | at the top level: in no statement's braces |
| `unordered` | it returned as many rows as its limit, in no order |
| `writes` | the relationship word writes: asks for the references whose token is assigned or initialised |

### Modes (`mode`) {#vocabulary-mode}

| Token | Meaning |
|---|---|
| `cut` | a limit cut something out of it: a lower bound |
| `runtime` | decided when read: not counted to its budget |
| `whole` | it holds every row it asks for |
