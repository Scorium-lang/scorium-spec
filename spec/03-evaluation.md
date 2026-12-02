# 3. Evaluation rules

**Status: draft for the next language version; the `0.2.1` text is at tag
`v0.2.1`. Lua's own semantics are defined by the Scorium Lua profile (§7);
this section specifies how scripts take part in evaluation. Derived from
`scorium-rs` and cross-checked against `scorium-js`.**

## Identifier and interpolation resolution

Covered normatively in §1 (grammar) since it is a name-resolution rule
tied to the `Ident`/`Member` productions: the 5-step priority order
(local/param/loop-var → `@`-variable → sibling leaf → host value → literal
string fallback), and `$name` interpolation having no fallback. Repeated
here only as a cross-reference -- do not restate a second, possibly
divergent, version of this rule in an implementation's evaluation code.

## Member access (`base.field`)

A bare `base.field` where `base` resolves to nothing bindable (not a
local/variable/sibling-leaf/host-value) is **not** an error -- the whole
`base.field` token is a literal string (this is how dotted bare strings
like `cert.pem` work; see §1). Member access is only ever attempted when
`base` resolves to a real value, and the only value type with fields today
is `Color` via its three methods (§2) -- accessed only as a call
(`.darken(x)`), never as a bare field read. A non-call member read
(`color.darken` without `()`), or any member access on a resolved value
that is not `Color`, MUST raise `scorium::eval::type_error`.

## Variable and scope model

- `@name = expr` (`VarDef`) defines a variable visible to later items in
  the same or an enclosing scope. It is **not** reassignable once defined
  (see §1, Reassignment).
- `local name = expr` introduces a lexically scoped binding. A later
  `name = expr` **leaf-shaped** statement reassigns that local instead of
  emitting a leaf when the conditions in §1 (Reassignment) hold: the
  binding came from `local`, and no node body was entered since it was
  declared. This is the only mutation mechanism in the language.
- Function parameters (`fn f(a, b) { ... }`) are bound in a fresh scope
  pushed for the call; the scope is popped on return (normal or via
  `return`). Parameters and `for` loop variables resolve like locals but
  are never reassigned by a leaf-shaped statement.
- Sibling-leaf access: inside a node body, an earlier leaf's value is
  visible to later expressions in the same body by the leaf's key name,
  at priority 3 in identifier resolution (after locals/params, after
  `@`-variables, before host values).

## Control flow

- `if`/`elseif`/`else`: standard short-circuit evaluation of the first
  matching truthy condition; `else` runs if none matched. Conditions use
  the truthiness rule from §2 (only `Nil`/`false` are falsy).
- Numeric `for var = start, stop[, step] do ... end`: inclusive on both
  ends; default step `1`; a step of exactly `0` (as `Int(0)` or
  `Float(0.0)`) MUST be a `scorium::eval::type_error`, not an infinite
  loop or silent no-op. The loop variable is `Int` when the computed value
  has no fractional part, `Float` otherwise -- i.e. its type can vary
  per-iteration if `start`/`stop`/`step` are floats that happen to land on
  whole numbers.
  When `start`, `stop` and `step` are all `Int`, the loop runs in exact
  `Int` arithmetic, never through a float: the variable takes `start`,
  `start + step`, ... while it is `<= stop` (positive step) or `>= stop`
  (negative step), so `for i = 9007199254740993, 9007199254740993` runs
  exactly once. If computing the next value would overflow the `Int`
  range, the loop ends after the current iteration; this is not an
  `arithmetic_overflow`.
- `while cond do ... end`: re-evaluates `cond` each iteration; ends when it
  is falsy.
- `and`/`or` are short-circuiting and return one of their two operand
  values (not necessarily a `Bool`) -- `Lua`-style: `a or b` yields `a` if
  `a` is truthy, else evaluates and yields `b`; `a and b` yields `a` if `a`
  is falsy, else evaluates and yields `b`.
- `return [expr]` exits the innermost executing Scorium function with that
  value (`Nil` if omitted, see §1 for when a value is omitted), including
  from nested control flow or a node body.
  Evaluating `return` while no Scorium function call is active MUST raise
  `scorium::eval::return_outside_function`.

