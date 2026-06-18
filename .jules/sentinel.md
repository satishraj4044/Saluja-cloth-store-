## 2026-06-13 - [Fixed XSS in Staff Search]
**Vulnerability:** User-controlled input from the search bar was directly injected into `stats.innerHTML` and `res.innerHTML` without sanitization. An attacker could execute arbitrary JavaScript by entering a payload like `</span><img src=x onerror=alert(1)>`.
**Learning:** Even simple search result count displays or "no results" messages can be XSS vectors if they reflect the user's query directly into the DOM using `innerHTML`.
**Prevention:** Always use text-only methods like `textContent` for reflecting user input, or use a robust escaping function like `_esc()` before injecting into `innerHTML`.

## 2026-06-17 - [Fixed XSS in Login Autocomplete]
**Vulnerability:** Saved login credentials (username/password) from localStorage were directly interpolated into HTML event handler attributes (`onmousedown`) and `innerHTML`. An attacker with access to localStorage (e.g., via a previous XSS or malicious physical access) could execute arbitrary JavaScript by saving a malicious credential.
**Learning:** HTML attributes like `onmousedown` decode entities before execution, so simple escaping isn't enough if the data is injected into a string literal within the attribute.
**Prevention:** Use `data-*` attributes to store data and retrieve it using `getAttribute()` within the event handler. Always escape data when injecting into `innerHTML` even if it's "system" data like saved logins.

## 2026-06-18 - [Fixed XSS in Advance Notes and Calendar Remarks]
**Vulnerability:** User-provided advance notes and attendance remarks were directly injected into the DOM via `innerHTML` without sanitization. An attacker could execute arbitrary JavaScript by entering a malicious note like `Reason <img src=x onerror=alert(1)>`.
**Learning:** Notes and remarks are often overlooked as "internal" text, but since they are user-controlled, they must be treated as untrusted input.
**Prevention:** Wrap all user-controllable strings with a sanitization function like `_esc()` before rendering via `innerHTML` or setting attributes like `title`.
