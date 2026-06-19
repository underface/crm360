## 2024-05-15 - [XSS Fix]
**Vulnerability:** XSS vulnerability where user comments were manually constructed into an HTML string and echoed in `app/Http/Controllers/HomeController.php`.
**Learning:** Manual HTML string construction in controllers bypasses Blade's automatic escaping, potentially causing XSS vulnerabilities.
**Prevention:** Use Blade templates for constructing views instead of concatenating HTML in controllers. If you must construct HTML in PHP, ensure any dynamic user content is escaped using `e()`.
