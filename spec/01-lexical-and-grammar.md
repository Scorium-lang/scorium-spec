# 1. Lexical structure and grammar

**Status: draft for the next language version; the `0.2.1` text is at tag
`v0.2.1`. Derived from `scorium-rs`'s parser
(`crates/scorium-core/src/{lexer,parser}.rs`) and cross-checked by
`scorium-js` against the shared conformance corpus.**

Notation is extended-BNF-ish, written for readability over formality.
`{ x }` means zero or more; `[ x ]` means optional; alternatives are
separated by `|`.

Every implementation MUST accept and reject input identically per this
grammar. Where behavior described here
turns out to diverge from what `scorium-rs` actually does, that is a bug
to fix explicitly (in the spec or in `scorium-rs`), not something a new
implementation should silently match by copying Rust's behavior without
recording the discrepancy.

---

## Lexical structure

### Whitespace and newlines

Whitespace (space, tab) and newlines separate tokens. Scorium is
newline-sensitive at the statement level: a leaf, node, variable
definition, or statement begins on a new line (or after `{`, `then`, `do`,
`else`, `elseif`).

An item ends at the end of its line. After a complete item, the only tokens
allowed on the same line are a comment, the `}` that closes the enclosing
node or function body, or the `end`, `else` or `elseif` that continues or
closes the enclosing control-flow body. Any other token MUST raise
`scorium::parse::unexpected_token`, so `a = 1 b = 2` and `f() f()` are
errors while `n { x = 1 }` and `if ok then x = 1 end` are valid.

### Comments

```
comment      ::= line_comment | block_comment
line_comment ::= '#' rest_of_line
              |  '--' rest_of_line
block_comment::= '--[[' ... ']]'
```

`#` is also the color-literal prefix, but only where a **value** is
expected (after `=`, inside a list, as a function argument). A `#` starting
a token where a statement or value is not expected begins a line comment.
In particular, after a complete value a `#` is a comment even when hex
digits follow it: `x = 1 #ffffff` is the leaf `x = 1` and a comment.

A comment may appear between any two tokens, including inside an
expression, a list, or a call's argument list. The parser skips it, and it
does not change where a newline is significant: `x = 1 + --[[ c ]] 2` is
`Int(3)`, and a line comment inside a list (`[1, -- c` then `2]` on the next
line) is valid because newlines inside `[...]` are not significant. The
formatter drops comments in these positions (§4).

Block comments do not nest (nesting is explicitly out of scope for
this version -- see Roadmap alignment below).

### Identifiers and markers

```
ident      ::= ident_start { ident_continue }
ident_start::= letter | '_'
ident_continue ::= letter | digit | '_' | '-'
vardef     ::= '@' ident          # only on a definition line
interp     ::= '$' ident          # only inside a bare string
```

Identifiers may contain `-`, so `node-1`, `SUPER+Return`-style tokens and
dotted bare strings (`cert.pem`) lex as single bare-string tokens in the
right context.

### Literals

```
int        ::= digit { digit }
float      ::= digit { digit } '.' digit { digit }
              |  '.' digit { digit }
bool       ::= 'true' | 'false'
nil        ::= 'nil'
color      ::= '#' hex6 | '#' hex8
hex6       ::= hex hex hex hex hex hex
hex8       ::= hex6 hex hex
duration   ::= number unit
unit       ::= 'ms' | 's' | 'm'
number     ::= int | float
quoted_str ::= '"' { char_or_escape } '"'
```

`digit` is an ASCII digit `0`-`9`. Numbers, durations, keywords and bare
strings are all read from one token shape, the **word**; see "Words" below
for how a word is cut out of the source and then classified.

A duration without a unit is **not** a duration -- it is an integer or
float. Whether a unitless number is accepted where a duration is expected
is a schema-level decision (rejected by default; see §2 Value semantics).

The `int` vs. `float` distinction here is normative and cross-language:
implementations MUST NOT collapse both into a single numeric
representation (see §2 for the coercion rules this implies).

### Operators

```
add_op   ::= '+' | '-'
mul_op   ::= '*' | '/' | '%'
rel_op   ::= '<' | '>' | '<=' | '>=' | '==' | '~='
logic_op ::= 'and' | 'or'
unary_op ::= '-' | 'not'
```

Binary operators are written with spaces around them (`base * 2`). An
operator written directly between two word characters is **squeezed**, and
the words section below defines what happens to it: `+` and `-` become part
of the word (`SUPER+Return`, `2024-01-15`), and every other binary operator
MUST be rejected by the lexer as `scorium::lex::squeezed_operator`, with a
diagnostic suggesting the spaced form (`base*2` suggests `base * 2`). This is
deliberate: it stops `base*2` from being silently read as a bare string.

