## 2026-06-13 - [Fixed XSS in Staff Search]
**Vulnerability:** User-controlled input from the search bar was directly injected into `stats.innerHTML` and `res.innerHTML` without sanitization. An attacker could execute arbitrary JavaScript by entering a payload like `</span><img src=x onerror=alert(1)>`.
**Learning:** Even simple search result count displays or "no results" messages can be XSS vectors if they reflect the user's query directly into the DOM using `innerHTML`.
**Prevention:** Always use text-only methods like `textContent` for reflecting user input, or use a robust escaping function like `_esc()` before injecting into `innerHTML`.
