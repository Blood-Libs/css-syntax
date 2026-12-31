# Changelog

All notable changes to `css_syntax` will be documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Single-Pass Unified `view str` Streaming Parser (`parser.blood`):** Eliminated intermediate `Vec<SpannedToken>`, top-level `Vec<ComponentValue>`, `raw_prelude` copies, top-level `SimpleBlock` deep clones, and dual `src`/`bytes` aliasing in `parse_stylesheet*` and `parse_component_values*`. Unified block, function, and prelude parsing into an inlined 256-byte LUT `stream_cv_loop` with local register cursor, inlined positive/negative integers & decimals, inlined `--*`/`-*` identifiers, and direct in-place emplacement (zero 72B–96B `sret` copies).
- **Zero-Allocation SSO ASCII Tokenizer (`tokenizer.blood`):** Replaced per-token `std.bytes.Bytes.with_capacity(...)` heap allocations and per-byte `decode_preprocessed` calls with 256-byte dispatch/ident LUTs (`TOK_BYTE_CLASS`, `IDENT_BYTE_LUT`), 2-op ASCII stop checks (`is_slow_ident_stop`), zero-allocation inline SSO string slicing (`src[a..b].to_owned()` for all `<= 23` B idents, numbers, units, hashes, and strings), inline positive/negative integer & decimal numeric parsing (avoiding `std.num.parse_f64_bytes` on standard CSS numbers), and raw-byte comment skipping.
- **Fused Declaration Extraction & Direct Token Emplacement (`parser.blood`):** Fused declaration head/value/`!important` scanning in `parse_style_block_cv` + `push_declaration_fast` (emplacing `Declaration` directly into `decls` without 72B `sret`), added direct token emplacement (`push_cloned_cv` / `clone_cv_range` / `clone_cv_single`) avoiding 3-level `noinline` retain chains on non-block tokens, compact byte-switched `classify_at_rule` with `@cold` rare fallback, and right-sized AST `Vec` capacities. All 8 hot parser/tokenizer functions verify `379 proved, 0 checked (100.0% loop-proved)` under `blood profile --prove`.

## [0.1.0] - 2026-12-30

### Added
- **W3C CSS Syntax Module Level 3 Tokenizer (`token.blood`, `tokenizer.blood`, `error.blood`):**
  - On-the-fly §3.3 input preprocessing (`\r\n`/`\r`/`\f` → `\n`, `\0`/invalid UTF-8 → U+FFFD) preserving exact original-input byte spans, plus `preprocess_css` / `preprocess_css_bytes`.
  - All 24 official `CssToken` variants with CSS escapes (§4.3.7), comments (`/* ... */` + `/*! ... */` license capture), strings with line continuation, quoted/unquoted `url(...)`, scientific numbers, `Cdo`/`Cdc`, and CSSOM §2.1 token serialization.
  - Zero-allocation `is_valid_css_ident` and `is_valid_custom_property` verified under `@budget(max_heap_allocs: 0)`.
- **W3C CSS Syntax Level 3 & CSS Nesting Level 1 Parser (`ast.blood`, `parser.blood`):**
  - `Stylesheet`, `Rule` (`QualifiedRule`, `AtRule`), `Declaration` (case-insensitive `!important`), `ComponentValue`, `SimpleBlock`, `FunctionBlock`.
  - Tolerant error recovery with `Vec<CssWarning>`, dedicated handling for `@media`, `@supports`, `@layer`, `@keyframes`, `@container`, `@font-face`, `@import`, `@charset`, `@page`, `@property`, CSS Nesting `&` and nested rules, and `max_depth = 64` guard.
- **W3C Selectors Level 4 Parser & Specificity Engine (`selector.blood`):**
  - Full selector grammar (`SelectorList`, `ComplexSelector`, `CompoundSelector`, `Combinator`, `SimpleSelector` with all 7 attribute operators + `i`/`s` flags + namespaces, `:is`, `:where`, `:not`, `:has`, `:nth-child(An+B [of S])`, `::before`/`::after`/`::part`/`::slotted`, `&`).
  - Zero-allocation `parse_an_plus_b` (`@budget(max_heap_allocs: 0)`) and 1-based `AnPlusB.matches`.
  - Exact W3C Selectors Level 4 §16 `Specificity { a, b, c }` (`@derive(Copy, Eq, Ord, Hash, Show)`).
- **Minifier, Pretty Formatter, JSON Exporter & Custom Properties Resolver (`minify.blood`, `vars.blood`):**
  - Strictly idempotent `minify_css` / `minify_css_with_options`, `format_css`, `format_component_values`, and RFC 8259 JSON export (`to_json`, `tokens_to_json`, `selector_list_to_json`) via `std.json.Writer`.
  - `VarMap` (`std.SecureMap`-backed) and `resolve_custom_properties` / `resolve_custom_properties_with_report` implementing W3C CSS Custom Properties Level 1 recursion, nested fallbacks, `!important`/`initial`/`inherit`, cycle detection, and billion-laughs expansion bounds.
- **Test & Verification Suite:**
  - Deep unit tests across all modules, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property & arbitrary `[u8]` fuzz tests.