### Words

A word is the token that carries numbers, durations, keywords, identifiers
and bare strings. Words are cut out of the source by this rule, derived from
`scorium-rs`'s lexer (`scan_word_or_operator`, `classify_word`):

```
word_char  ::= any character except whitespace and the delimiters
               ( ) [ ] { } , " ' @ = #
operator   ::= '<=' | '>=' | '~=' | '+' | '-' | '*' | '/' | '%' | '<' | '>'
```

Two-character operators are matched before one-character ones.

1. A word starts at a `word_char` that does not start an `operator` and does
   not start `--`. (An `operator` at that position is its own token; `--`
   starts a comment.)
2. The word extends over the following `word_char`s. It ends before
   whitespace, a delimiter, `--`, or the end of input.
3. When the scan reaches an `operator` inside a word, look at the character
   directly after the operator. If it is a `word_char` and does not start
   `--`, the operator is squeezed:
   - a squeezed `+` or `-` becomes part of the word and the scan continues;
   - a squeezed `*`, `/`, `%`, `<`, `>`, `<=`, `>=` or `~=` MUST raise
     `scorium::lex::squeezed_operator`.

   Otherwise the word ends before the operator, which is then lexed as its
   own token.
4. `=` is a delimiter, so `==` always ends a word. An `==` with a
   `word_char` directly before it and a `word_char` directly after it is
   squeezed and MUST raise `scorium::lex::squeezed_operator` (`1==2`,
   `a==b`). A single `=` is never squeezed (`port=8080` is a leaf).
5. `'` is a delimiter only so that it never joins a word. Outside a quoted
   string, a comment or a `script {}` body it MUST raise
   `scorium::lex::unexpected_char`; Scorium strings use `"`.

A finished word is then classified, first match wins:

1. a reserved word (see "Reserved words") is that keyword;
2. `digit { digit }` is an `int` (see "Integer range" below);
3. `digit { digit } '.' digit { digit }` or `'.' digit { digit }` is a
   `float`, so `.5` is `Float(0.5)`;
4. a `number` (rule 2 or 3) followed directly by a `unit` that ends the word
   is a `duration`, so `.5s` is a half-second duration. The amount of a
   duration is a float, so its digits are not range-checked:
   `10000000000000000000ms` is a valid duration;
5. anything else is a bare word: an identifier, a bare string, a dotted
   bare string, or a bare string with `$name` interpolation, depending on
   where it appears (see Expressions).

So a word that starts with a digit but is not exactly a number or a
duration is a bare string, never an error and never arithmetic:

| source | lexes as |
|---|---|
| `1920x1080`, `10.0.0.1`, `2024-01-15`, `3270Medium` | bare string |
| `1st`, `1h`, `1.5e3`, `1e5`, `5.`, `5.s`, `1.2.3s` | bare string |
| `1+2`, `1-2` | bare string (`+`/`-` squeezed into the word) |
| `1 + 2`, `1 - 2`, `1 -2`, `1- 2` | `1`, operator, `2` (not squeezed on both sides) |
| `1*2`, `a/b`, `1<2`, `a~=b`, `1==2`, `a==b` | `scorium::lex::squeezed_operator` |
| `-5` | `-` then `5` (unary minus applied to `Int(5)`) |

### Integer range

An `int` word whose value is greater than `9223372036854775807` (the
largest `i64`) MUST raise `scorium::lex::integer_out_of_range`. It is never
clamped, wrapped, converted to a float, or read as a bare string. This
applies wherever the word appears, including node headers and list items.

A minus sign is never part of an `int` word (rule 1 above), so
`-9223372036854775808` is unary minus applied to `9223372036854775808`,
which is already out of range: it MUST raise
`scorium::lex::integer_out_of_range`. The smallest `Int` is written as an
expression, `-9223372036854775807 - 1`.

---

## Syntax

### Document and items

```
document   ::= { item } { comment }

item       ::= leaf
             | node
             | vardef_stmt
             | include
             | if_stmt
             | for_stmt
             | while_stmt
             | local_stmt
             | return_stmt
             | fn_def
             | script_block
             | call_stmt
```

### Leaves and nodes

```
leaf       ::= ident '=' expr
node       ::= ident [ header ] '{' newline { item } '}'
header     ::= bare_value | quoted_str
```

A node header is a single bare token or quoted string. Its semantics are
host-defined, not language-defined.

### Variables and locals

```
vardef_stmt::= vardef '=' expr          # `@name = expr`
local_stmt ::= 'local' ident '=' expr
```

`@name` defines a variable visible to later items in the same or enclosing
scope. `local name = expr` introduces a lexically scoped variable (used for
loop counters and function bodies). A `key = value` leaf whose key is
already a `local` reassigns that local in place -- this is the only
spelling Scorium has for updating a counter (see "Reassignment" below).

