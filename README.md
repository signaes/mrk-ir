# `mrk-ir`

> **Status: experimental.** This project is under active development;
> the on-the-wire format, the public API, and the crate layout may
> change without notice. Do not depend on it for anything you cannot
> afford to rewrite.

## About

`mrk-ir` is the binary/line-oriented `.mrk` **wire-format codec** for
the [`mrk`](https://github.com/signaes/mrk) markup ecosystem. It
losslessly encodes and decodes `mrk` markup trees — both plain
`Element` / `Node` values and templated `Component` ASTs — into the
canonical `.mrk` representation, suitable for caching, transport, and
persistence.

This crate is **extracted from the parent `mrk` crate**, where the
codec used to live behind the `ir` feature. As the `mrk` workspace
splits into focused standalone crates (`mrk`, `mrk-components`,
`mrk-css`, `mrk-ir`, …), the `.mrk` codec moves here so it can evolve
independently of the data model and the rendering layer.

## What it does

The `.mrk` format is a line-oriented, length-prefixed, binary-safe
text format with a `mrk1` header and a 64 KiB per-payload cap. It
round-trips losslessly with the in-memory data model and produces
stable diffs, so it's well-suited for:

- serializing `Element` / `Component` values to disk or over the wire;
- caching markup trees (e.g. as build artifacts or template storage);
- canonical comparison between markup outputs.

This crate depends on:

- [`mrk`](https://crates.io/crates/mrk) — for the data model types
  (`Element`, `Node`, `Attribute`, `AttributeType`).
- [`mrk-components`](https://crates.io/crates/mrk-components) — for
  the templated component AST (`Component`, `Expr`, `MatchArm`,
  `WrappedAttribute`).

Add it to `Cargo.toml`:

```toml
[dependencies]
mrk = "0.9"
mrk-components = "0.1"
mrk-ir = "0.1"
```

This crate contains:

| File       | Responsibility                                                                                  |
|------------|-------------------------------------------------------------------------------------------------|
| lib.rs     | Crate-level docs, public re-exports ([`Mrk`], [`ParseError`], [`MAX_PAYLOAD`]).                  |
| mrk.rs     | [`Mrk`] struct + methods, `Dispatch` enum, `from_bytes_dispatch`.                                |
| error.rs   | [`ParseError`], [`MAX_PAYLOAD`], `Display`/`Error` impls.                                        |
| line.rs    | `Line`, `PeekedLine` line-shape types, `parse_line`.                                            |
| parser.rs  | `Parser` + `parse_root` / `parse_component_root` / `parse_expr` / `parse_attr` + `scan_line` / `peek_non_blank`. |
| encoder.rs | `encode_element` / `encode_component` / `encode_expr` + `write_length_prefixed` + `indent`.      |
| helpers.rs | `consume_one_field` / `read_lp_value` / `field_payload` / `parse_count` / `validate_header` / `bytes_to_string`. |
| tests.rs   | Crate-internal tests.                                                                            |

## Format spec (version 1, header `mrk1`)

```text
mrk1                       required header, must be the first non-blank line
E 3:div                    Element IR; tag name follows as length-prefixed
  A 5:class 8:blue box     `A` = KeyValue attribute
  B 7:disabled             `B` = Bool attribute
  T 5:hello                `T` = Node::Text
  R 21:<em>x</em>          `R` = Node::Raw
  E 1:p                    nested element; children indented two more spaces
C 5:greet                  Component IR; component open
  L                        `L` = Expr::Literal — next line is `E …`
  K 5:hello                `K` = Expr::Text (literal text)
  P 4:name                 `P` = Expr::Prop
  W 1:p 1:0 0:0            `W` = Expr::Wrap (name, attr-count, body-count)
  N 2:2                    `N` = Expr::LiteralChildren; body has 2 Exprs
```

### Rules

1. The first non-blank line must be `mrk1`. Future versions increment
   the integer (the decoder returns `UnknownVersion(n)`).
2. Recognized tokens (one per line, after optional leading spaces):
   - **Element IR:** `E`, `A`, `B`, `T`, `R`.
   - **Component IR:** `L` (literal element), `K` (literal text),
     `P`, `S`, `M`, `I`, `O`, `F`, `W`, `N`, `D` (dynamic attr),
     plus `C` (component open) and the inherited `E`/`A`/`B`/`T`/`R`.
   Anything else is [`ParseError::UnknownToken`].
3. All strings use the `<ascii-digits>:<bytes>` form. The decoder
   reads a greedy digit run terminated by `:` and then takes
   exactly that many bytes verbatim. The length counts bytes (UTF-8
   octets), not characters. No padding, no escapes — the format is
   binary-safe.
4. Indentation is two spaces per depth level; the parser does not
   depend on it for correctness, only for stable round-trip output.
5. Within an element block, attribute lines (`A`/`B`) come before
   child lines (`T`/`R`/`E`). Mixing is rejected as
   [`ParseError::AttributeAfterChild`].
6. Blank lines and trailing whitespace are ignored.
7. Payloads larger than [`MAX_PAYLOAD`] (`64 KiB`) are rejected on
   both encode (panic) and decode
   ([`ParseError::LengthExceedsCap`]).

## Public API

- [`Mrk::bytes`] / [`Mrk::from_bytes`] — Element IR.
- [`Mrk::bytes_component`] / [`Mrk::from_bytes_component`] —
  Component IR.
- [`Mrk::to_string`] / [`Mrk::from_string`] (and the `_component`
  counterparts) — UTF-8 string form.

A `Mrk::from_bytes` call on a Component IR returns
`ParseError::BadLengthPrefix { line: 1 }` (and vice-versa) — the
caller is expected to use the right `*_component` variant.

### `ParseError`

Ten variants. All carry enough context for `format!("{}", err)` to
be a useful diagnostic — line numbers, the bad token byte, expected
vs. found types, etc.

### `MAX_PAYLOAD`

64 KiB. The encoder panics on payloads over this cap; the decoder
returns `ParseError::LengthExceedsCap`.

## Implementation notes

### Dispatch (in `mrk.rs`)

`from_bytes_dispatch` picks the right decoder by reading the first
non-blank line after the header, switching on its kind byte
(`E` → `parse_root`, `C` → `parse_component_root`). The header line
is scanned once and passed in as a `PeekedLine` so the chosen entry
point doesn't re-read it.

### Line model (in `line.rs`)

Both the parser and the encoder work on raw byte slices broken into
lines by `\n` (with `\r\n` tolerated). `Line<'a>` describes
indent-stripped rows; `PeekedLine<'a>` is the one-ahead buffer the
parser uses to disambiguate child vs. sibling lines without re-scanning.

### Parser (in `parser.rs`)

`Parser<'a>` holds a position cursor and the peek buffer. The public
entry points are `parse_root` and `parse_component_root`; the rest
of the file is the recursive walk through the AST:

- `parse_element` — name + attrs + children; stops on sibling indent.
- `parse_expr` — the big `match` on the `Expr` kind byte. Each arm
  has the same structure: read fields with `field_payload(_, N, _)`,
  recurse into the body.
- `parse_attr` — small match for `A`/`B`.

The `LiteralChildren` body is a sequence of `Expr` tokens (each
parsed via `parse_expr`), not a sequence of `Node` tokens. This
matches the [`mrk-components`](https://crates.io/crates/mrk-components)
shape where `Expr::LiteralChildren(Vec<Expr>)`.

### Encoder (in `encoder.rs`)

Each `encode_*` function appends bytes to a shared `Vec<u8>`. All
`encode_*` functions follow the same indent convention: they write
their own indent at the given `depth`, except `encode_element` which
is the only function expected to be called recursively from
non-encoder code (i.e. inside `Node::Element` in the wire format).

Encoders panic, not return `Result`. The input is presumed safe: a
64 KiB payload limit on the encoder is a programming-error guard,
not an untrusted-input guard. Untrusted input goes through
`Mrk::from_bytes`.

### Helpers (in `helpers.rs`)

Low-level length-prefixed helpers, all `pub(crate)`:

- `consume_one_field(buf, start, line_no)` — parse one `<len>:<bytes>`
  field starting at `start`.
- `read_lp_value(line, line_no)` — same, on a line without a kind
  byte (used by the `M` arm-value).
- `field_payload(after_kind, field_idx, line_no)` — extract the
  payload of field `field_idx` after a kind byte. Supports indices
  0, 1, 2 (the only positions used in the format).
- `parse_count(s, line_no)` — counts field with empty-as-zero
  leniency (so compact hand-crafted IR with `0:` works).
- `validate_header(bytes)` — accept exactly `mrk1`, otherwise emit
  `UnknownVersion(n)` or `MissingVersion`.
- `bytes_to_string(b, line_no)` — UTF-8 decode, mapped to
  `BadLengthPrefix` on failure.

## Examples

```rust,ignore
use mrk::{el, nodes};
use mrk_ir::Mrk;

// Round-trip an Element.
let el = el("p").children(nodes!["hi"]);
let bytes = Mrk::bytes(&el);
let back = Mrk::from_bytes(&bytes).unwrap();
assert_eq!(el, back);
```

Round-tripping a `Component` looks the same but uses
[`Mrk::bytes_component`] / [`Mrk::from_bytes_component`] (see the
top-level `lib.rs` doc-test for a runnable example).

## Layout rationale

Seven files in `src/` to keep each focused:

- `lib.rs` is just doc + re-exports.
- `error.rs` is the failure catalog — easy to scan when debugging.
- `line.rs` is 30 lines and gets a file to itself because every
  other module uses `Line<'a>` and `PeekedLine<'a>`.
- `mrk.rs` is the public entry point.
- `parser.rs` is the bulk — ~430 lines of recursive descent.
- `encoder.rs` mirrors `parser.rs`, ~200 lines.
- `helpers.rs` is 130 lines of "small, standalone, called from many
  places" functions.

The split makes each file understandable on its own. The
`tests.rs` next to the production code keeps test and impl side by
side.
