## 2024-05-24 - [Legacy Controller XSS Fix]
**Vulnerability:** Found a Cross-Site Scripting (XSS) vulnerability in `app/Http/Controllers/HomeController.php` where raw comment content and timestamps were concatenated into HTML strings and output directly using `echo`. This HTML string is then rendered by a frontend view using jQuery `.html(data)`, executing any embedded scripts.
**Learning:** Legacy Laravel setups often rely on manual construction of HTML in controllers for AJAX requests, bypassing the automatic escaping provided by Blade templates (`{{ }}`).
**Prevention:** Always use Laravel's `e()` helper function (a wrapper around `htmlspecialchars()`) to sanitize user-provided or database-stored data before incorporating it into raw HTML strings returned from controllers.
