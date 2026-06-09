
## 2024-06-09 - Manual HTML Construction Escaping
**Vulnerability:** XSS vulnerability in `HomeController::testget` due to unescaped user input (`$comment->comments`) being concatenated directly into an HTML string and echoed.
**Learning:** The application sometimes manually constructs HTML strings in controllers instead of using Blade templates. This bypasses Blade's automatic escaping (`{{ }}`), leaving developers to manually sanitize output.
**Prevention:** Always use Blade templates for rendering HTML. When manual HTML construction is absolutely necessary, manually apply Laravel's `e()` helper function to any user-controlled data before concatenation.
