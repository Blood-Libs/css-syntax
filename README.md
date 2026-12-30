# `css_syntax`

Pure Blood `v0.0.26` clean-room implementation of **W3C CSS Syntax Module Level 3**, **W3C Selectors Level 4** (including §16 specificity and `An+B`), **W3C CSS Nesting Module Level 1** (`&`), **W3C CSS Custom Properties Level 1** (`--*` & `var()`), a strictly idempotent **CSS minifier**, a **pretty formatter**, and an **RFC 8259 JSON exporter**.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, **0 external dependencies** (Blood `std` only).
- **Freestanding `wasm32-unknown-unknown`, BIR VM, and native LLVM compatible** — no filesystem, network, clock, or OS assumptions.
- **Zero-allocation `@budget(max_heap_allocs: 0)` hot paths** proven for `is_valid_css_ident`, `is_valid_custom_property`, and `parse_an_plus_b`.
- **HashDoS-safe & DoS-bounded** — `VarMap` backed by `std.SecureMap` (SipHash-1-3), `max_depth = 64` guard against pathological `((((...))))` / `{{{{...}}}}` / `:is(:is(...))` nesting, and expansion budget against billion-laughs `var()` chains.
- **Verified with `std.Tape` property & coverage-guided fuzz tests** — strict `minify_css(minify_css(x)) == minify_css(x)` idempotence, `format_css` ↔ `parse_stylesheet` round-trip, specificity invariants, and trap-free arbitrary `[u8]` fuzzing.

## Installation

```sh
blood pkg add github:Blood-Libs/css-syntax@v0.1.0
```

## Quick Examples

### Tokenization & Stylesheet Parsing (with CSS Nesting & Tolerant Recovery)

```blood
let css: str = """
@media screen and (min-width: 768px) {
    .card {
        padding: 1rem !important;
        &:hover { color: #0070f3; }
    }
}
"""
let res: css_syntax.ParseResult = css_syntax.parse_stylesheet_with_warnings(css)
assert res.warnings.len() == 0u64
assert res.stylesheet.rule_count() == 1u64
assert res.stylesheet.declaration_count() == 2u64

let pretty: str = css_syntax.format_css(res.stylesheet, 2u64)
let json_ast: str = css_syntax.to_json(res.stylesheet)
```

### Selectors Level 4 Parsing, `An+B`, and §16 Specificity

```blood
assert css_syntax.specificity_of("*")? == css_syntax.Specificity.new(0u32, 0u32, 0u32)
assert css_syntax.specificity_of("ul ol+li")? == css_syntax.Specificity.new(0u32, 0u32, 3u32)
assert css_syntax.specificity_of(":where(#a, .b)")? == css_syntax.Specificity.new(0u32, 0u32, 0u32)
assert css_syntax.specificity_of(":is(#a, .b)")? == css_syntax.Specificity.new(1u32, 0u32, 0u32)
assert css_syntax.specificity_of("div:not(.foo, #bar)")? == css_syntax.Specificity.new(1u32, 0u32, 1u32)
assert css_syntax.specificity_of("li:nth-child(2n+1 of .featured)")? == css_syntax.Specificity.new(0u32, 2u32, 1u32)

// Zero-alloc `An+B` parser & matcher
let step: css_syntax.AnPlusB = css_syntax.parse_an_plus_b("2n+1")?
assert step.matches(1i32) && !step.matches(2i32) && step.matches(3i32)
```

### CSS Minifier (Safe for `calc()`, `@keyframes 0%`, License Comments & Descendant Selectors)

```blood
let raw: str = "/*! MIT */ /* note */ a  b > .box { color: #AABBCC; margin: 0px; width: calc(100% - 20px); }"
assert css_syntax.minify_css(raw) == "/*! MIT */a b>.box{color:#abc;margin:0;width:calc(100% - 20px)}"
```

### Custom Properties (`--*`) & `var()` Resolution with Cycle Detection

