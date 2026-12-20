# html_sanitize

Formally verified zero-XSS HTML escaping, URL-scheme allowlisting, safe-subset tag gating, tag stripping, and allowlist-based HTML sanitization. All 7 public functions are `#[total]` and proved byte-for-byte equal to the exact mathematical specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (7/7)** — every public function proved equal to its exact spec |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 7 tests passed) |
| Proof mutation kill rate | **100%** (10/10 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; all functions `#[total]` |

## Install

```sh
maraca add html_sanitize
```

```toml
[dependencies]
html_sanitize = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `escape_html_text(input: &[u8]) -> Vec<u8>` | ≡ `escape_html_spec input`: exact entity escape (`&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;`, `'` → `&#x27;`) |
| `escape_html_attr(input: &[u8]) -> Vec<u8>` | ≡ `escape_html_spec input`: same escaping for quoted attribute values |
| `is_safe_url_scheme(url: &[u8]) -> bool` | ≡ `is_safe_url_scheme_spec url`: non-empty, no control/space/DEL, allowlisted scheme (`https://`, `http://`, `mailto:`, `/`, `#`, or relative path with no `:` before `/`) |
| `is_allowed_tag(tag_lower: &[u8]) -> bool` | ≡ `is_allowed_tag_spec`: exact 20-tag safe subset (p, br, b, i, em, strong, code, pre, ul, ol, li, a, blockquote, h1–h6, span) |
| `is_dangerous_attr(attr_lower: &[u8]) -> bool` | ≡ `is_dangerous_attr_spec`: empty, `style`, `srcdoc`, `formaction`, or `on*` event handler |
| `strip_all_tags(input: &[u8]) -> Vec<u8>` | ≡ `strip_tags_spec false input`: drops all `<...>` tags (and unterminated tails), escapes residual text |
| `sanitize_html(input: &[u8]) -> Vec<u8>` | proved `all_tags_safe result`; text preserved when no `<`; empty-in → empty-out; `length result ≤ 6 * length input` |

## Usage

```rust
use html_sanitize::{escape_html_text, is_allowed_tag, is_safe_url_scheme, sanitize_html};

assert_eq!(escape_html_text(b"<script>"), b"&lt;script&gt;");
assert!(is_safe_url_scheme(b"https://example.com"));
assert!(!is_safe_url_scheme(b"javascript:alert(1)"));
assert!(is_allowed_tag(b"strong"));
assert!(!is_allowed_tag(b"iframe"));

assert_eq!(sanitize_html(b"<script>alert(1)</script>"), b"");
assert_eq!(sanitize_html(b"<p>safe</p>"), b"<p>safe</p>");
assert_eq!(sanitize_html(b"<b onclick=alert(1)>hi</b>"), b"<b>hi</b>");
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (7/7), 0 axioms, 0 holes, 10/10 mutants killed
maraca verify           # VERIFIED ✔ — 7 tests passed, 0 proof holes
```