### Control flow

```
if_stmt    ::= 'if' expr 'then' newline { item }
               { 'elseif' expr 'then' newline { item } }
               [ 'else' newline { item } ]
               'end'
for_stmt   ::= 'for' ident '=' expr ',' expr [ ',' expr ] 'do' newline { item } 'end'
while_stmt ::= 'while' expr 'do' newline { item } 'end'
return_stmt::= 'return' [ expr ]
```

`return` takes its value only from the same line. When the token after
`return` is a newline, a comment, `}`, `end`, `else`, `elseif` or the end of
input, the statement has no value and returns Nil; it never reads a value
from the next line.

The numeric `for` is inclusive on both ends (`for i = 1, 3` runs for `i` in
`1, 2, 3`). The optional third expression is the step; the default step is
`1`; a step of `0` MUST be a type error.

### Functions and scripts

```
fn_def     ::= 'fn' ident '(' [ ident { ',' ident } ] ')' '{' newline { item } '}'
script_block ::= 'script' '{' raw_lua_text '}'
call_stmt  ::= expr_call                # a call used as a statement
```

A `fn` body is ordinary Scorium items, not Lua. `return` exits the innermost
executing Scorium function, including from a nested conditional, loop, or
node body, and may carry a value. A `return` outside a function is invalid and
MUST raise `scorium::eval::return_outside_function`; it must never silently
truncate document or node evaluation.

A `script { }` body is raw Lua text handed verbatim to the sandboxed Lua
runtime -- it MUST NOT be transpiled or reformatted. It is executed under
the Scorium Lua profile (§7) with the evaluation rules in §3 and the sandbox
in §6. Every implementation MUST execute it; an installation that lacks its
Lua runtime (for example a base package without the Lua add-on, §7) MUST
still parse, preserve, and format the production and MUST raise
`scorium::eval::script_error` when evaluation reaches it, rather than failing
generically, executing the body as its host language, or silently skipping
it.

#### Script body scanning

The body is the text between the opening `{` and its matching `}`. Because
the body is Lua, not Scorium, the matching `}` MUST be found by scanning the
text with these rules, in order, at each position:

1. A `"` or `'` starts a Lua short string. Skip to the next unescaped
   occurrence of the same quote character; a `\` skips the character after
   it. Braces inside the string are not counted.
2. `--` followed by a long bracket opener (`[`, zero or more `=`, `[`)
   starts a Lua long comment. Skip to the matching closer (`]`, the same
   number of `=`, `]`).
3. Any other `--` starts a Lua line comment. Skip to the end of the line.
4. A long bracket opener outside a comment starts a Lua long string. Skip to
   its matching closer.
5. `{` increments the depth and `}` decrements it. The `}` that brings the
   depth to zero ends the body.

Braces inside Lua strings and comments therefore never end the body:

```scor
script {
  local close = "}"   -- a lone } in a comment
  local long = [[ { ]]
}
```

An unterminated long string or long comment, or input that ends before the
matching `}`, MUST raise `scorium::parse::unexpected_eof`. The scanner does
not validate the Lua itself; a short string left open on its line is
skipped to the next matching quote, and any resulting Lua syntax error is
reported when the block is evaluated, as `scorium::eval::script_error`.

### Includes

```
include    ::= 'include' string_literal
```

The path is a quoted string or a bare string literal. Resolution, cycle
detection, and traversal policy are evaluation/sandbox behavior (§3, §6),
not grammar.

---

## Expressions

```
expr       ::= or_expr
or_expr    ::= and_expr { 'or' and_expr }
and_expr   ::= cmp_expr { 'and' cmp_expr }
cmp_expr   ::= add_expr [ rel_op add_expr ]
add_expr   ::= mul_expr { add_op mul_expr }
mul_expr   ::= unary { mul_op unary }
unary      ::= unary_op postfix | postfix
postfix    ::= primary { call_suffix | member_suffix }
call_suffix::= '(' [ expr { ',' expr } ] ')'
member_suffix ::= '.' ident
primary    ::= int | float | bool | 'nil' | color | duration
             | quoted_str | bare_str | list | '(' expr ')' | ident
