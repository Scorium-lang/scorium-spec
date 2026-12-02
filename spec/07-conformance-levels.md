# 7. Scorium Lua profile and conformance

**Status: draft for the next language version; normative once released.
In `0.2.1` this section was an informative proposal for optional "Core" and
"Full" conformance levels (see tag `v0.2.1`). That proposal is withdrawn:
Lua execution is part of every conformance claim.**

## One conformance level

An implementation conforms to a language version when it passes that
version's whole conformance corpus, including the script and Lua sandbox
fixtures. There is no Lua-free conformance level. The `requires` and
`excludes` capability filters remain in the fixture format (see
`conformance/README.md`), but no fixture in this version's corpus uses
`lua` as a capability, because every implementation has it.

## Scorium Lua profile 1

`script {}` bodies are written in **Scorium Lua profile 1**: the Lua 5.4
language as specified by the Lua 5.4 reference manual (PUC-Rio Lua 5.4.x is
the reference implementation), restricted so that a conforming Lua 5.3
engine also runs it with the same results. Scripts MUST stay inside the
profile to be portable; behavior outside it is unspecified.

### Language

- Lua 5.4 syntax and semantics, with integer and float number subtypes,
  64-bit two's-complement integers that wrap on overflow
  (`math.maxinteger + 1 == math.mininteger`), IEEE 754 binary64 floats,
  integer division `//`, floor modulo `%`, and the bitwise operators.
- Not in the profile: attributes (`<const>`, `<close>`), `goto` and labels,
  `global` as a name, assignment to the control variable of a `for` loop,
  and anything else the Lua 5.4 manual lists as new in 5.4.
- The standard library is the allowlist in §6, and nothing else.
- Strings are byte strings. Text from Scorium arrives as UTF-8 bytes
  (§3); `#` and the `string` functions count bytes; `string.upper`,
  `string.lower` and the pattern classes (`%a`, `%w`, ...) follow the "C"
  locale and only treat ASCII characters as letters. Use the `utf8`
  library to work with characters.

### Number formatting

`tostring` and string concatenation of numbers MUST give the same text as
PUC-Rio Lua 5.4:

- integers print in decimal (`3`, `-42`);
- floats print with the C format `%.14g`, and when the result looks like an
  integer, `.0` is appended (`5.0`, `0.1`, `1e+15`, `9.007199254741e+15`,
  `-0.0`);
- infinities print as `inf` and `-inf`.

`string.format` MUST give PUC-Rio's results for `%d`, `%s`, `%x`, `%X`,
`%c`, `%%` and for `%f`, `%e` and `%g` with an optional width and
precision. Other conversions and flags are implementation-defined.

### Unspecified behavior

Portable scripts MUST NOT depend on these; implementations MAY differ:

- the iteration order of `pairs` and `next` (sort the keys, or use
  `ipairs` on a sequence);
- the result of `#` on a table with holes, including a table built from a
  Scorium List that contains Nil;
- the text of error messages and tracebacks, including messages caught with
  `pcall` (the diagnostic code is the contract, §5);
- the exact point at which the instruction budget or the memory limit cuts
  off a script (§6);
- `tostring` of NaN, of functions and of tables, and of the values
  `scor.color` and `scor.duration` return beyond §3's guarantee;
- `_VERSION`;
- whether a callback may be re-entered on the same session (§3).

## Implementation guidance (informative)

### Packaging

The Lua runtime SHOULD ship as an opt-in add-on to each implementation's
base package (for example a separate npm package, Go module, Maven
artifact, Python extra, or Cargo feature), so that a host can depend on the
base package alone during development without carrying a Lua engine. A
conformance claim covers the base package together with its Lua add-on.
Without the add-on, the base package raises `scorium::eval::script_error`
for script blocks (§1, §6).

### Runtime choice

Each implementation picks the most solid Lua engine for its ecosystem.
Bindings to the official C Lua (directly, as WebAssembly, through JNI, or
as a native extension) are acceptable; wrapping another Scorium
implementation is not (no FFI, WebAssembly or sidecar around `scorium-rs`).
A pure-language engine is acceptable when it meets this profile and the §6
limits. As researched in December 2026 (see
`docs/research/lua-runtimes-2026-12.md`):

| implementation | engine | notes |
|---|---|---|
| `scorium-rs` | mlua with vendored Lua 5.4 | must adopt the §6 allowlist and terminal limits |
| `scorium-js` | wasmoon (C Lua 5.4 as WebAssembly) | engine creation is asynchronous; create it before evaluating |
| `scorium-go` | arnodel/golua (pure Go) | quotas cannot be caught by `pcall`; quota support is labelled alpha upstream |
| `scorium-jvm` | luajava (JNI, C Lua 5.4) or javalua (pure Java, Lua 5.3.4) | javalua needs the §6 size-cap fallback for memory |
| `scorium-python` | lupa (`lupa.lua54`, C extension) | needs a host-installed count hook made terminal per §6 |

Engines that implement only Lua 5.1 or 5.2, or that lack 64-bit integers,
cannot meet this profile.
