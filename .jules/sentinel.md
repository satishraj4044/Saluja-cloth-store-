## 2025-05-14 - [XSS in Report Generation and Secure Event Handling Pattern]
**Vulnerability:** Staff names, positions, and photos were injected directly into the DOM using template literals in the `generateReport` function without sanitization. Additionally, report tile `onclick` handlers used direct string interpolation of staff data, which is highly prone to attribute breakout and XSS.
**Learning:** In a monolithic application that uses string-based templating (e.g., `grid.innerHTML = ...`), manual escaping with `_esc()` is easily overlooked. Inline event handlers are particularly dangerous because they bypass simple HTML escaping if the payload contains quotes or parentheses.
**Prevention:**
1. Always wrap user-controlled variables in `_esc()` when using `.innerHTML`.
2. **Secure Event Pattern:** Never interpolate data strings directly into `onclick` or other event handler attributes. Instead, store data in `data-*` attributes (e.g., `data-staffname="${_esc(name)}"`) and retrieve them in the JS function using `element.getAttribute()`. This prevents payload execution even if the attribute value is partially broken.
