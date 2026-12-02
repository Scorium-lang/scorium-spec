# Pending fixtures

New fixtures in `next/` that at least one port does not pass yet. Expected
values come from the spec text; where a port already behaved that way, the
fixture was checked against it.

## Executed

Run on 2026-12-02 with each port's CLI (`check --json`, `eval --json`,
`fmt`), built from the current `main` of scorium-rs, scorium-js, scorium-go
and scorium-jvm. Ports listed fail the fixture; every port not listed passes
it. The Lua fixtures from the `lua-profile` work are tracked in
`conformance/README.md` instead.

| fixture | failing ports |
|---|---|
| `diagnostics/comparison-chain` | rs |
| `diagnostics/equality-chain` | rs |
| `diagnostics/integer-literal-min-is-out-of-range` | rs, js, go, jvm |
| `diagnostics/integer-literal-out-of-range-in-list` | rs, js, go, jvm |
| `diagnostics/integer-literal-out-of-range` | rs, js, go, jvm |
| `diagnostics/interpolation-name-includes-dash` | rs |
| `diagnostics/single-quote-outside-script` | rs |
| `diagnostics/squeezed-equality` | rs |
| `diagnostics/two-calls-one-line` | rs |
| `diagnostics/two-leaves-one-line` | rs |
| `evaluation/bare-return-before-closing-brace` | rs |
| `evaluation/bare-return-does-not-read-next-line` | rs |
| `evaluation/bare-return-returns-nil` | rs |
| `evaluation/comments-inside-expressions` | js, go, jvm |
| `evaluation/for-int-loop-ends-before-overflow` | rs, js, go, jvm |
| `evaluation/for-int-loop-is-exact` | rs, js, go, jvm |
| `evaluation/for-int-loop-negative-step-ends-before-overflow` | rs, js, go, jvm |
| `evaluation/hash-after-value-is-comment` | rs |
| `evaluation/include-from-subdirectory` | go |
| `evaluation/interpolation-name-includes-dash` | rs |
| `evaluation/list-as-operand` | rs |
| `evaluation/loop-variable-is-not-reassigned` | rs |
| `evaluation/member-call-on-parenthesized` | rs |
| `evaluation/method-call-chain` | rs |
| `evaluation/parameter-is-not-reassigned` | rs |
| `evaluation/reassignment-nested-node-boundary` | js, go, jvm |
| `evaluation/reassignment-stops-at-node-boundary` | js, go, jvm |
| `evaluation/string-ordering-by-code-point` | js, jvm |
| `formatter/blank-line-after-open-brace-dropped` | js, go, jvm |
| `formatter/blank-line-after-then-dropped` | js, go, jvm |
| `formatter/color-upper-case` | rs |
| `formatter/comment-before-closing-brace-kept` | rs, js, go, jvm |
| `formatter/comment-before-end-kept` | rs, js, go, jvm |
| `formatter/comments-inside-expressions-dropped` | js, go, jvm |
| `formatter/comparison-operand-keeps-parens` | rs, js, go, jvm |
| `formatter/duration-amount-not-clamped` | rs, js, go, jvm |
| `formatter/float-shortest-plain-digits` | rs, js, go |
| `formatter/hash-after-value-is-trailing-comment` | rs |
| `formatter/leading-blank-lines-dropped` | rs, js, go, jvm |
| `formatter/leading-dot-float-gets-zero` | rs, js, go, jvm |
| `formatter/not-of-not-keeps-parens` | rs, js, go, jvm |
| `formatter/spaced-double-minus-gets-parens` | rs, js, go, jvm |
| `formatter/unary-of-unary-keeps-parens` | rs, js, go, jvm |
| `values/digit-led-unit-like-words-are-bare-strings` | js, go, jvm |
| `values/digit-led-words-are-bare-strings` | js, go, jvm |
| `values/leading-dot-duration` | js, go, jvm |
| `values/leading-dot-float` | rs, js, go, jvm |
| `values/squeezed-plus-minus-join-the-word` | js, go, jvm |
| `values/trailing-dot-is-not-a-number` | rs, js, go, jvm |