## Evaluation order

Documents, node bodies, and executed control-flow bodies evaluate items in
source order. A node header is a literal string, not an expression, so it has
no evaluation effects. The node body is evaluated before its resulting node
entry is appended to the parent output.

Expression operands and function arguments evaluate left to right. The only
operator exceptions are `and` and `or`, which evaluate the right operand only
when required by their short-circuit rules. An `include` executes at its
source position before evaluation continues with the following item.

## Resource limits (sandbox knobs, evaluation-visible)

Every evaluator MUST expose all the limits below as host-settable knobs and
enforce them:

- **Loop iterations** -- total `for`/`while` iterations allowed across one
  evaluation. `scorium-rs` default: `1_000_000`. Exceeding it MUST
  raise `scorium::eval::loop_budget_exceeded`, naming the limit.
- **Evaluation/call depth** -- maximum nesting depth for `fn` calls.
  `scorium-rs` default: `256`. Exceeding it MUST raise
  `scorium::eval::call_depth_exceeded`, naming the limit.
- **Evaluation steps** -- total work allowed across one evaluation,
  including everything reached through `include`. One step is counted
  when a `for` or `while` body is about to run an iteration, and one when a
  call of a Scorium `fn`, a script function or a host function starts from
  a Scorium expression or call statement. Color method calls are not
  steps, and work inside a script entry is bounded by the script limits
  instead. A limit of `N` allows exactly `N` steps; the step that would
  be number `N + 1` MUST raise `scorium::eval::step_budget_exceeded`,
  naming the limit. Default: `10_000_000`. The step budget is what stops
  programs that stay within both the loop budget and the call depth but
  still do exponential work, such as a doubly recursive `fn`.
- **String size** -- the largest string value, in UTF-8 bytes. Every
  `Str` produced during evaluation counts: string literals, bare strings
  after interpolation, identifier fallback strings, host function results,
  and values converted from Lua. A string longer than the limit MUST raise
  `scorium::eval::string_size_exceeded`. Default: `16_777_216` (16 MiB).
- **List size** -- the most items one list value may hold (items of nested
  lists count toward their own list, not the outer one). A list with more
  items, from a literal, a host function or a value converted from Lua,
  MUST raise `scorium::eval::list_size_exceeded`. Default: `1_000_000`.
- **Script instruction count** -- work allowed per script entry (one block
  run, one script function call, or one callback call; see "Scripts"
  below). `scorium-rs` default: `50_000_000`. Exceeding it MUST raise
  `scorium::eval::script_error`. The unit of work is implementation-defined
  (§6).
- **Script memory** -- bytes the script session may hold. `scorium-rs`
  default: `64 MiB`; `0` disables the cap. Exceeding a nonzero cap MUST raise
  `scorium::eval::script_error` (§6 covers runtimes that cannot count
  allocations).

The existence and configurability of the applicable limits and their defined
diagnostics are normative. The specific default numbers are informative; an
implementation MAY ship different defaults. Conformance fixtures that depend
on a limit set it explicitly through the fixture `options` object and never
assume an implementation default.

The parser has one limit of its own, the **nesting depth**, described in
§6. Together with the function-depth limit it guarantees that no program
can exhaust the host's stack: an implementation MUST NOT crash, abort or
raise a host stack-overflow error for any program and any configured
limits. If an implementation cannot evaluate the configured function depth
on its host stack, it MUST either reject that configuration when the host
sets it or raise `scorium::eval::call_depth_exceeded` before the stack runs
out.

A native implementation embedding a runtime without these checks (e.g.
relying on the host language's own stack limit for recursion instead of
an explicit call-depth counter) is not conformant even if it happens not
to crash on the conformance fixtures, since the diagnostic on exceeding
the limit is itself part of the observable, testable contract.

### Function-depth budget boundary

The function-depth limit counts every active call that crosses into a user
function: Scorium `fn` calls, calls of script functions from Scorium
expressions or call statements, and calls of Scorium `fn` from Lua (§3,
Calling Scorium functions from Lua). One counter covers the whole chain in
both directions, so Lua -> `fn` -> script function -> `fn` -> ... is bounded
by this limit. Lua VM frames inside a script entry that do not cross the
boundary do not consume this counter; they are bounded by the script
instruction and memory limits. If a host callback starts a new Scorium
evaluation, that evaluation owns a new function-depth counter. Hosts that
permit arbitrary mutual re-entry are responsible for applying an additional
outer re-entry limit appropriate to their capability model.

