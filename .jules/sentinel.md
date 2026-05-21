## 2024-05-21 - [Fix Stored XSS in AJAX Controller]
**Vulnerability:** A Stored XSS vulnerability in `HomeController@testget` where database-stored comments were directly concatenated into HTML strings and echoed back via AJAX without sanitization.
**Learning:** Legacy PHP/Laravel applications often build raw HTML strings in controllers instead of using blade templates or returning JSON for frontend rendering. This pattern bypasses Laravel's default blade escaping.
**Prevention:** Always use `e()` or `htmlspecialchars()` when directly echoing dynamic content outside of blade templates, or better yet, return JSON and let the frontend handle DOM creation securely.
