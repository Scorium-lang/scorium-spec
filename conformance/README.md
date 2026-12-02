# Conformance fixtures

**Status: stable schema for language version `0.2.1`, extended by a draft
for the next language version. The `0.2.1` corpus contains 56 fixtures under
`v0.2.1/`, grounded in verified implementation behavior and the normative
decisions recorded by this specification. The draft corpus for the next
version lives under `next/` (see "Next-version corpus" below) until the
version gets its number.**

## Intent

Each native implementation runs the same fixture corpus in its own CI,
against whichever spec version it claims to support
(`conformance/v<version>/`). A fixture failure means that implementation is
not conformant at that version -- not a bug report against the spec.

Producing this JSON format is **not** something an implementation needs to
support at all; only conformance-test tooling needs to read it. A fixture
describes an input and an expected outcome -- the encoding below exists so
that description is unambiguous across languages, nothing more.

## One JSON file per fixture

Each fixture is a single self-contained `.json` file at
`conformance/<version>/<category>/<name>.json`. `<category>` matches a
spec section: `values/`, `evaluation/`, `diagnostics/`, `formatter/`,
`sandbox/`, `schema/`, and from the next version `script/` (`grammar/` reserved for future pure-parse fixtures that don't
need evaluation). There is deliberately no separate `.expect.json` /
`.diag.json` split -- one file, one fixture, is more boring and there is
less to keep in sync.

### Parser/evaluator fixtures

```json
{
  "name": "integer division returns float",
  "source": "result = 4 / 2",
  "expect": {
    "type": "entries",
    "value": [
      { "kind": "leaf", "key": "result", "value": { "type": "float", "value": "2.0" } }
    ]
  }
}
```

Or, for a fixture that needs more than one file (`include`):

```json
{
  "name": "include merges into the includer",
  "files": {
    "main.scor": "include \"theme.scor\"\ncolor_name = $accent",
    "theme.scor": "@accent = teal\n"
  },
  "entry": "main.scor",
  "expect": { "type": "entries", "value": [ /* ... */ ] }
}
```

`files`/`entry` is an addition beyond a single `source` string -- needed
because the original three-file-per-fixture idea had nowhere to put a
second `.scor` file, and `include` fixtures need at least two. A fixture
uses exactly one of `source` or `files`+`entry`, never both. A `files` key
may contain `/`-separated directories (`"sub/a.scor"`); the harness creates
them. The directory that receives the files is the include root, and nothing
else is written next to it.

### Runtime options

A parser/evaluator fixture MAY carry an `options` object that overrides only
the limits needed by that fixture:

```json
{
  "name": "loop budget is enforced",
  "source": "while true do\nend",
  "options": { "max_loop_iterations": 16 },
  "expect_error": { "code": "scorium::eval::loop_budget_exceeded" }
}
```

Recognized keys are `includes_enabled`, `allow_parent_traversal`,
`max_loop_iterations`, `max_function_call_depth`, `max_script_instructions`,
and `max_script_memory_bytes`, plus, from the next version, `host_values`
and `host_functions` (see "Script fixtures" below) and the limits
`max_eval_steps`, `max_string_bytes`, `max_list_items` and
`max_nesting_depth` (§3, §6). The include-policy keys are booleans. Limit
values are non-negative JSON integers; all except
`max_script_memory_bytes` MUST be greater than zero. An omitted key uses the
implementation's default. This keeps policy and limit fixtures fast and
deterministic without making implementation defaults part of the language
contract.

### Diagnostics fixtures

```json
{
  "name": "undefined interpolation",
  "source": "binding = $nope+Return",
  "expect_error": { "code": "scorium::eval::undefined_interpolation" }
}
```

Only `code` is asserted (§5: codes are the cross-language contract,
message text is not). `source`/`files`+`entry` work the same as above.

### Formatter fixtures

Formatter fixtures do **not** go through the tagged-value encoding at
all -- per §4's unified-output decision, this is a source-to-source
byte-identity check, not a semantic-value check:

```json
{
  "name": "float keeps its decimal point",
  "input": "x = 1.0",
  "output": "x = 1.0\n"
}
```

`output` MUST be produced byte-for-byte identically by every
implementation's `fmt`, and re-formatting `output` MUST reproduce it
exactly (idempotency, §4).

### Schema fixtures

The `schema/` category exercises the shared post-evaluation schema behavior
without defining a public schema-file language. Its `schema` object is a
fixture-adapter description limited to built-in value types, nested nodes,
required keys, unknown-name policy, duplicate policy, and an allow-list for
node headers. Each implementation translates that description into its
idiomatic schema builder API, evaluates `source`, and compares the ordered
diagnostic fields in `expect_errors`. Host-defined custom validators remain
ordinary embedding APIs and are not serialized into this test format.

