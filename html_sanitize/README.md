# html_sanitize

Fast, formally verified zero-XSS HTML5 escaping, URL-scheme allowlisting, safe-subset tag gating, tag stripping, and allowlist-based HTML sanitization. Every public function proved equal to exact mathematical specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved against exact byte-list specifications |
| Axioms / proof holes | **0 / 0** |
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

Exact byte-slice equality and prefix matching, strict HTML entity escaping, URL-scheme allowlisting (https, http, mailto, root-relative, fragment), 20-tag safe HTML subset, dangerous-attribute gate (empty, style, srcdoc, formaction, on*), and end-to-end state-machine tag stripping.

| Function | Proven property |
|---|---|
| `escape_html_text(input) -> Vec<u8>` | equals `escape_html_spec input`: exact HTML5 entity escape (`&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;`, `'` → `&#x27;`) |
| `escape_html_attr(input) -> Vec<u8>` | equals `escape_html_spec input`: same escaping for quoted attribute values |
| `is_safe_url_scheme(url) -> bool` | equals `is_safe_url_scheme_spec url`: non-empty, no control/space/DEL, and starts with `https://`, `http://`, `mailto:`, `/`, `#`, or relative path with no `:` before `/` |
| `is_allowed_tag(tag_lower) -> bool` | equals `is_allowed_tag_spec tag_lower`: exact 20-tag safe subset (p, br, b, i, em, strong, code, pre, ul, ol, li, a, blockquote, h1-h6, span) |
| `is_dangerous_attr(attr_lower) -> bool` | equals `is_dangerous_attr_spec attr_lower`: empty, `style`, `srcdoc`, `formaction`, or `on*` event handler |
| `strip_all_tags(input) -> Vec<u8>` | equals `strip_tags_spec false input`: drops all `<...>` tags (and unterminated `<...`), escapes residual text |
| `sanitize_html(input) -> Vec<u8>` | proved `all_tags_safe result ≡ true`, text preserved when no `<`, bounded 6× output |

## Usage

```rust
use html_sanitize::{escape_html_text, is_safe_url_scheme, is_allowed_tag, sanitize_html};

// Exact HTML5 escaping
assert_eq!(escape_html_text(b"&"), b"&amp;");
assert_eq!(escape_html_text(b"<script>"), b"&lt;script&gt;");
assert_eq!(escape_html_text(b"hello"), b"hello");

// URL-scheme allowlist
assert!(is_safe_url_scheme(b"https://example.com"));
assert!(!is_safe_url_scheme(b"javascript:alert(1)"));
assert!(!is_safe_url_scheme(b"data:text/html"));
assert!(is_safe_url_scheme(b"/path/to/page"));

// Safe tag subset
assert!(is_allowed_tag(b"p"));
assert!(is_allowed_tag(b"strong"));
assert!(!is_allowed_tag(b"script"));
assert!(!is_allowed_tag(b"iframe"));

// End-to-end sanitizer
assert_eq!(sanitize_html(b"<script>alert(1)</script>"), b"");
assert_eq!(sanitize_html(b"<p>safe</p>"), b"<p>safe</p>");
assert_eq!(sanitize_html(b"<b onclick=alert(1)>hi</b>"), b"<b>hi</b>");
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```