## 2026-05-25 - [Missing Controller Authentication]
**Vulnerability:** The CustomerController was missing the `auth` middleware, exposing sensitive customer data and contracts to unauthenticated users.
**Learning:** The application architecture applies authentication inconsistently inside individual controller constructors rather than grouping protected routes using a router middleware group in `routes/web.php`. This pattern makes it very easy to accidentally forget adding `auth` to a newly created controller, exposing it.
**Prevention:** Consider migrating route declarations in `routes/web.php` to use `Route::middleware('auth')->group(function () { ... });` for all protected routes, providing a centralized default-deny pattern.
