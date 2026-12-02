# Lua `script {}` in every Scorium port: research report

Date: 2026-12-02. Scope: read-only research across `scorium-spec`, `scorium-rs` and the other ports, plus the upstream Lua runtimes for JS, Go, JVM and Python. Nothing in the repos was changed. Rust behaviour was checked by building `scorium-cli` into a scratch target directory outside the repo and running probe scripts. Those results are marked "verified".

## 1. What the spec says today

- `script_block ::= 'script' '{' raw_lua_text '}'`. The body goes to the Lua runtime as written, never transpiled or reformatted (§1, `spec/01-lexical-and-grammar.md`). `script` is a reserved word.
- Lua execution is an **optional capability** in 0.2.1. Without it, evaluation MUST raise `scorium::eval::script_error`, and the block may not be skipped (§1, §3, §5).
- §3 "`script {}` boundary": host functions and values in the shared registry MUST be reachable from both plain expressions and scripts. A runtime failure surfaces as `scorium::eval::script_error` carrying the underlying message. Lua's own semantics are explicitly out of scope.
- §3/§6 limits: an evaluator that executes scripts MUST expose and enforce a **script instruction budget** (Rust default 50,000,000 per block) and a **script memory limit** (Rust default 64 MiB, `0` disables it). Exceeding either raises `script_error`. The defaults are informative. The existence of each limit, its configurability and its error path are normative.
- §6 sandbox: the **outcome** is normative, not module names. A script MUST NOT gain filesystem, process, network, unrestricted environment, native-module loading or debug-introspection capability except through a host function. "Exposing only `math`, `string`, and `table` is one conforming allowlist."
- §7 (informative, unapproved): the proposed levels are "Core" (no Lua) and "Full" (Core plus an embedded Lua VM in the port's own runtime, "never a wrapper around `scorium-rs`'s Lua integration"). Packaging guidance: Lua support SHOULD be an opt-in add-on (separate package or module), not a dependency of the base package. Open questions: whether Core is enough, whether a middle level is needed, and naming.
- Fixture keys: `requires: ["lua"]` and `excludes: ["lua"]`. Option keys: `max_script_instructions` and `max_script_memory_bytes` (`conformance/README.md`).
- **Lua fixtures in `conformance/v0.2.1/`: only two.**
  - `evaluation/script-lua-capability.json` (`requires: ["lua"]`): `script {\n}\n` evaluates to `[]` entries.
  - `diagnostics/script-without-lua.json` (`excludes: ["lua"]`): the same source raises `scorium::eval::script_error`.
  - No fixture covers the sandbox, the limits, the value bridge or any Lua semantics. The fixture format also has no way to register host functions, and host functions are the only way a script's result can be observed (see 2.3).

## 2. What scorium-rs actually does

Source: `scorium-rs/crates/scorium-lua/src/{runtime.rs, eval.rs, value_bridge.rs, registry.rs}`, tests in `tests/eval.rs` and `tests/conformance.rs`.

### 2.1 Lua version and binding

- `mlua = { version = "0.10", features = ["lua54", "vendored"] }`. `Cargo.lock` pins mlua 0.10.5, mlua-sys 0.6.8 and lua-src 547.0.0, which vendors **PUC-Rio Lua 5.4.7**. `_VERSION` is `"Lua 5.4"` (verified). (mlua is now at 0.12.3 and supports `lua55`.)
- One `mlua::Lua` state per `Runtime`, created with `Lua::new_with(StdLib::MATH | StdLib::STRING | StdLib::TABLE, ...)`, which is mlua's "safe" mode.
- The vendored build also exposes the 5.3 compat math functions: `atan2 cosh sinh tanh pow frexp ldexp log10` are present in `math` (verified). They are not in the 5.4 manual.

### 2.2 Per-block environment

`exec_script` (eval.rs ~246) builds a **fresh `_ENV` table for each block**:

1. It copies every global except `_G`, `collectgarbage`, `getmetatable` and `load`. Library tables (`math`, `string`, `table`) are **shallow-copied**, so `math.abs = nil` in one block does not leak into the next (tested).
2. It sets `_G` to the new env.
3. It adds every visible Scorium value, converted to Lua: registry host values, then `@` variables, then lexical locals, loop variables and fn params (`Scope::all_visible`). Sibling leaves are **not** included.
4. It adds every registered host function: native Rust functions get wrapped, and `register_lua_function` functions are passed through.
5. It resets the instruction budget, then `lua.load(raw).set_name("script").set_environment(env).exec()`.

Globals actually visible to a script (verified by enumerating `_G`): `_G _VERSION assert dofile error ipairs loadfile math next pairs pcall print rawequal rawget rawlen rawset select setmetatable string table tonumber tostring type warn xpcall`. `coroutine`, `utf8`, `io`, `os`, `package`, `require` and `debug` are absent. `string` includes `dump`, `pack` and `unpack`. `math` includes `random` and `randomseed`.

### 2.3 What a script can see and return

- **In:** Scorium values convert as follows (`value_bridge::to_lua`): Int becomes a Lua integer, Float a Lua float, Bool a boolean, Nil nil, Str a Lua string, **Color and Duration become their canonical text** (strings), and List becomes a 1-based sequence table (recursively).
- **Out:** the script's return value is **discarded** (`exec()`), and assignments are **not written back** to Scorium scope. Verified: `@v = 3; script { v = v + 1 }; y = $v` gives `y = "3"`, and `script { return 5 }` produces no entry. A script affects the result in only two ways:
  1. calling host functions (side effects in the host), and
  2. raising an error, which becomes `script_error`.

  A script block never produces entries itself. In the generic CLI, which has no host functions, a script can only succeed (no output) or fail.
- **Lua to Scorium** (`from_lua`, used for host-function arguments and Lua host-function results): integer becomes Int, float becomes Float, boolean Bool, nil Nil, and a string becomes Str via `to_string_lossy` (invalid UTF-8 is replaced with U+FFFD). A table becomes a List of `t[1..raw_len(t)]`: the hash part is dropped, and conversion stops at the first failing `raw_get`. Functions, userdata and threads become **Nil**. Only the **first** return value of a Lua host function is used.
- If a native host function returns `Err(msg)`, the script sees a Lua runtime error.

### 2.4 Sandbox limits

- **Memory:** `lua.set_memory_limit(max_lua_memory_bytes)`, default 64 MiB, `0` means unlimited. It is enforced by mlua's allocator for the **whole state across the evaluation**, not per block. An allocation failure is a Lua "not enough memory" error, and `pcall` can catch it (standard Lua; verified, harmless since the allocation did not happen). Tested in `lua_memory_limit_prevents_unbounded_allocation`.
- **Instructions:** a count hook every 1,000 VM instructions decrements a budget, reset per block. When 1,000 or fewer remain, it returns `RuntimeError("script exceeded its instruction budget (sandbox execution limit)")`.
- **Time:** there is no wall-clock limit and no cancellation API. A blocking host function blocks forever.
- **Call depth:** Lua frames do not count toward Scorium's `max_function_call_depth` (§3). Lua's own C stack limit applies.

### 2.5 Error codes

Every failure in this path maps to `EvalErrorKind::ScriptError` → `scorium::eval::script_error`, with the mlua message ("runtime error: [string "script"]:2: ..." plus a traceback). This covers environment construction, conversion, syntax errors, runtime errors, limits and host-function `Err`. A Lua host function called from a plain expression also maps failures to `script_error`, while a native host function error maps to `type_error`.

### 2.6 Rust defects found (verified)

These matter for the spec because other ports would copy the Rust behaviour.

1. **Filesystem read through `loadfile`/`dofile`.** mlua always opens the base library and does not remove `dofile` or `loadfile`. `script { local f, e = loadfile("/etc/hosts"); error(tostring(e)) }` fails with `/etc/hosts:2: unexpected symbol near '#'`, which proves the file was opened and read and its content leaked into the message. `dofile(path)` would run any Lua file on disk, and the loaded chunk gets the real global table (with `load`, `collectgarbage` and `getmetatable`), not the per-block env. `loadfile` uses mode `"bt"`, so a binary chunk on disk would load, and Lua binary chunks are not memory-safe. This violates §6 ("MUST NOT gain filesystem ... capability").
2. **The instruction budget can be bypassed with `pcall`.** The hook raises an ordinary Lua error. `while true do pcall(function() while true do end end) end` keeps running: a probe counted 120,000 inner loops (well over 100M instructions) against the default 50M budget, then stopped only because the script chose to call `error`. Without that, it runs forever (killed by `timeout` after 20 s). This violates §3 ("Exceeding it MUST raise `script_error`").
3. **`print` and `warn` write to the host process's stdout/stderr** (verified for `print`). The spec does not mention this side channel.
4. **`math.random` is unseeded per state** and Lua 5.4 seeds it randomly, so scripts are not deterministic.
5. **`pairs()` order over string keys changes between runs of the same binary** (5 runs gave 5 different orders), because 5.4 randomizes the string hash seed per state. This one is expected Lua behaviour, not a bug, but it shows that even Rust is not deterministic.

## 3. Candidate runtimes per port

Platform targets from the repos: scorium-js Node >= 22 with a **synchronous** `evaluate()` and Int as `bigint`; scorium-go `go 1.27`; scorium-jvm Java 21 toolchain; scorium-python `requires-python >= 3.12` with zero dependencies. Activity data comes from the GitHub API, npm, PyPI and crates.io on 2026-12-02.

### 3.1 JavaScript / TypeScript

| Runtime | Lua | Kind | Licence | Status | Sandbox fit |
|---|---|---|---|---|---|
| **wasmoon** ([repo](https://github.com/ceifa/wasmoon)) | 5.4 (git submodule `lua/lua` @ `be908a7`, 2022-11-08, `LUA_VERSION_RELEASE "5"`; a dev snapshot, not a tagged 5.4.x) | Official C Lua compiled to WASM with emscripten | MIT | npm 1.16.0 (2023-12-08) stable, `2.0.0-next.0` prerelease (2026-04-25); last commit on main 2025-01-18 | `openStandardLibs: false`, then register libs yourself; **memory cap** via `createEngine({traceAllocations: true})` + `global.setMemoryMax(n)` (custom allocator refuses growth past max, `src/global.ts`); raw `lua_sethook` is bound (`src/thread.ts` uses `LuaEventMasks.Count` for its timeout), so a count hook is possible; timeouts per run (`LuaTimeoutError`); `runSync` exists, but engine creation is async (WASM load); integers pushed as `BigInt` (64-bit) |
| **fengari** ([repo](https://github.com/fengari-lua/fengari)) | 5.3 | Pure JS port of C Lua | MIT | v0.1.5 (2025-12-26) after a 7-year gap; maintenance-only | `lua_sethook` with count mask implemented (`src/ldebug.js`, `src/lvm.js`); **no memory limit** (uses the JS GC; `collectgarbage`, `__gc` and weak tables are missing); **integers are 32-bit** (`LUA_MAXINTEGER = 2147483647` in `src/luaconf.js`); float `tostring` uses `String(Number(n.toPrecision(14)))`, not C `%.14g` |
| lua-in-js ([npm](https://www.npmjs.com/package/lua-in-js)) | 5.3-ish transpiler | Pure JS | MIT | 2.2.5 | No VM-level limits; a transpiler, not a VM |
| @vitruvius-labs/lua-engine ([repo](https://github.com/VitruviusLabs/lua-engine)) | claims 5.4 | Pure TS | BSD-2 | 0.1.8, created 2026-01, 0 stars | Unproven; README is mostly a copy of the Lua manual |

Notes:
- fengari's 32-bit integers are disqualifying for Scorium. An Int above 2^31 crossing into Lua becomes a float or wraps at 32 bits, so `2147483647 + 1` differs from Rust. Its float formatting differs from C: `1e15` prints as `1000000000000000` in JS (checked in Node) where C prints `1e+15`.
- wasmoon is C Lua, so its semantics match Rust's closely: the same lexer, `string.format`, `%.14g` and integer rules. It is WASM, but of C, not Rust, so it does not break the "no Rust" house rule. Whether it counts as "native" is an owner decision (section 6).

### 3.2 Go

| Runtime | Lua | Kind | Licence | Status | Sandbox fit |
|---|---|---|---|---|---|
| **arnodel/golua** ([repo](https://github.com/arnodel/golua), [quotas.md](https://github.com/arnodel/golua/blob/master/quotas.md), [CONFORMANCE.md](https://github.com/arnodel/golua/blob/master/CONFORMANCE.md)) | `master` = **5.5** (v0.2.0 to v0.4.1, last 2026-11-05); `lua5.4` branch = 5.4 (tags v0.1.x, branch last commit 2025-11-19) | Pure Go, no deps (`go 1.25`) | Apache-2.0 | Active (commits 2026-11-24), single maintainer, 168 stars | Built for this: `RuntimeContextDef{HardLimits: RuntimeResources{Cpu, Memory, Millis}, RequiredFlags: ComplyIoSafe\|ComplyMemSafe\|ComplyCpuSafe\|ComplyTimeSafe, FSAccess}`; limits exceeded = Go panic `QuotaExceededError`, recovered by `CallContext`, **not catchable by Lua `pcall`**; libraries loaded one by one (`base.Load(r)` etc.); "alpha" label on the safe-execution feature; memory counting is approximate and mostly only goes up ("as if GC was mostly turned off"); CPU is counted in "ticks", not Lua instructions; passes an adapted official test suite |
| yuin/gopher-lua ([repo](https://github.com/yuin/gopher-lua)) | 5.1 + `goto` | Pure Go | MIT | v1.1.2 (2026-04-01), 7k stars, very widely used | `SkipOpenLibs` + selective `OpenBase/OpenTable/...`; `L.SetContext(ctx)` gives cancellation or deadlines (with a measured ~40% slowdown); `CallStackSize`, `RegistryMaxSize`; **no instruction count limit, no memory limit, debug hooks unsupported**; **numbers are float64 only** (no integer subtype) |
| Shopify/go-lua ([repo](https://github.com/Shopify/go-lua)) | 5.2 | Pure Go | MIT | Commits 2026-10 (security hardening), no releases | Debug hooks exist (count hooks possible); README warns `debug` is unsafe; **Lua patterns ("regular expressions"), coroutines and `string.dump` not implemented**; no memory limit |
| milochristiansen/lua | 5.3 | Pure Go | Zlib | Last release 2019 | Unmaintained |
| Azure/golua | 5.3 | Pure Go | MIT | Archived 2020 | Dead |
| aarzilli/golua | any C Lua | cgo binding | MIT | Active | Native C via cgo; breaks pure-Go cross-compilation |

### 3.3 JVM (Java engine, Kotlin-friendly API)

| Runtime | Lua | Kind | Licence | Status | Sandbox fit |
|---|---|---|---|---|---|
| **javalua** ([repo](https://github.com/esrrhs/javalua), [EMBEDDING_CONTROLS.md](https://github.com/esrrhs/javalua/blob/master/tools/EMBEDDING_CONTROLS.md)) | **5.3.4** (README; the repo description says 5.4) | Pure Java 21 port of the C sources; optional JNI `luashim` only for C modules | MIT | Maven `com.github.esrrhs:javalua:1.0.0`; very young in practice (100 commits since 2026-10-21, last 2026-12-02), 56 stars, single maintainer, no GitHub releases | `LuaLibs.newRestricted(EnumSet.of(TABLE, STRING, MATH, ...))` builds a fresh state with a minimal base that **never registers `load`, `loadfile`, `dofile`, `print`, `collectgarbage`**; `ExecutionControl.reset(instructions, timeout)` gives a deterministic opcode-dispatch budget, a wall-clock deadline and `cancel()` from another thread; aborts throw `ExecutionAbortedError extends Error`, which **passes through `pcall`**; **no memory limit** (JVM GC); its own doc says "not a secure hostile-code sandbox"; port of the C code, so number formatting and patterns follow C 5.3.4 |
| LuaJ ([repo](https://github.com/luaj/luaj)) | 5.2 | Pure Java | MIT | Maven Central 3.0.1 (2015-04-30), GitHub tag 3.0.2 (2019), last push 2023 | Documented sandbox sample (`SampleSandboxed.java`: limits libs, "limits bytecodes per script" via a debug-hook thread, read-only shared tables); **no memory limit**; 5.2 has no integer subtype; shared string metatable must be isolated |
| Cobalt ([repo](https://github.com/cc-tweaked/Cobalt)) | 5.2 + backports | Pure Java, LuaJ fork | LuaJ-derived | GitHub repo **archived**, moved to Codeberg; README: "Using: Don't. No seriously, don't." | Has VM interrupts (used by CC: Tweaked) but no API stability |
| Rembulan / Luna ([mjanicek/rembulan](https://github.com/mjanicek/rembulan), [kroepke/luna](https://github.com/kroepke/luna)) | 5.3 | Pure Java (compiles to bytecode) | Apache-2.0 | Dead (2017 to 2020) | Had CPU accounting; unmaintained |
| luajava ([repo](https://github.com/gudzpoz/luajava)) | Real C Lua 5.1.5 / 5.2.4 / 5.3.6 / **5.4.8** / 5.5.1, LuaJIT, or a LuaJ fork | JNI binding with per-platform natives (Win/Linux/macOS/Android) | MIT | v4.1.0 (2026-01-03) | Exact PUC semantics; raw `lua_sethook` appears in the natives, but I found no documented memory-limit or Java-side count-hook API (not verified) |

### 3.4 Python

| Runtime | Lua | Kind | Licence | Status | Sandbox fit |
|---|---|---|---|---|---|
| **lupa** ([repo](https://github.com/scoder/lupa), [CHANGES](https://github.com/scoder/lupa/blob/master/CHANGES.rst)) | Bundles official C **Lua 5.1, 5.2, 5.3, 5.4, 5.5** and LuaJIT; pick with `import lupa.lua54` | Cython extension, binary wheels (abi3 for some platforms) | MIT-style | 2.8 (2026-04-15), 2.9 in development, active | `LuaRuntime(max_memory=...)` / `set_max_memory()` raises `LuaMemoryError` (since 2.0); `register_eval=False`, `register_builtins=False`, `attribute_filter` to block the `python` bridge; Lua ints map to Python ints (5.3+); releases the GIL; **no built-in instruction limit**: the host must install a count hook (`debug.sethook`) before removing `debug` from the script env, which has the same `pcall` problem as Rust |
| mehtap ([docs](https://mehtap.readthedocs.io/en/latest/), [PyPI](https://pypi.org/project/mehtap/)) | 5.4 | Pure Python | MIT | 0.2.0 (2025-05-26), "early alpha", 2 stars | No sandbox features documented; "it is ***SLOW***"; `table.sort` is a bubble sort |
| abstra-lua ([repo](https://github.com/abstra-app/abstra-lua-python)) | 5.5 | Pure Python | MIT (PyPI) | 0.0.1 (2026-02-09), 5 commits, untouched since | Sandboxed by default (no `io`, `load`, `dofile`, `require`, `debug`), `max_instructions`, `max_call_depth`, 10 MB concat limit, no general memory cap; too immature |
| MoonPie ([repo](https://github.com/rhulha/MoonPie)) | subset | Pure Python | MIT | 0.2.0 (2026-11-24) | Described as educational |

## 4. Where the same `script {}` gives different results across ports

What scripts can observe is narrow today: host-function arguments, error versus success, and the error message. Every item below changes one of those three.

### 4.1 The spec can pin these (Portable Lua profile)

| Gap | Example | Spec fix |
|---|---|---|
| Lua version syntax | `7 // 2`, `a & b` and `<const>` fail to parse on 5.1/5.2 (gopher-lua, LuaJ, go-lua); `<const>`/`<close>` fail on 5.3 (fengari, javalua); `global` is a keyword and loop variables are read-only in 5.5 | Name the dialect: "Lua 5.4 as specified by the 5.4 manual, restricted to the portable subset". Exclude `<close>`, `goto` across scopes, `global` as an identifier, assignment to a for-loop variable and anything 5.4-only that 5.3 engines lack (`<const>`, `<close>`, `warn`, `coroutine.close`) |
| Integer subtype | `3 * 2` reaches a host function as Int in Rust but as a float in 5.1/5.2 (no integers), and as a 32-bit wrap in fengari | Require 64-bit integer and float subtypes (rules out 5.1/5.2 engines and fengari) |
| Value bridge | Rust: Color and Duration become strings, a table becomes a List of `1..raw_len` with the hash part dropped, a function becomes Nil, invalid UTF-8 becomes U+FFFD, only the first return value is used | Move these rules from `value_bridge.rs` into §3 as normative text |
| Integer overflow | Lua wraps (`math.maxinteger + 1 == math.mininteger`, verified), while Scorium raises `arithmetic_overflow` | State that Lua arithmetic is Lua's (wraps) and the bridge does not re-check. Consistent across 5.3+ engines |
| Stdlib surface | Rust exposes `print`, `warn`, `dofile`, `loadfile`, `string.dump`, `math.random`, and the compat `math.atan2/pow/log10/...` | List the exact allowed globals and library functions (an allowlist, not "math, string, table"). Drop `print`, `warn`, `dofile`, `loadfile`, `string.dump`, `math.random`, `math.randomseed` and the compat math functions, or route `print` to a host warning sink |
| String model | Lua strings are bytes: `#"héllo" == 6`. A port built on JS/Java/Python strings could count characters. `string.upper("é")` is unchanged in C (ASCII-only in the "C" locale), but `Character.toUpperCase` would change it | Pin: strings cross as UTF-8 bytes; `string` functions and pattern classes (`%a`, `%w`, ...) are ASCII-only ("C" locale) |
| Limit escapes | Rust's budget can be swallowed by `pcall`; golua and javalua cannot be swallowed | Require that limit exhaustion is terminal and cannot be caught by script code |
| Number formatting (common cases) | `tostring` and `..` of floats use `%.14g` plus a `.0` suffix in C 5.3/5.4 (`1e+15`, `9.2233720368548e+18`, `5.0`, `-0.0`, `inf`; verified in Rust). fengari prints `1e15` as JS does; golua had a `.0` bug (GOLUA-022, fixed) | Pin `tostring` of floats to C `%.14g` plus `.0` rule in the profile and add fixtures. Leave `string.format` beyond `%d %s %.Nf %g %x` implementation-defined |

### 4.2 Gaps a spec cannot fix (it can only say "unspecified")

- **`pairs()`/`next` order.** It is not even stable between two Rust runs (random hash seed, verified). Spec: iteration order is unspecified, and portable scripts must sort or use `ipairs`.
- **`#t` on tables with holes** ("any border"). Unspecified.
- **Error message text and tracebacks.** They differ by engine (golua lists more than ten wording differences, GOLUA-024 to GOLUA-035). The code is the contract, and that already holds. A script that inspects `pcall` messages is non-portable.
- **Where the instruction budget cuts off.** Each VM counts different units (C opcodes, golua "ticks", javalua dispatches, LuaJ bytecodes, and Rust only checks every 1,000). A script near the limit can pass in one port and fail in another. Spec: the unit is implementation-defined, and fixtures must use budgets far from the actual cost (infinite loop versus trivial script).
- **What the memory limit counts.** C allocator bytes (Rust, wasmoon, lupa), approximate counting that only grows (golua), or nothing at all (fengari, javalua, LuaJ, gopher-lua). Only gross overruns can be tested.
- **`math.random` sequences, GC timing, `__gc` and weak tables.** These differ everywhere. Keep `collectgarbage` and `random` out of the profile.
- **Float `string.format` corner cases** (`%a`, `%q` of floats, `%g` widths, platform printf differences). Reimplementations will differ in rare cases.

## 5. Recommendations

### 5.1 One runtime per port

| Port | Pick | Why | Main risks |
|---|---|---|---|
| **Rust** | Keep mlua + vendored Lua 5.4 | It is the reference, and the same C VM as wasmoon and lupa | Must fix the sandbox defects in 2.6 first |
| **JS** | **wasmoon**, as an opt-in package (for example `scorium-lua` on npm) | Official C Lua 5.4, so semantics and number formatting match Rust; 64-bit integers via BigInt (scorium-js already uses `bigint` Int); real memory cap; count hooks; `runSync` keeps `evaluate()` synchronous once the engine exists (create it async up front and pass it in through `EvalOptions`) | Upstream activity is low (stable release Dec 2023, 2.0 still prerelease), and it bundles a 2022 git snapshot of 5.4. Fallback: Scorium builds its own emscripten build of a tagged Lua 5.4.x (a small C glue layer, still no Rust). fengari is rejected (32-bit ints, no memory cap) |
| **Go** | **arnodel/golua** | Pure Go, the only Go engine with hard CPU, memory and time quotas that `pcall` cannot catch, plus IO-safety flags; integer subtype; active in 2026 | The quota feature is labelled "alpha"; one maintainer; main moved to 5.5 while 5.4 sits on a branch. Pin the `lua5.4` branch tag (v0.1.2) or follow 5.5, depending on the profile decision. gopher-lua is rejected (5.1, float-only, no instruction or memory limits) |
| **JVM** | **javalua** if a pure-Java engine is required; **luajava (lua54 natives)** if JNI to C is acceptable | javalua: pure Java 21, 64-bit integers, restricted-lib factory without `load`/`dofile`/`print`, a budget that cannot be swallowed, deadline and cancel. luajava: the same C Lua 5.4.8 as Rust, maintained | javalua is 5.3.4 (so the profile must be the 5.3/5.4 common subset), very new, has no memory limit, and its author says it is not a hostile-code sandbox. luajava means per-platform native binaries, and its limit APIs are unverified. LuaJ is rejected (5.2, no integers, dormant); Cobalt's author says not to use it. Run a prototype spike against the fixtures before committing |
| **Python** | **lupa** (`lupa.lua54`), as an extra (`scorium[lua]`) | Official C Lua 5.4 in maintained wheels, the same VM as Rust; `max_memory`; ints map cleanly; core package stays dependency-free | It is a C extension, not pure Python. No built-in instruction limit: install a count hook from the host and harden it like Rust (5.2). Pure-Python engines are too immature (mehtap alpha and slow, abstra-lua 0.0.1) |

### 5.2 Recommended spec position

1. **Standardise one dialect: "Scorium Lua profile 1" = Lua 5.4 semantics (PUC-Rio 5.4.x is the reference), restricted to a portable subset** that a 5.3.4 engine also runs. Spell out the subset as an allowlist:
   - base: `assert error ipairs next pairs pcall rawequal rawget rawlen rawset select setmetatable tonumber tostring type xpcall _VERSION`
   - `string` without `dump`
   - `table`
   - `math` without `random`, `randomseed` and the 5.3 compat functions
   - no `<close>` or `<const>`, no `global`, no assignment to for-loop variables

   The two 5.4-only extras (`<const>`, `warn`) are not worth losing a JVM engine. Lua 5.5 is out (5.5.0 on 2025-12-22, 5.5.1 on 2026-08-03) and the 5.4 line has ended at 5.4.9. A later profile 2 can move to 5.5 once JS and JVM engines exist; mlua, lupa, golua and luajava already support 5.5.
2. **Make the value bridge normative** (the rules in 2.3), including "script return values are ignored" or an explicit decision to change that.
3. **Make the sandbox an allowlist, not an outcome-only rule,** and add: limit exhaustion MUST NOT be catchable by script code; no output to host stdout or stderr; no randomness or clock.
4. **Limits:** keep both knobs, declare the instruction unit and memory accounting implementation-defined, and decide whether "MUST enforce memory" becomes "MUST enforce where the engine can account allocations, SHOULD otherwise" (otherwise pure-JVM and many pure engines cannot conform).
5. **Unspecified behaviour:** `pairs` order, `#` with holes, error text, exact cut-off points.
6. **Fixtures:** add a fixture-only host function, for example `options.host: ["capture"]` registering `capture(v)`, which appends to an expected `captured` list. Without it, no fixture can observe what a script computed. Add `assert`-based fixtures for integers, `//`, float `tostring`, string bytes, and the bridge for Color, Duration, List and table-to-List. Add sandbox fixtures: `loadfile == nil`, `dofile == nil`, `print == nil`, budget not catchable by `pcall` (with a tiny `max_script_instructions`), and memory overflow with a small `max_script_memory_bytes`.
7. **Rust must change too:** remove `dofile`, `loadfile`, `print`, `warn`, `string.dump`, `math.random`, `math.randomseed` and the compat math functions from the env. Make budget exhaustion uncatchable, for example by latching an "exhausted" flag, switching the hook to every instruction, and wrapping `pcall`/`xpcall` to re-raise the sentinel. Add the new fixtures. Optionally move to mlua 0.12 (still `lua54`).

## 6. Open decisions for the owner

1. **What "natively" allows.** The house rule bans Rust only. Are C-Lua-in-WASM (wasmoon), a Cython extension (lupa) and JNI (luajava) acceptable? If only pure-language VMs count, JS has no 64-bit pure engine (it would mean a Scorium-owned TS Lua VM, a large project), and Python has only alpha-quality options.
2. **Dialect:** a 5.3/5.4 common subset (lets javalua in) versus full 5.4 (JVM must use luajava) versus going straight to 5.5.
3. **Should scripts produce values?** Today a script can only call host functions or fail. If scripts should return values or emit entries, that needs new spec text and bridge rules before porting.
4. **The memory-limit MUST** for engines with no allocator accounting.
5. **"Core part of the language":** making Lua required changes §0 (which calls `script` "an escape hatch beyond the core") and §7. The §7 packaging guidance (an opt-in add-on package per port) still looks right even if Lua becomes required for a "Full" claim.
6. **`print`:** remove it or route it to the host warnings list (`EvalOutput.warnings` already exists in Rust).
7. **Order of work:** fix the Rust sandbox defects and add the fixtures first, so every port ports the corrected behaviour.

## Sources

- Spec: `scorium-spec/spec/00-overview.md`, `01-lexical-and-grammar.md`, `03-evaluation.md`, `05-diagnostics.md`, `06-sandbox-and-security.md`, `07-conformance-levels.md`, `conformance/README.md`, `conformance/v0.2.1/{evaluation/script-lua-capability.json, diagnostics/script-without-lua.json}`
- Rust: `scorium-rs/Cargo.toml`, `Cargo.lock`, `crates/scorium-lua/src/*.rs`, `crates/scorium-lua/tests/{eval.rs, conformance.rs}`; mlua 0.10.5 source (`src/state.rs`, `src/state/raw.rs`) from the local cargo registry
- Lua versions: https://www.lua.org/versions.html
- JS: https://github.com/ceifa/wasmoon (src/global.ts, src/thread.ts, src/engine.ts, `lua` submodule), https://github.com/fengari-lua/fengari (README, src/luaconf.js, src/ldebug.js), https://www.npmjs.com/package/lua-in-js, https://github.com/VitruviusLabs/lua-engine
- Go: https://github.com/arnodel/golua (README, quotas.md, CONFORMANCE.md, runtime/runtimecontext.go), https://github.com/yuin/gopher-lua, https://github.com/Shopify/go-lua, https://github.com/milochristiansen/lua, https://github.com/Azure/golua, https://github.com/aarzilli/golua
- JVM: https://github.com/esrrhs/javalua (README, tools/EMBEDDING_CONTROLS.md), https://github.com/luaj/luaj, https://github.com/cc-tweaked/Cobalt (now https://codeberg.org/SquidDev/Cobalt), https://github.com/mjanicek/rembulan, https://github.com/kroepke/luna, https://github.com/gudzpoz/luajava
- Python: https://github.com/scoder/lupa (README, CHANGES.rst), https://mehtap.readthedocs.io/en/latest/, https://github.com/abstra-app/abstra-lua-python, https://github.com/rhulha/MoonPie
- mlua versions: https://crates.io/crates/mlua
