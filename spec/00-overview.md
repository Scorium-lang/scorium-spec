# 0. Overview

**Status: draft for the next language version (number not yet assigned).
The stable `0.2.1` text remains available at tag `v0.2.1`. This draft is
normative for the next version once it is released, except where a section
is explicitly marked informative or out of scope.**

## Purpose

Defines what "Scorium" means independent of any one implementation.

## Design principle

The interesting, load-bearing idea of the language -- the thing every
section below exists to serve, not just one feature among many -- is:

**readable configuration that can become programmable when needed,
without switching formats.**

A beginner writes plain, static config (nodes, leaves, typed values -- §1,
§2) and never needs to know the language has a programming model at all.
An advanced user reaches for variables, expressions, conditions, loops,
and functions (§3) directly in the same file, in the same syntax, without
migrating to a different config format or a general-purpose language to
get there. That progressive path -- declarative first, programmable on
demand, one format throughout -- is what distinguishes Scorium from both
"just a data format" (JSON/YAML/TOML) and "just an embedded scripting
language with config-shaped output."

This matters directly for how the rest of this document should be read.
Scorium has two programming surfaces, and both are part of the core
language:

- The **native evaluation model** in §3 (variables, expressions,
  conditionals, loops, user-defined `fn`) is the "becomes programmable"
  path for the config itself. It is evaluated natively by every
  implementation, in its own language, and it is not a lesser subset bolted
  on for portability.
- **`script {}` blocks** run Lua under the Scorium Lua profile (§7) in a
  sandbox (§6). Lua is where logic lives that would make the config itself
  hard to read: computing values through script functions that config
  expressions call, generating entries through the ordered `scor` emit API,
  and handling host tasks through exported callbacks the host calls after
  evaluation (§3).

The split is deliberate. The config side stays declarative and readable;
the logic side is real Lua. Every conforming implementation provides both.
Language work should keep the readable-to-programmable path first, and keep
scripts as the place for logic rather than a second way to write the same
config.

## Authority and normative scope

Sections 0-7 are the language contract for the next version. Statements
using **MUST**, **MUST NOT**, **SHOULD**, or **MAY** are normative.
Rationale, implementation examples, roadmap notes, and text explicitly
labelled informative are not normative. Section 7 defines the Scorium Lua
profile that `script {}` bodies run under; it was an informative proposal in
`0.2.1` and is normative from this version on.

No host-language implementation is the reference or authority for Scorium.
This versioned specification and its conformance fixtures define the shared
contract. A divergence is a bug in the specification, fixtures, or an
implementation that must be resolved explicitly; implementations must not
silently copy a different behavior.

## Versioning and compatibility

Language versions use Semantic Versioning independently of implementation
package versions. For example, `scorium-rs` 0.1.1 may implement language
version `0.2.1`.

Before language version 1.0, a minor version MAY make incompatible language
changes. A patch version MUST preserve valid programs and their observable
behavior, except when correcting a security flaw or an internally
contradictory rule that cannot be preserved safely. Additive clarifications
and new fixtures for already-required behavior normally use a patch version.

Changes are proposed and reviewed through GitHub issues and pull requests as
described in `CONTRIBUTING.md`. A separate RFC document format is not
required.

### Changes from `0.2.1`

This version is a minor-version change with incompatible parts:

- Lua execution of `script {}` is required of every implementation. The
  `0.2.1` allowance for an implementation without Lua (raise
  `scorium::eval::script_error` and stop) no longer gives a conformance
  claim (§3, §7).
- Script functions, the `scor` emit API, exported callbacks, the value
  bridge and the log sink are new (§3).
- The sandbox is an exact allowlist instead of an outcome-only rule, and
  limit exhaustion cannot be caught by script code (§6). Scripts that used
  `print`, `dofile`, `loadfile`, `warn`, `string.dump`, `math.random` or
  the Lua 5.3 compatibility math functions under `scorium-rs` change
  behavior.
- Script body scanning skips Lua strings, long strings and comments when
  matching braces (§1).
