# Third-Party Notices and W3C Specification References

`css_syntax` (`github:Blood-Libs/css-syntax`) is a 100% independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk/network/clock I/O, zero external dependencies beyond Blood `std`, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`). It contains zero MPL, GPL, LGPL, or third-party browser engine source code.

## Open W3C & IETF Specifications Implemented

### 1. W3C CSS Syntax Module Level 3
- **Reference:** T. Atkins Jr., S. Sapin, *CSS Syntax Module Level 3*, W3C Candidate Recommendation (<https://www.w3.org/TR/css-syntax-3/>)
- **Scope:**
  - §3.3 Input Stream Preprocessing (`\r\n`, `\r`, `\f` → `\n`; U+0000 and invalid UTF-8 → U+FFFD) with exact original-input byte spans.
  - §4 Tokenization covering all 24 official `<*-token>` productions (`Ident`, `Function`, `AtKeyword`, `Hash`, `String`, `BadString`, `Url`, `BadUrl`, `Delim`, `Number`, `Percentage`, `Dimension`, `Whitespace`, `Cdo`, `Cdc`, `Colon`, `Semicolon`, `Comma`, `LeftSquare`, `RightSquare`, `LeftParen`, `RightParen`, `LeftCurly`, `RightCurly`), CSS escapes §4.3.7 (1–6 hex digits + trailing whitespace, surrogate/NUL/>U+10FFFF → U+FFFD), comments `/* ... */`, string line continuations, quoted/unquoted `url(...)`, and scientific numbers.
  - §5 Parsing (`Stylesheet`, `QualifiedRule`, `AtRule`, `Declaration` with case-insensitive `!important`, `ComponentValue`, `SimpleBlock`, `FunctionBlock`) with tolerant error recovery, warning collection, and `max_depth = 64` nesting guard.
  - §6 `An+B` microsyntax parser (`odd`, `even`, `2n+1`, `-n+3`, `3n - 1`, `5`, etc.) and 1-based index matcher.
  - §9 Serialization token-separation rules for lossless formatting and strictly idempotent minification.

### 2. W3C Selectors Level 4
- **Reference:** E. Etemad, T. Atkins Jr., *Selectors Level 4*, W3C Working Draft (<https://www.w3.org/TR/selectors-4/>)
- **Scope:**
  - Full selector list grammar: `SelectorList`, `ComplexSelector`, `CompoundSelector`, `Combinator` (` `, `>`, `+`, `~`), and `SimpleSelector` (`Universal`, `Type`, `Id`, `Class`, `Attribute` with all 7 operators and `i`/`s` case flags + namespace prefixes, `PseudoClass`, `PseudoElement`, and CSS Nesting `&`).
  - Functional pseudo-classes: forgiving `:is(...)` and `:where(...)` (§5.2), strict `:not(...)`, relative `:has(...)`, `:nth-child(An+B [of S])` / `:nth-last-child(An+B [of S])`, `:nth-of-type(An+B)` / `:nth-last-of-type(An+B)`, `::part(...)`, `::slotted(...)`, `:lang(...)`, `:dir(...)`.
  - §16 Specificity calculation `(a, b, c)` with lexicographic ordering (`Ord`), zero specificity for `*` and `:where(...)`, maximum argument specificity for `:is(...)`/`:not(...)`/`:has(...)`, `:nth-child(An+B of S)` specificity addition, and CSS2 legacy single-colon pseudo-elements (`:before`, `:after`, `:first-line`, `:first-letter`).

### 3. W3C CSS Custom Properties for Cascading Variables Module Level 1
- **Reference:** T. Atkins Jr., *CSS Custom Properties for Cascading Variables Module Level 1*, W3C Candidate Recommendation (<https://www.w3.org/TR/css-variables-1/>)
- **Scope:**
  - §2 Custom property name validation (`--*`, excluding reserved `--`), cascade priority (`!important`), `initial`/`inherit` keywords, and parent-child inheritance via HashDoS-resistant `std.SecureMap`.
  - §3 `var(--name[, fallback])` recursive substitution (including nested fallbacks and substitution inside functions/blocks), cycle detection invalidating all cyclic properties at computed-value time while honoring external fallbacks, and exponential-expansion DoS bounds.

### 4. W3C CSS Nesting Module Level 1
- **Reference:** T. Atkins Jr., A. Argyle, *CSS Nesting Module Level 1*, W3C Working Draft (<https://www.w3.org/TR/css-nesting-1/>)
- **Scope:**
  - Nesting selector `&`, nested qualified rules inside style blocks (distinguishing `a:hover { ... }` from declarations while allowing `--custom: { ... }`), nested conditional at-rules (`@media`, `@supports`, `@layer`, `@container`) carrying direct declarations and nested rules, and parent-relative specificity helper (`specificity_with_parent`).

### 5. W3C CSSOM (§2.1 Serialization) & IETF RFC 8259 (JSON)
- **References:**
  - *CSS Object Model (CSSOM)*, W3C Working Draft (<https://www.w3.org/TR/cssom-1/#common-serializing-idioms>)
  - T. Bray, *The JavaScript Object Notation (JSON) Data Interchange Format*, IETF RFC 8259 (<https://datatracker.ietf.org/doc/html/rfc8259>)
- **Scope:** CSSOM identifier/string escaping and compact RFC 8259 AST/token/selector JSON export via Blood `std.json.Writer`.

## Trademarks

W3C and CSS are trademarks of the World Wide Web Consortium. This package is an independent clean-room library and is not affiliated with, sponsored by, or endorsed by W3C.