## `include`

- Resolves relative to the including file's directory. Containment is
  checked against the allowed root, which stays the same for the whole
  evaluation (§6).
- Cycle detection: an include chain that would revisit a file already in
  the current inclusion stack MUST raise `scorium::eval::include_cycle`
  with the chain listed.
- Path policy (host-configurable, see §6): by default, parent-directory
  traversal (`..` components), absolute paths, and symlink escapes outside
  the allowed root are denied -- `scorium::eval::include_path_denied`.
  A host may disable `include` entirely -- `scorium::eval::includes_disabled`.
- I/O or parse failure on the included file surfaces as
  `scorium::eval::include_io` / `scorium::eval::include_parse` respectively,
  distinct from the two policy errors above.

## Scripts

`script {}` bodies are Lua, run under the Scorium Lua profile (§7) in the
sandbox defined by §6. This section specifies how scripts take part in
evaluation: what a script sees, what it can produce, and how its functions
stay reachable.

### Script session and script entries

Each evaluation owns one **script session**: one Lua state shared by every
script block in the evaluation, including blocks reached through `include`.
The session outlives the evaluation when the host keeps it for callbacks
(see "Exported callbacks").

A **script entry** is one transition from Scorium or the host into Lua:

- running a `script {}` block when evaluation reaches it;
- calling a script function from a Scorium expression or call statement;
- calling an exported callback from the host after evaluation.

Each script entry starts with a fresh instruction budget. The memory limit
applies to the session as a whole. Limit exhaustion ends the current script
entry with `scorium::eval::script_error` and MUST NOT be observable by
script code (§6).

### Block environment

Each block runs with a fresh global environment (`_ENV`), built in this
order, later steps replacing earlier names:

1. the profile allowlist (§6), with every library table (`string`, `table`,
   `math`, `utf8`, `scor`) copied for this block, so that a block that
   changes a library table (`math.abs = nil`) does not affect any other
   block;
2. `_G`, set to the environment itself;
3. host values, then `@` variables, then the lexical locals, function
   parameters and loop variables in scope at the block, innermost last,
   each converted by the bridge (below);
4. host functions, wrapped so that arguments and results cross the bridge;
5. every user function defined when the block starts: script functions
   exported by earlier blocks, and Scorium `fn` definitions, each under its
   own name (below).

Sibling leaves are **not** visible to a script. A block's assignments to
global names stay in its own environment: they never change a Scorium
variable, local or leaf. For example, after `@v = 3` and
`script { v = v + 1 }`, `$v` is still `3`.

A runtime error, a Lua syntax error, or a bridge conversion failure inside a
block ends evaluation with `scorium::eval::script_error`, carrying the
underlying message.

### Value bridge

The bridge is normative. It is the only way values cross between Scorium and
Lua, in both directions.

Scorium to Lua:

| Scorium | Lua |
|---|---|
| Int | integer |
| Float | float (including NaN and infinities) |
| Bool | boolean |
| Nil | nil |
| String | string holding the UTF-8 bytes of the text |
| Color | string, `#RRGGBB` when alpha is `FF`, otherwise `#RRGGBBAA`, uppercase hex |
| Duration | string, the canonical source spelling (`1500ms`, `1.5s`, `2m`) |
| List | a new table with the converted elements at keys `1..n` |

A Nil element of a List becomes a hole in the table, so `#` on such a table
is unspecified (§7). Each conversion builds new tables; a script that
changes a table does not change the Scorium List it came from.

Lua to Scorium:

| Lua | Scorium |
|---|---|
| nil | Nil |
| boolean | Bool |
| integer | Int |
| float | Float |
| string | String, when the bytes are valid UTF-8; otherwise `script_error` |
| a value from `scor.color` | Color |
| a value from `scor.duration` | Duration |
| table | List, when it is a sequence (below); otherwise `script_error` |
| function, userdata, thread, anything else | `script_error` |

