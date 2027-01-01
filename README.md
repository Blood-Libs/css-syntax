# `css_syntax`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/css-syntax/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/css-syntax/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/css-syntax@v0.2.0 --name css_syntax`
> **Docs & Benchmarks:** [blood-libs.github.io/css-syntax/](https://blood-libs.github.io/css-syntax/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.035 ms | 0.536 ms | Rust 1.93× faster |
| WASM32 `Oz` gz | 46.7 KiB | 23.5 KiB | +98% |
| Native ELF / RSS | 253.9 KiB / 2408 KiB | 337.7 KiB / 2620 KiB | -25% ELF |
| LLVM Tests | 38/38 passed (1.71s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` clean-room implementation of **W3C CSS Syntax Module Level 3**, **W3C Selectors Level 4** (including §16 specificity and `An+B`), **W3C CSS Nesting Module Level 1** (`&`), **W3C CSS Custom Properties Level 1** (`--*` & `var()`), a strictly idempotent **CSS minifier**, a **pretty formatter**, and an **RFC 8259 JSON exporter**.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, **0 external dependencies** (Blood `std` only).
- **Freestanding `wasm32-unknown-unknown`, BIR VM, and native LLVM compatible** — no filesystem, network, clock, or OS assumptions.
- **Zero-allocation `@budget(max_heap_allocs: 0)` hot paths** proven for `is_valid_css_ident`, `is_valid_custom_property`, and `parse_an_plus_b`.
- **HashDoS-safe & DoS-bounded** — `VarMap` backed by `std.SecureMap` (SipHash-1-3), `max_depth = 64` guard against pathological `((((...))))` / `{{{{...}}}}` / `:is(:is(...))` nesting, and expansion budget against billion-laughs `var()` chains.
- **Verified with `std.Tape` property & coverage-guided fuzz tests** — strict `minify_css(minify_css(x)) == minify_css(x)` idempotence, `format_css` ↔ `parse_stylesheet` round-trip, specificity invariants, and trap-free arbitrary `[u8]` fuzzing.

## Installation

```sh
blood pkg add github:Blood-Libs/css-syntax@v0.2.0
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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `cssparser` 0.38.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`17192694448954466934`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 94-css-syntax Benchmark Workload (W3C CSS Syntax Level 3 Stylesheet, At-Rule, Declaration & Token Parse)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.035 ms/call | 0.536 ms/call | Rust 1.93× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2408 KiB | 2620 KiB | -8% |
| **Native ELF binary** (stripped release) | 253.9 KiB | 337.7 KiB | -25% |
| **Release build time** (cold) | 2.4s | 4.6s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.380 ms/call | 0.779 ms/call | Rust 1.77× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 137.8 KiB / **56.4 KiB** | 70.6 KiB / 25.5 KiB | +122% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 95.5 KiB / **46.7 KiB** | 55.7 KiB / 23.5 KiB | +98% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=38 executed=38 passed=38 failed=0 skipped=0 refused=0` (1.71s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.93×** natively (`1.035 ms` vs `0.536 ms`) and Rust leads **1.77×** in WASM32 (+98% `Oz` gz), with `0 unsafe`, `caps: []`, -25% native ELF, and -8% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the **MIT License** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