### The `requires` and `excludes` escape hatches

Any fixture MAY carry `"requires": ["lua"]` (default: absent, meaning "no
implementation-capability requirement"). This allows a Lua-dependent fixture
to declare its capability without baking Section 7's unapproved level names
into the schema. Conversely, `"excludes": ["lua"]` selects the required
unsupported-capability behavior, such as the explicit `script_error` a
non-Lua implementation must raise. An implementation skips a fixture when it
lacks a required capability or has an excluded capability.

### Script fixtures (next version)

The `script/` category, and the Lua cases in `sandbox/`, use ordinary
parser/evaluator fixtures with these additions. All of them are optional
keys; a fixture that does not use them behaves exactly as above.

- `options.host_values`: an object mapping a name to a tagged value. The
  harness registers each as a host value before evaluating.
- `options.host_functions`: an array of names from this fixed catalog of
  fixture-only host functions, which the harness registers before
  evaluating:
  - `capture`: records its argument list (as converted by the bridge) and
    returns Nil.
  - `returns_null`: takes no arguments and returns the host language's
    null or absent value (`null`, `None`, `nil`, `undefined`) instead of a
    Scorium value, to test §6's rule for host functions without a result.
- `expect_captured`: an array with one entry per `capture` call, in call
  order; each entry is the array of tagged argument values. Absent means
  "not asserted".
- `expect_log`: the array of messages the evaluation delivered to the log
  sink (§3), in order, as plain strings. Absent means "not asserted"; an
  empty array asserts that nothing was printed.
- `calls`: an array of exported-callback calls the harness makes, in order,
  on the evaluation's script session after `expect` has been checked. Each
  element has `name`, `args` (an array of tagged values), and either
  `expect` (a tagged value) or `expect_error` (`{"code": ...}`).

A harness MUST also check that evaluating a script fixture writes nothing
to the process's standard output.

## Tagged value encoding

Every semantic value (a `Value` per §2 -- not an evaluated document, see
"Entries" below) is `{"type": "<tag>", "value": <encoded>}`:

| tag | value encoding |
|---|---|
| `int` | decimal string, e.g. `"9223372036854775807"`, `"-42"` |
| `float` | decimal/scientific string, or one of the fixed tokens `"nan"`, `"inf"`, `"-inf"` |
| `bool` | JSON `true`/`false` |
| `nil` | no `value` field at all -- just `{"type": "nil"}` |
| `string` | JSON string |
| `color` | `"#RRGGBBAA"`, **always 8 hex digits** (alpha always explicit, even if the source spelled a 6-digit literal with an implied opaque alpha) |
| `duration` | source-style amount+unit string, e.g. `"600ms"`, `"1.5s"`, `"2m"` |
| `list` | `{"type": "list", "value": [<value>, ...]}` |

Naming note: tags use Scorium's own vocabulary (`list`, `nil`), not
JSON's (`array`, `null`) -- this schema describes Scorium values, and using
JSON's own type names for them would blur that distinction. There is
deliberately **no** `object`/map tag: Scorium has no map/object value
type (§2's eight-value list has no such member) -- see "Entries" below for
why a whole evaluated document is not a `Value` at all and must not be
squeezed into one.

**Int and Float are both strings, not JSON numbers** -- this is the same
reasoning as §2's exact-representation requirement: a JSON number is a
`double` in every common JSON library, which cannot exactly carry the
full `Int` range and reintroduces exactly the precision-loss bugs §2
spends a whole section forbidding. Decoding a fixture is expected to
parse these strings with each implementation's own exact `Int`/`Float`
parsing (whatever satisfies §2's exact-representation contract), not a
generic JSON-number decode.

**Value comparison is semantic, not textual -- and it is fixture-assertion
equality, not §2's runtime `==`.** A test harness decodes `expect` into
the implementation's native value representation and structurally
compares it against the actual evaluation result. This is *not* the same
relation as §2's `==` operator: §2 deliberately defines `NaN` as unequal
to everything, including itself (matching Lua/IEEE-754), because that's
the right behavior for a Scorium program comparing two runtime values.
But a fixture asserting "evaluating this produced `NaN`" needs "did I get
the value I expected" -- under which a `NaN` expectation MUST match a
`NaN` result. A harness that reused `==` verbatim for fixture assertions
could never write a passing `NaN`-producing fixture at all. So: ordinary
values compare equal exactly when §2's `==` says so; `NaN`-to-`NaN` is the
one deliberate exception, always a match for fixture purposes.

This is also why ordinary floats need no special canonical form (`"2"`,
`"2.0"`, and `"2.0e0"` are all fine spellings of the same value) -- except
the three special tokens `"nan"`, `"inf"`, `"-inf"`, fixed and
case-sensitive precisely because native float parsers disagree on this
spelling (JavaScript's `parseFloat` accepts `"Infinity"` but not `"inf"`,
for example) -- a harness or adapter MUST special-case exactly these three
tokens rather than hand them to a generic string-to-float parser.

## Entries: the shape of a whole evaluated document

An evaluated Scorium document is **not** a `Value` -- it's an ordered
sequence of entries (leaves, nodes, includes; see `scorium-rs`'s own
three-tier `ast::Item` / `Value` / `Entry` distinction, documented in its
`entry.rs`). Squeezing it into a JSON object (`{"host": ..., "port":
...}`) is tempting for the common case but silently loses two things
Scorium actually allows: **the same node name appearing more than once**
(a JSON object can't have two `"server"` keys), and **node headers**
(`output eDP-1 { ... }`) have nowhere to live in a plain map. The `for`
and `while` fixtures in this batch (`evaluation/for-loop-*.json`,
`evaluation/while-loop-*.json`) exist specifically to prove this isn't
hypothetical -- they each produce three same-named sibling nodes.

So a whole-document (or whole-node-body) result is its own tagged form,
`entries`, an **ordered array**, not a map:

```json
{
  "type": "entries",
  "value": [
    { "kind": "leaf", "key": "port", "value": { "type": "int", "value": "8080" } },
    {
      "kind": "node",
      "name": "server",
      "header": null,
      "children": [ /* nested entries, recursively */ ]
    },
    { "kind": "include", "path": "theme.scor" }
  ]
}
```

`header` is `null` when the node has none, otherwise the header string.

## Version 0.2.1 corpus scope

The `0.2.1` corpus covers pure-language parsing, evaluation, diagnostics,
formatting, sandbox limits, and the common schema-validation surface.
Host-integration calls and their
implementation-specific result entries are outside this corpus version, so
no `hostcall` entry encoding is defined. A future language version MAY add a
separate host-integration fixture category without changing the meaning of
the `0.2.1` fixtures.

Capability filters remain string lists rather than named conformance levels.
Section 7 is informative and cannot change how `requires` or `excludes` are
decoded.

## Next-version corpus

`next/` holds the draft corpus for the next language version:

- every `0.2.1` fixture whose behavior is unchanged, copied as is, except
  that `evaluation/script-lua-capability.json` no longer carries
  `requires: ["lua"]` and `diagnostics/script-without-lua.json` is dropped,
  because Lua execution is required (§7);
- new `script/` fixtures for the Lua profile, the value bridge, script
  functions, Scorium `fn` calls from Lua, the `scor` emit API, callbacks, host functions and the log
  sink;
- new `sandbox/lua-*.json` fixtures for the allowlist and terminal limits;
- a new `formatter/script-body-with-braces.json` fixture for §1's body
  scanning.
- new core-language fixtures for word lexing and integer range, non-associative
  comparisons, postfix chains, one item per line, comments inside
  expressions, reassignment boundaries, bare `return`, exact integer `for`
  loops, dashed interpolation names, string order, include containment,
  host functions without a result, the evaluation step, string, list and
  nesting limits, and formatter output (§1-§6). `next/PENDING.md` lists
  which of them each port does not pass yet.

No fixture in `next/` uses `lua` as a capability.

### What was executed

Every Lua expectation that only needs Lua 5.4 itself was run with
`scorium-rs`'s conformance harness against PUC-Rio Lua 5.4.7 (mlua 0.10.5),
by placing the fixtures in a scratch corpus. These pass on today's
`scorium-rs`:

`script/profile-integer-division`, `profile-integer-wraps`,
`profile-float-tostring`, `profile-number-coercion`,
`profile-string-bytes`, `profile-string-format`,
`body-scanning-skips-lua-strings-and-comments`, `error-is-script-error`,
`syntax-error-is-script-error`, `environment-isolated-per-block`,
`assignments-not-written-back`, `bridge-scalars-into-lua`,
`bridge-color-duration-into-lua`, `bridge-list-into-lua`,
`bridge-locals-params-loop-vars`, `bridge-sibling-leaves-not-visible`,
`sandbox/lua-instruction-budget`, `sandbox/lua-memory-limit`.

The others need behavior no implementation has yet (the `scor` API, script
functions, callbacks, the log sink, the fixture host catalog, the `utf8`
library, the exact allowlist, terminal limits). Their expectations follow
§3, §6 and §7 and Lua 5.4 semantics, but have not been executed. Several
intentionally fail on today's `scorium-rs` (for example
`sandbox/lua-allowlist-globals`, because it still exposes `loadfile` and
`print`; and `sandbox/lua-budget-not-catchable`, which runs without end
there).