A table converts to a List only when its keys are exactly the integers
`1..n` for some `n >= 0`, with no other keys. Elements convert recursively
using raw access (metatables are ignored). A table that contains itself,
directly or through nested tables, MUST raise `script_error`. Lua integer
arithmetic wraps (§7); a wrapped integer crosses the bridge as the Int it
is, and the bridge does not re-check overflow.

When Lua returns several values to Scorium, only the first is used, and no
value at all becomes Nil.

### Script functions

When a block finishes without error, every global it defined that holds a
Lua function becomes a **script function**, with these conditions:

- the name is a string that matches the `ident` production (§1, with
  `letter` meaning an ASCII letter) and is not a reserved word;
- the value is not the same function the environment held for that name
  when the block started (so host functions, library functions and
  functions exported by earlier blocks are not exported again unless the
  block replaced them).

Functions stored inside tables (`M.f = ...`) and `local function`s are not
exported.

Script functions and Scorium `fn` definitions share one namespace of user
functions for the whole evaluation, wherever in the document they were
defined. A later definition of a name replaces an earlier one for every
call evaluated after it, whether the earlier one was a `fn` or a script
function. User functions take priority over host functions of the same name,
as `fn` already does. A script function is not callable before the block
that defines it has run: a call before that point resolves as if the
function did not exist.

Calling a script function from a Scorium expression or call statement:

- evaluates the arguments left to right and converts them with the bridge;
- runs the function as a new script entry, counting one level of function
  call depth (§3, Function-depth budget boundary);
- converts the first return value back with the bridge (Nil if there is
  none).

Lua does not check arity: missing arguments are nil and extra ones are
ignored. A Lua error inside the call is `scorium::eval::script_error`.

Later blocks see earlier script functions as globals (block environment,
step 5).

### Calling Scorium functions from Lua

Every Scorium `fn` defined when a block starts is a global in that block's
environment under its own name, as a Lua function (step 5). Because user
functions share one namespace, a name refers to whichever user function,
`fn` or script function, holds it, and user functions replace host
functions of the same name in the environment too. A Lua call through that
global calls the user function that has the name **at the time of the
call**, so a later redefinition applies to blocks and callbacks that
started earlier. A `fn` defined after a block starts is not a global in
that block. A block that assigns its own function to the name makes a
script function that replaces the `fn` (§3, Script functions).

Calling a `fn` from Lua:

- converts each Lua argument to Scorium with the bridge; a value that does
  not convert raises a Lua error (`script_error` unless caught);
- binds the parameters as for any `fn` call: missing arguments are Nil and
  extra arguments are ignored, as in a Scorium call;
- runs the body as a normal `fn` call, counting one level of function call
  depth;
- converts the result to Lua with the bridge (Nil becomes nil, a Color or
  Duration becomes its string).

