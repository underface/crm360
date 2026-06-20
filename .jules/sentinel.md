## 2024-06-20 - Missing Authentication Middleware in Controllers
**Vulnerability:** `CustomerController` was completely missing the `$this->middleware('auth');` call in its constructor, exposing sensitive customer data and operations to unauthenticated users.
**Learning:** This legacy application applies authentication inconsistently inside individual controller constructors rather than centrally in `routes/web.php`. This pattern makes it very easy to accidentally create unprotected endpoints when adding new controllers.
**Prevention:** Ensure all new controllers include `$this->middleware('auth');` in their constructor, or consider refactoring routing to apply the `auth` middleware via route groups in `routes/web.php`.
