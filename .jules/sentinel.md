## 2026-06-25 - [XSS via Manual HTML Construction]
**Vulnerability:** [Cross-Site Scripting (XSS) in HomeController::testget via unescaped database output]
**Learning:** [The application sometimes manually constructs HTML strings in controllers instead of using Blade templates, bypassing Blade's automatic escaping.]
**Prevention:** [Always use Laravel's `e()` helper function to escape output when manually constructing HTML in controllers, or refactor to use Blade templates.]
