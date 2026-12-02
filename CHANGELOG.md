# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This records language-version history, distinct from any implementation's
own package-version changelog.

## [Unreleased]

- Drafted the next language version (number not yet assigned) on the
  `lua-profile` branch: Lua `script {}` execution is required of every
  implementation under the new Scorium Lua profile 1 (§7); scripts gain
  script functions callable from expressions, the ordered `scor` emit API,
  exported callbacks and a log sink for `print` (§3); the Lua sandbox
  becomes an exact allowlist with limits that `pcall` cannot catch (§6);
  script body scanning skips Lua strings and comments (§1). Added a draft
  corpus under `conformance/next/`.
- Drafted core-language decisions for the next version on the `core-fixes`
  branch: one word-lexing rule with `scorium::lex::integer_out_of_range`,
  reassignment boundaries, non-associative comparisons, evaluation step,
  string, list and nesting limits, fail-closed include containment, and
  formatter rules. Added fixtures under `conformance/next/` and
  `conformance/next/PENDING.md`.

- Added tooling contract v1 for CLI exit status, machine diagnostics, and the
  portable syntax-tree encoding.
- Replaced the feature-count roadmap with six delivered user workflows and
  evidence gates for future work.

## [0.2.1] - 2026-08-31

Behavior-preserving portability release. Expanded the conformance corpus to
cover previously unexercised diagnostics, include policy, explicit Lua and
non-Lua capability paths, and the shared schema-validation surface. Added
capability exclusions and deterministic schema diagnostic ordering. No valid
`0.2.0` program changes meaning in `0.2.1`.

## [0.2.0] - 2026-08-30

First stable language specification. Sections `00`-`06` are normative for
Scorium `0.2.0`; Section `07` remains an informative, unapproved proposal.

Highlights: `%` is defined by a Euclidean-remainder formula independent of
any host language's native operator; `Int`/`Float` comparison and equality
are exact; every implementation represents the complete signed 64-bit `Int`
domain; canonical formatter output is byte-identical across implementations;
and include containment is enforced on canonical, symlink-resolved paths.

The stable contract also defines duration equality and rejects duration
arithmetic/ordering, fixes item and expression evaluation order, rejects
`return` outside a function, makes formatter and Lua-execution capabilities
explicit, defines the Lua sandbox outcome independently of VM module names,
and scopes function-depth counters to one Scorium evaluation.

Added the conformance fixture encoding: tagged semantic values, a dedicated
`entries` shape for whole-document evaluation results, source-to-source byte
fixtures for the formatter, capability requirements, and deterministic
per-fixture runtime-limit options. The versioned corpus contains 34 fixtures
across values, evaluation, diagnostics, formatting, and sandbox behavior.

Prepared the specification as a standalone public repository with shared
project terms, contribution and security guidance, GitHub templates, and
automated validation of version references, fixtures, and documentation
links.

## 0.1.0-draft -- unreleased

Initial skeleton. No normative content yet: section stubs only, seeded from
the current `scorium-rs` documentation (`docs/GRAMMAR.md`,
`docs/LANGUAGE.md`, `docs/DIAGNOSTICS.md`, `docs/ROADMAP.md`) as informative
source material, not as authoritative text.

[0.2.0]: https://github.com/Scorium-lang/scorium-spec/releases/tag/v0.2.0
[0.2.1]: https://github.com/Scorium-lang/scorium-spec/releases/tag/v0.2.1
