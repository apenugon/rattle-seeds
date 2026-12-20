# `html_sanitize`

Fast, zero-dependency, **100% mathematically spec-verified (`7/7 full_spec`)** HTML5 escaping, URL-scheme allowlisting, safe-subset tag gating, tag stripping, and allowlist-based HTML sanitization for Rattle.

## What Is Formally Proved (`0` axioms, `0` proof holes)

Every public function is `#[total]` (memory-safe, panic-free, terminating) and proved against exact value-level specifications in `specs/Lib.antt` with structural induction lemmas in `proofs/Lib.antt`:

| Function | Machine-Checked Theorem |
|---|---|
| `escape_html_text` | `result ≡ escape_html_spec input` (exact byte-by-byte HTML5 entity encoding for `&`, `<`, `>`, `"`, `'`) |
| `escape_html_attr` | `result ≡ escape_html_spec input` (exact attribute-value entity encoding) |
| `is_safe_url_scheme` | `result ≡ is_safe_url_scheme_spec url` (exact biconditional: non-empty, zero ASCII control/whitespace/DEL bytes, allowlisted `https://`/`http://`/`mailto:`/`/`/`#` or colon-free relative path) |
| `is_allowed_tag` | `result ≡ is_allowed_tag_spec tag_lower` (exact 20-tag safe HTML subset allowlist) |
| `is_dangerous_attr` | `result ≡ is_dangerous_attr_spec attr_lower` (exact biconditional rejecting empty, `style`, `srcdoc`, `formaction`, and all `on*` event handlers) |
| `strip_all_tags` | `result ≡ strip_tags_spec false input` (exact tag-stripping state machine + escaping of residual text) |
| `sanitize_html` | **`all_tags_safe result ≡ true`** (end-to-end 2-state HTML safety automaton proving every `<` opens a closed, well-formed tag in the 20-tag allowlist with zero stray `>`, nested `<`, or unclosed `<` — making `<script>`, `<style>`, `<iframe>`, `<svg>`, and `<img>` mathematically impossible in output) **AND** `no_lt input ≡ true → result ≡ escape_html_spec input` |

## Usage

```toml
[dependencies]
html_sanitize = "0.1.0"
```

```rust
use html_sanitize::{escape_html_text, is_safe_url_scheme, sanitize_html};

let safe_text = escape_html_text(b"<script>alert(1)</script>");
assert!(!is_safe_url_scheme(b"javascript:alert(1)"));
let clean = sanitize_html(b"<p>Hello <script>evil()</script><b>world</b></p>");
```

## License

Apache-2.0