list       ::= '[' [ expr { ',' expr } ] ']'
```

Comparison operators are **non-associative**: `cmp_expr` allows at most one
`rel_op`, so `1 < 2 < 3` and `a == b == c` MUST raise
`scorium::parse::unexpected_token`. Write `(1 < 2) == true` when a
comparison result is itself compared. `and`, `or`, `add_op` and `mul_op`
are left-associative.

Any `primary`, including a list or a parenthesized expression, can be an
operand and can start a postfix chain of calls and member calls:
`c.darken(0.5).lighten(0.5)`, `(c).darken(1)` and `[1] ~= nil` are valid
expressions, also as a whole leaf value. Lexically, `c.darken` is one word
that the parser splits at its first `.` (§3, Member access); a member
suffix after `)` is a word that starts with `.` and follows the `)` with no
whitespace between them.

### Strings

```
quoted_str ::= '"' { char | escape } '"'        # literal, no interpolation
bare_str   ::= { bare_text | interp }           # interpolation allowed
escape     ::= '\' ('"' | '\' | 'n' | 't' | 'r')
```

`$name` interpolation is allowed **only** inside a bare string. The name
after `$` is the longest run that matches `ident`, so it may contain `-`:
`$a-b` interpolates the variable `a-b`, while `$mod+Return` interpolates
`mod` followed by the literal text `+Return`. Inside a
quoted string, `$name` is literal text. Escapes beyond `\" \\ \n \t \r`
(e.g. `\u{...}`) are out of scope for this version.

### Identifier resolution

A bare `ident` used where an expression is expected MUST resolve at
evaluation time, in this exact priority order:

1. a lexical local / loop variable / function parameter;
2. an `@`-defined variable;
3. a sibling leaf emitted earlier in the same node body;
4. a host-registered value;
5. otherwise, the identifier **falls back to a literal string**.

This fallback-to-literal-string rule is load-bearing and easy to get
subtly wrong in a reimplementation: it is what lets `select(kitty,
alacritty, foot)` skip quoting. Every native implementation MUST replicate
this exact resolution order -- a different order (e.g. checking
host-registered values before sibling leaves) is an observable, testable
divergence, not an internal detail.

A `$name` in a bare string has no fallback: if undefined, it MUST be an
undefined-interpolation error, never a literal `$name`.

### Reassignment

Scorium has no separate assignment statement. A `key = value` item
updates a local instead of emitting a leaf entry exactly when both of these
hold:

1. the innermost visible binding named `key` was introduced by a `local`
   statement. Function parameters and `for` loop variables are never
   reassigned this way, and neither are `@`-variables, sibling leaves or
   host values;
2. no node body has been entered between the execution of that `local`
   statement and this item. A node body is a reassignment boundary: inside
   it, only locals declared in that same body (directly or inside its
   `if`/`for`/`while` bodies, or in a function called from it) are
   reassigned.

Otherwise the item is an ordinary leaf, and its value expression still
resolves names by the normal order. This is required so a `while` loop can
advance its own counter:

```scor
local i = 0
while i < 3 do
    i = i + 1
end
```

and so that a node can copy an outer value into a leaf of the same name:

```scor
fn service(port) {
    server {
        port = port      # a leaf: port is a parameter, and server is a node
    }
}
```

Inside a function, `a = a + 1` where `a` is a parameter emits a leaf `a`
and leaves the parameter unchanged; inside `for i = ...`, `i = i * 10`
emits a leaf `i` and does not change the loop.

`@`-defined variables are **not** reassignable through this mechanism --
only `local`s are. An implementation that allowed reassigning an
`@`-variable this way would silently diverge from every other
implementation's scoping behavior.

---

## Reserved words

The following are reserved and MUST NOT be used as a bare node name or
identifier-as-value in the obvious way:

```
if  then  elseif  else  end
for  do  while
fn  local  return  nil  true  false
and  or  not
include  script
```

Using one as a node name MUST produce a `reserved_word` diagnostic (code
namespace defined in §5).

---

## Roadmap alignment

Explicitly out of scope for this spec version (tracked as future spec
versions once there is a concrete need, not implied by their absence
here):

- Host-pluggable literal *syntax* (new lexer-level token shapes registered
  by a host, e.g. a bespoke `10MB` byte-size token). The host-defined
  *type* extension point (validating an already-parsed value) is a
  runtime/schema concern, not a grammar concern, and is unaffected.
- Generic `for` over tables/iterators -- only the numeric `for` is
  specified. (A `script { }` body may still use Lua's own generic `for`;
  that is Lua's grammar, not Scorium's.)
- A `.scor`-based schema file format.
- String escapes beyond `\" \\ \n \t \r`.
- Block-comment nesting and comment tracking inside expressions/lists.

## Error recovery and portability

This version standardizes which inputs are accepted, the diagnostic code
for specified failures, and the requirement that a diagnostic carry a span.
Recovery after the first syntax error, the number of additional diagnostics,
and exact recovery spans are implementation behavior. A parser MAY stop at
the first error. Message text is governed by §5.

The grammar has been exercised by independent Rust and TypeScript parsers.
Conformance is determined by this document and the fixtures, not by matching
either parser's internal structure.
