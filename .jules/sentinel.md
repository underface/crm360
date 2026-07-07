
## 2024-05-24 - [XSS via Manual HTML Construction]
**Vulnerability:** Found a Cross-Site Scripting (XSS) vulnerability in `HomeController@testget` where HTML strings were manually constructed and echoed directly to the output without sanitization.
**Learning:** The application occasionally constructs HTML responses within the controller layer rather than using Blade templates. This practice completely bypasses Blade's built-in automatic XSS protection (the `{{ }}` syntax), leaving the output vulnerable if developers forget to manually escape it.
**Prevention:** Always use Laravel's `e()` helper function to manually escape output when constructing HTML strings in PHP code, or better yet, refactor such endpoints to return JSON or use partial Blade templates that handle escaping automatically.