```blood
let inherited: css_syntax.VarMap = css_syntax.VarMap.from_pairs([("--brand", "#0070f3")])
let decls: Vec<css_syntax.Declaration> = css_syntax.parse_declaration_list(
    "--a: var(--b); --b: var(--a); color: var(--brand); border-color: var(--a, var(--missing, red));"
)
let report: css_syntax.VarResolveResult = css_syntax.resolve_custom_properties_with_report(decls.view_of(), inherited)
assert report.cyclic_vars.len() == 2u64
// `color` -> `#0070f3`; `border-color` falls back to `red` because `--a` is in a cycle!
```

## API Surface

| Module | Key Types & Functions |
|---|---|
| `error.blood` | `Span` (`.new`, `.len`, `.is_empty`, `.merge`), `CssError` (`.format`), `CssWarningKind`, `CssWarning` |
| `token.blood` | `CssToken` (all 24 official W3C §4 variants, `.kind_name`, `.is_whitespace`, `.to_css`), `SpannedToken`, `LicenseComment`, `TokenizeResult`, `push_utf8_scalar`, `write_escaped_ident`, `write_escaped_string`, `write_css_token` |
| `tokenizer.blood` | `preprocess_css`, `preprocess_css_bytes`, `tokenize`, `tokenize_bytes`, `tokenize_with_warnings`, `tokenize_bytes_full`, `is_valid_css_ident` *(0-alloc)*, `is_valid_custom_property` *(0-alloc)* |
| `ast.blood` | `BlockKind`, `SimpleBlock`, `FunctionBlock`, `ComponentValue`, `Declaration`, `Rule`, `Stylesheet`, `ParseResult`, `ParseOptions` |
| `parser.blood` | `DEFAULT_MAX_DEPTH` (`64`), `parse_stylesheet`, `parse_stylesheet_bytes`, `parse_stylesheet_with_warnings`, `parse_stylesheet_with_options`, `parse_stylesheet_bytes_with_options`, `parse_declaration_list`, `parse_component_values`, `parse_component_values_bytes` |
| `selector.blood` | `Specificity` (`@derive(Copy, Eq, Ord, Hash, Show)`), `AnPlusB` (`.matches`, `.format`), `parse_an_plus_b` *(0-alloc)*, `AttrOp`, `Combinator`, `PseudoArg`, `SimpleSelector`, `CompoundSelector`, `ComplexSelectorPart`, `ComplexSelector`, `SelectorList`, `parse_selector_list`, `parse_selector_list_from_values`, `parse_complex_selector`, `specificity_of` |
| `minify.blood` | `MinifyOptions`, `minify_css`, `minify_css_with_options`, `format_css`, `format_component_values`, `write_component_values`, `to_json`, `tokens_to_json`, `selector_list_to_json` |
| `vars.blood` | `MAX_VAR_DEPTH`, `MAX_VAR_EXPANDED_VALUES`, `VarMap` (`std.SecureMap`-backed), `VarResolveResult`, `resolve_custom_properties`, `resolve_custom_properties_with_report` |

## W3C Specification Coverage

| Specification | Coverage | Verification |
|---|---|---|
| **W3C CSS Syntax Module Level 3** (§3.3, §4, §5, §6, §9) | **100% core** — all 24 official tokens, §3.3 preprocessing with exact original spans, §4.3.7 escapes, comments, strings, quoted/unquoted `url(...)`, scientific numbers, tolerant §5 recovery + warnings, `@media`/`@supports`/`@layer`/`@keyframes`/`@container`/`@font-face`/`@import`/`@charset`/`@page`/`@property`, `!important`, `max_depth = 64` guard, §6 `An+B`, §9 token separation | Unit tests + `@budget(max_heap_allocs: 0)` proofs + `std.Tape` round-trip & raw `[u8]` fuzzing |
| **W3C Selectors Level 4** (Grammar & §16 Specificity) | **100% core** — universal, type, namespace (`ns\|el`, `*\|*`), ID, class, all 7 attribute operators + `i`/`s` flags, all 4 combinators + relative `:has(...)`, forgiving `:is(...)`/`:where(...)`, strict `:not(...)`, `:nth-child(An+B [of S])`, `:nth-of-type`, `::before`/`::after`/`::part`/`::slotted`, legacy `:before`/`:after`, exact §16 `(a, b, c)` ordering | All official W3C §16 specificity vectors + `An+B` matrix + `std.Tape` consistency properties |
| **W3C CSS Custom Properties Level 1** (`--*` & `var()`) | **100% core** — `--*` validation (excluding reserved `--`), scoped inheritance via `VarMap`, `!important` cascade, `initial`/`inherit`, recursive `var()` & nested fallbacks, substitution inside functions/blocks, §3 cycle detection & guaranteed-invalid propagation, billion-laughs expansion cap | Chains, nested fallbacks, self/mutual/3-node cycles, `initial`/`inherit`, expansion bomb tests |
| **W3C CSS Nesting Level 1** (`&`) | **100% core** — `&` selector, nested qualified rules (`&:hover`, `a:hover`), nested conditional `@`-rules with mixed declarations + nested rules, `specificity_with_parent` | Nested style & at-rule tests + specificity inheritance tests |

## Known Limitations & Scope Notes

- **Property Value Grammar & Layout Cascade:** This package covers CSS syntax, selectors, specificity, minification/formatting, and custom property substitution. Full browser DOM selector matching, cascade inheritance trees across DOM nodes, and per-property CSS Values & Units grammar validation (e.g. validating `grid-template-areas` or computing `calc()` arithmetic) are intentionally outside scope.
- **Zero-Unit Minification Safety:** By design, `minify_css` only strips units from zero length dimensions (`0px`, `0em`, `0rem`, etc.) outside `calc()`/`min()`/`max()`/`clamp()` and custom properties, keeping `0%`, `0s`, `0ms`, `0deg`, `0fr` intact to avoid breaking animations, gradients, and grid tracks.
- **Color Optimization Scope:** Hex colors are shortened (`#aabbcc` → `#abc`, `#aabbccdd` → `#abcd`) in declaration values without rewriting named colors (`white` ↔ `#fff`) or converting `rgb()`/`hsl()` spaces.

## License

Licensed under the **MIT License** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
