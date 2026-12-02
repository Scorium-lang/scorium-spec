# 6. Sandbox and security rules

**Status: draft for the next language version; the `0.2.1` text is at tag
`v0.2.1`. Derived from `crates/scorium-lua/src/runtime.rs` and the Lua
runtime research in `docs/research/lua-runtimes-2026-12.md`.**

## Resource limits

Every implementation MUST expose and enforce all of these limits as
host-configurable knobs. Names below are concepts, not required API
identifier spellings:

| limit | `scorium-rs` default | enforcement |
|---|---|---|
| loop budget (total `for`/`while` iterations per evaluation) | 1,000,000 | `scorium::eval::loop_budget_exceeded` |
| function call depth (`fn` nesting) | 256 | `scorium::eval::call_depth_exceeded` |
| evaluation steps (loop iterations plus function calls per evaluation, §3) | 10,000,000 | `scorium::eval::step_budget_exceeded` |
| string size (UTF-8 bytes of one string value, §3) | 16 MiB | `scorium::eval::string_size_exceeded` |
| list size (items in one list value, §3) | 1,000,000 | `scorium::eval::list_size_exceeded` |
| nesting depth (syntax nesting while parsing, below) | 256 | `scorium::parse::nesting_too_deep` |
| script instruction budget (work per script entry, §3) | 50,000,000 | the script entry aborts; surfaces as `scorium::eval::script_error` |
| script memory limit (bytes the script session may hold; `0` disables it) | 64 MiB | the script entry aborts; surfaces as `scorium::eval::script_error` |

The step, string, list and nesting limits are new in this version and no
implementation ships them yet; their defaults are the recommended values.
The others are `scorium-rs`'s current default values, listed here as
reasonable starting points, not as fixed normative numbers -- see §3 for
the full statement of what's normative (the limit's existence,
configurability, and error path) versus what's an implementation choice
(the default value). A future named **compatibility profile** could pin
these defaults for cross-implementation comparison, but no such profile
is defined in this version.

### Nesting depth

The parser counts how deeply constructs are nested and MUST raise
`scorium::parse::nesting_too_deep` instead of exhausting the host stack.
Each of these opens one level while its contents are parsed:

- a node body, a function body, and each `if`, `elseif`, `else`, `for` or
  `while` body;
- a list literal, a call's argument list, and a parenthesized expression;
- the operand of a unary operator, so `- - - x` is three levels;
- the operands of a binary operator, so `1 + 2 + 3` is two levels.

The top level of a document is depth `0`, and an included file starts again
at `0`. With a limit of `N`, a construct that would open level `N + 1` raises
the error: with `N = 8`, eight nested parentheses parse and nine do not.
The body of a `script {}` block is not counted; Lua's own nesting limits
apply to it and surface as `scorium::eval::script_error`.

## Lua sandbox

The sandbox is an **allowlist**. A script environment (§3, Block
environment) MUST contain exactly the names below from the Lua standard
library, plus `scor`, the converted Scorium values and the host functions
§3 adds. Every other standard-library global, library table and library
function MUST be absent (nil), including through any indirect route such as
the string metatable.

| name | allowed members |
|---|---|
| base functions | `assert`, `error`, `ipairs`, `next`, `pairs`, `pcall`, `rawequal`, `rawget`, `rawlen`, `rawset`, `select`, `setmetatable`, `tonumber`, `tostring`, `type`, `xpcall`, `print` (log sink, §3), `_G`, `_VERSION` |
| `string` | `byte`, `char`, `find`, `format`, `gmatch`, `gsub`, `len`, `lower`, `match`, `rep`, `reverse`, `sub`, `upper` |
| `table` | `concat`, `insert`, `move`, `pack`, `remove`, `sort`, `unpack` |
| `math` | `abs`, `acos`, `asin`, `atan`, `ceil`, `cos`, `exp`, `floor`, `fmod`, `huge`, `log`, `max`, `maxinteger`, `min`, `mininteger`, `modf`, `pi`, `sin`, `sqrt`, `tan`, `tointeger`, `type`, `ult` |
| `utf8` | `char`, `charpattern`, `codepoint`, `codes`, `len`, `offset` |

Explicitly absent, among others: `load`, `loadfile`, `dofile`, `require`,
`collectgarbage`, `getmetatable`, `warn`, `coroutine`, `io`, `os`,
`package`, `debug`, `string.dump`, `string.pack`, `string.packsize`,
`string.unpack`, `math.random`, `math.randomseed`, and the Lua 5.3
compatibility math functions (`math.atan2`, `math.cosh`, `math.sinh`,
`math.tanh`, `math.pow`, `math.frexp`, `math.ldexp`, `math.log10`).

`_VERSION` is implementation-defined text; scripts MUST NOT branch on it.

Method calls on strings (`("x"):upper()`) MUST resolve to the same
restricted `string` library. `("x").dump` is nil.

The security outcome that the allowlist guarantees is normative too: a
script MUST NOT gain filesystem, process, network, environment, clock,
randomness, native-module loading, bytecode loading, or debug-introspection
capability, and MUST NOT write to the host process's standard output or
standard error, except through a host function deliberately registered for
that purpose.

### Limit exhaustion is terminal

When a script entry exhausts its instruction budget or the session's memory
limit, the entry MUST end with `scorium::eval::script_error`. No Lua code
may run after that point within the entry: `pcall` and `xpcall` MUST NOT
return to the script, and no message handler, `__close` or `__gc`
metamethod may run script code. A runtime whose own errors are catchable
by `pcall` MUST add whatever mechanism it needs (for example a latched
"exhausted" flag re-raised by wrapped `pcall`/`xpcall`) to meet this rule.