## Not executed

These need fixture `options` that the CLIs cannot set, so they were not
run. No port is expected to pass them yet.

| fixture | why it is expected to fail |
|---|---|
| `diagnostics/host-function-null-result` | needs the `returns_null` fixture host function; JVM passes the null on |
| `diagnostics/include-absolute-path-denied-with-traversal` | all four skip the absolute-path check when `allow_parent_traversal` is on |
| `diagnostics/include-parent-escape-denied-with-traversal` | all four skip the containment check when `allow_parent_traversal` is on, so the include reaches `include_io` |
| `evaluation/include-parent-inside-root-with-traversal` | expected to pass where subdirectories work; Go fails while its base dir is relative |
| `sandbox/deep-recursion-within-configured-depth` | JVM overflows its stack with a large `max_function_call_depth`; others untested at this depth |
| `sandbox/list-size-allows-exact-limit` | no port has `max_list_items` yet |
| `sandbox/list-size-exceeded` | no port has `max_list_items` yet |
| `sandbox/list-size-is-per-list` | no port has `max_list_items` yet |
| `sandbox/nesting-depth-allows-exact-limit` | no port has `max_nesting_depth` yet; JS and JVM crash on 5000 nested parentheses |
| `sandbox/nesting-depth-deep-input-is-a-diagnostic` | no port has `max_nesting_depth` yet; JS and JVM crash on 5000 nested parentheses |
| `sandbox/nesting-depth-lists` | no port has `max_nesting_depth` yet; JS and JVM crash on 5000 nested parentheses |
| `sandbox/nesting-depth-mixed-constructs` | no port has `max_nesting_depth` yet; JS and JVM crash on 5000 nested parentheses |
| `sandbox/nesting-depth-node-bodies` | no port has `max_nesting_depth` yet; JS and JVM crash on 5000 nested parentheses |
| `sandbox/nesting-depth-parentheses` | no port has `max_nesting_depth` yet; JS and JVM crash on 5000 nested parentheses |
| `sandbox/nesting-depth-unary-chain` | no port has `max_nesting_depth` yet; JS and JVM crash on 5000 nested parentheses |
| `sandbox/step-budget-allows-exact-limit` | no port has `max_eval_steps` yet |
| `sandbox/step-budget-allows-small-recursion` | no port has `max_eval_steps` yet |
| `sandbox/step-budget-counts-calls-and-iterations` | no port has `max_eval_steps` yet |
| `sandbox/step-budget-exceeded-by-calls` | no port has `max_eval_steps` yet |
| `sandbox/step-budget-exceeded-by-loop` | no port has `max_eval_steps` yet |
| `sandbox/step-budget-stops-exponential-recursion` | no port has `max_eval_steps` yet |
| `sandbox/string-size-allows-exact-limit` | no port has `max_string_bytes` yet |
| `sandbox/string-size-counts-utf8-bytes` | no port has `max_string_bytes` yet |
| `sandbox/string-size-exceeded-by-interpolation` | no port has `max_string_bytes` yet |

All four ports already pass: `diagnostics/include-absolute-path-denied`, `diagnostics/include-missing-in-missing-directory`, `diagnostics/squeezed-divide-between-words`, `diagnostics/squeezed-less-than`, `diagnostics/squeezed-multiply-between-digits`, `diagnostics/squeezed-not-equal`, `evaluation/bare-return-inside-if`, `evaluation/grouped-comparison`, `evaluation/one-line-bodies`, `evaluation/parameter-copied-into-node-leaf`, `evaluation/reassignment-inside-same-node-body`, `evaluation/reassignment-through-control-flow`, `formatter/bare-return`, `formatter/digit-led-words-unchanged`, `values/duration-amount-is-not-range-checked`, `values/int-literal-max`, `values/spaced-plus-minus-are-operators`.