Entries the `fn` body emits go to the current emit target (see "The `scor`
emit API"), exactly as if `scor.leaf` or `scor.node` had been called at that
point in the script.

A Scorium diagnostic raised while the `fn` runs (for example `type_error`,
`division_by_zero`, `loop_budget_exceeded` or `call_depth_exceeded`) is
**terminal**: it ends the evaluation with its own code, `pcall` and
`xpcall` MUST NOT return to the script, and no further Lua code runs in the
entry, as with limit exhaustion (§6). This keeps Scorium errors and
Scorium budgets from being swallowed by script code.

A script function called from inside such a `fn` (Lua -> `fn` -> script
function) starts a nested script entry. A nested entry does not get a fresh
instruction budget: it draws on the remaining budget of the outermost
active entry, so a chain that crosses the boundary any number of times is
bounded by one instruction budget, one loop budget and one call-depth
counter.

### The `scor` emit API

Every block environment contains a `scor` table. Its functions produce
entries in source order, exactly as native items would:

- `scor.leaf(key, value)` appends a leaf entry. `key` is a string that
  matches `ident` and is not a reserved word. `value` crosses the bridge.
  A leaf emitted this way is a sibling leaf for later items in the same
  body, like a native leaf. It always emits an entry: it never reassigns a
  `local`, even one with the same name.
- `scor.node(name, header, body)` appends a node entry. `name` follows the
  same rule as a leaf key. `header` is a string (valid UTF-8) or nil.
  `body` is a function or nil. The body runs immediately, inside the same
  script entry; entries it emits become the node's children. The node is
  appended to its parent after the body returns, matching native order
  (§3, Evaluation order). A nil body gives a node with no children.
- `scor.color(text)` returns an opaque value that converts to Color.
  `text` MUST match the `color` literal production (§1), case-insensitive.
- `scor.duration(text)` returns an opaque value that converts to Duration.
  `text` MUST match the `duration` literal production (§1).

The Lua type of the values `scor.color` and `scor.duration` return is
implementation-defined; `tostring` on them gives the same text the bridge
gives a Color or Duration. Any other use of them is unspecified.

Entries go to the **current emit target**: the body that contains the item
being evaluated when the outermost script entry began, or the children of
the innermost `scor.node` body that is running. This applies the same way
when a script function emits: called at statement level or inside an
expression, it emits at that point, exactly like a `fn` whose body contains
leaves; and a `fn` called from Lua emits there too.

These calls raise a Lua error (and so `scorium::eval::script_error` unless
the script catches it) when a key or name is not a valid identifier, when a
value does not cross the bridge, when `header` or `body` has the wrong type,
when the text passed to `scor.color` or `scor.duration` is not a valid
literal, or when `scor.leaf` or `scor.node` is called while no evaluation is
running (from an exported callback).

```scor
before = 1
script {
  for i = 1, 3 do
    scor.node("server", "node-" .. i, function()
      scor.leaf("port", 8000 + i)
    end)
  end
}
after = 2
```

evaluates to `before`, three `server` nodes with headers `node-1` to
`node-3`, then `after`.

### Exported callbacks

Script functions stay alive after evaluation. A host that keeps the script
session can call them later, for example when an application event happens.
Every implementation MUST provide a host API, spelled idiomatically, with
these operations:

- **list** the names of the script functions that exist at the end of
  evaluation;
- **call** a script function by name with a list of Scorium values, returning
  one Scorium value;
- **close** the session, after which calls fail.

A callback call is a new script entry with its own instruction budget, under
the same sandbox and the session's memory limit. Arguments and the result
cross the bridge. Callbacks keep state between calls through their Lua
upvalues and their block's globals. Calling a name that is not a script
function MUST raise `scorium::eval::unknown_function`. A Lua error inside a
callback raises `scorium::eval::script_error` to the host and leaves the
session usable for later calls. `scor.leaf` and `scor.node` raise an error
inside a callback, because no evaluation is running to receive entries.
A callback may call Scorium `fn` definitions; each callback call gets its own
loop budget and call-depth counter. A `fn` that would emit an entry (a leaf,
a node, or a host call statement entry) while running under a callback
raises `scorium::eval::script_error` at that item instead, and the error is
terminal for the call. `print` keeps writing to the session's log sink.

Config entries refer to callbacks by name. A bare identifier that names a
script function is not a value binding, so identifier resolution falls back
to the literal string (§1):

```scor
script {
  function on_focus(window)
    focus_window(window)   -- a host function
  end
}

bind {
    key = SUPER+Return
    action = on_focus      # the string "on_focus"
}
```

The host reads `action` and calls `on_focus` through the session when the
key is pressed.

A session is not required to be safe for concurrent use. Whether a callback
may be called again while one is already running on the same session
(re-entry through a host function) is unspecified; hosts MUST NOT rely on it.

### Host functions and the log sink

Host functions and values registered through the shared registry (§6) MUST
be reachable identically from plain Scorium expressions and from scripts.
Inside a script, a host function receives its arguments through the bridge
and returns through it. An error reported by a host function is a Lua error
in the script.

`print(...)` converts each argument with `tostring`, joins them with a single
tab character, and delivers the result as one message to the session's
**log sink**. It never writes to the process's standard output or standard
error. The evaluation result MUST give the host the messages printed during
evaluation, in order, and the host API MUST let the host receive messages
printed during callbacks. Command-line tools write each message to standard
error as one line; a language server reports them as log messages.