```lua
-- With a small instruction budget this MUST end in script_error.
while true do
  pcall(function() while true do end end)
end
```

### Instruction budget

The unit of work is implementation-defined (Lua VM instructions, engine
ticks, or bytecode dispatches) and may be checked at a coarse interval. The
budget MUST also bound work done inside library functions, so that no
single library call (for example pattern matching with `string.find`, or
`string.rep`) can run without limit. A runtime MAY meet this by charging
library work to the budget or by capping the sizes such calls accept.
Fixtures only test budgets far from a script's real cost (an endless loop
against a small budget, or a trivial script against the default), so
different units do not change conformance results.

### Memory limit

The memory limit MUST be enforced by every implementation. A runtime that
can account the bytes its Lua state allocates MUST enforce the limit on
that count. A runtime that cannot (for example one whose tables live on a
garbage-collected host heap) MUST instead enforce size caps that bound
memory growth:

- no single string created by script code may be longer than the memory
  limit in bytes;
- the total number of table slots created by script code in the session
  may not exceed the memory limit divided by 16.

Either way, exceeding the limit is terminal for the entry as stated above.
What exactly is counted, and where the cut-off falls, is implementation-
defined; fixtures only test gross overruns.

### No hidden state across sessions

Two evaluations never share a script session. Within a session, blocks
share only what §3 specifies (exported script functions and the Lua state
those functions close over).

## Host function/value registry

A single registry mechanism registers host functions and values. They are
reachable from plain Scorium expressions (`f(a, b)`, bare identifier
reference) and from `script {}` bodies -- "one registry, multiple surfaces."
A host function registered once MUST be callable from both surfaces without
separate registration.

A host function returns a Scorium value. When it returns no value at all
(the host language's `null`, `None`, `nil`, `undefined` or equivalent)
instead of the Nil value, the call MUST raise `scorium::eval::type_error`
when it was made from a Scorium expression or call statement; inside a
script it is a Lua error, so the entry fails with
`scorium::eval::script_error` unless the script catches it. A host that
means Nil returns the Nil value explicitly. An implementation MUST NOT pass
the host language's null on as a value.

## `include` path policy

Default policy (`IncludePolicy` in `scorium-rs`):

- `include` is enabled by default; a host MAY disable it entirely
  (`scorium::eval::includes_disabled`).
- Parent-directory traversal (`..` path components) is **rejected** by
  default; a host MAY opt in to allowing it.
- Absolute paths and symlink escapes outside the allowed root are rejected
  regardless of the traversal setting -- these are not covered by the
  `allow_parent_traversal` opt-in and MUST remain denied by default in
  every implementation.
- Cycle detection is independent of path policy and always active (§3).

**Containment is normative, and MUST be enforced on the canonical
(resolved) path, never the textual path.** This is not an implementation
detail left to each host -- it is a security property every conforming
implementation MUST provide identically.

The **allowed root** is the directory of the entry document, or an include
root the host configures. It is fixed for the whole evaluation: an included
file resolves its own include paths relative to its own directory (§3), but
containment is always checked against the same root.

1. An absolute include path MUST be denied, whatever the traversal setting.
2. A path with a textual `..` component MUST be denied unless the host has
   opted into `allow_parent_traversal` (cheap, pre-filesystem check).
3. Independently, and whatever the traversal setting -- because a purely
   relative, `..`-free path can still escape through a symlink --
   canonicalize both the allowed root and the resolved target path
   (resolving all symlinks, including a chain of them), then require the
   canonical target to be contained within the canonical root. A target
   that escapes the root through *any* number of intermediate symlinks or
   `..` components MUST be denied. With `allow_parent_traversal`, `..` can
   move between directories inside the root (`sub/a.scor` including
   `../theme.scor`), never out of it.

Details of step 3:

- An empty or relative root (the directory of `main.scor` named on a
  command line is `""`) MUST be made absolute against the current
  directory before it is canonicalized.
- If the target does not exist, containment is checked on its nearest
  existing ancestor directory instead. If that is inside the root, the
  include goes on and fails with `scorium::eval::include_io`; if it is
  outside, the include is denied.
- If the root or the path being checked cannot be canonicalized for any
  other reason, the include MUST be denied (fail closed).
- Containment compares whole path components: `/srv/app2` is not inside
  `/srv/app`. A root of `/` contains every path.

Concretely: given a root at `root/` containing `root/config.sc`, an
`include "../secret.sc"` MUST be denied after canonicalization -- and so
MUST an `include "safe.sc"` where `root/safe.sc` is itself a symlink
resolving outside `root/`, even though its literal path contains no `..`
and is not absolute. Implementations MUST NOT rely on textual path
inspection alone; symlink-based containment bypass is exactly the failure
mode canonicalization exists to close. `scorium-rs`'s `exec_include`
(`crates/scorium-lua/src/eval.rs`) implements the two checks for the
default policy, but skips both the absolute-path and the canonical check
when `allow_parent_traversal` is on; this section, not that code, is the
reference.

## Installations without the Lua runtime

An installation that lacks its Lua runtime (for example a base package used
without its Lua add-on, §7) has no Lua sandbox surface but still owns every
other rule in this section, and MUST raise `scorium::eval::script_error`
when evaluation reaches a `script {}` block. Such an installation does not
satisfy a conformance claim for this version on its own.
