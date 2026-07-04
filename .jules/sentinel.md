## 2026-07-04 - [XSS in Manual HTML Construction]
**Vulnerability:** Cross-Site Scripting (XSS) vulnerability found in `HomeController@testget` where `$comment->comments` was concatenated directly into an HTML string and echoed back to the client.
**Learning:** Bypassing Blade templates and manually constructing HTML in controllers skips Laravel's automatic escaping, requiring developers to manually sanitize output using `e()` or similar.
**Prevention:** Always use Blade templates for rendering HTML or manually escape variables using `e()` when constructing HTML strings in controllers to prevent XSS.
