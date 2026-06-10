## 2025-05-14 - [XSS in Report Generation and Secure Event Handling Pattern]
**Vulnerability:** Staff names, positions, and photos were injected directly into the DOM using template literals in the `generateReport` function without sanitization. Additionally, report tile `onclick` handlers used direct string interpolation of staff data, which is highly prone to attribute breakout and XSS.
**Learning:** In a monolithic application that uses string-based templating (e.g., `grid.innerHTML = ...`), manual escaping with `_esc()` is easily overlooked. Inline event handlers are particularly dangerous because they bypass simple HTML escaping if the payload contains quotes or parentheses.
**Prevention:**
1. Always wrap user-controlled variables in `_esc()` when using `.innerHTML`.
2. **Secure Event Pattern:** Never interpolate data strings directly into `onclick` or other event handler attributes. Instead, store data in `data-*` attributes (e.g., `data-staffname="${_esc(name)}"`) and retrieve them in the JS function using `element.getAttribute()`. This prevents payload execution even if the attribute value is partially broken.

## 2026-06-10 - [XSS in Search and Login Autocomplete]
**Vulnerability:** The search query `q` was rendered directly into the DOM using `innerHTML` in both success and error states of the staff search feature. Additionally, login autocomplete suggestions (`af-item`) used direct string interpolation in `onmousedown` and `afRemove` handlers, and `a.note` in the advance list was not sanitized.
**Learning:** Even if data is intended to be simple text (like a search query or a note), rendering it via `innerHTML` without sanitization allows for XSS. The "Secure Event Pattern" should be consistently applied to all features that generate dynamic UI with event handlers.
**Prevention:**
1. Sanitize all user-controlled variables using `_esc()` before including them in HTML strings.
2. For event handlers on dynamically generated elements, pass `this` to the handler and retrieve data from `data-*` attributes.
