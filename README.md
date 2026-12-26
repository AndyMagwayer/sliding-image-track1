# Static photographic strip

## Diagnose missing attribution glyphs

The Source and tutorial links in [index.html](index.html) include `fa-solid fa-link` and `fa-brands fa-youtube` icon classes, but the page loads only [main.css](main.css), not an icon font. The link text is still present; check the missing glyph dependency separately from the links' URLs. Use a permitted icon resource or leave the text-only controls in a reuse.
