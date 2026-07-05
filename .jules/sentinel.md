## 2024-07-05 - [XSS vulnerability in manual HTML generation]
**Vulnerability:** XSS vulnerability found in `app/Http/Controllers/HomeController.php` where HTML was manually constructed in a controller and output directly without sanitization.
**Learning:** The application occasionally manual string constructs HTML bypassing Blade template engine which applies output encoding by default, forcing explicit use of `e()` helper logic.
**Prevention:** Always use Blade templates or consistently sanitize user-controlled fields using `e()` when generating inline HTML manually in PHP controllers.
