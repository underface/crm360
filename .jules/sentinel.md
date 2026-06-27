## 2026-06-27 - Inconsistent Authentication Middleware Application
**Vulnerability:** Missing authentication on CustomerController endpoints, allowing unauthenticated access to customer data.
**Learning:** Authentication in this application is often applied inconsistently inside individual controller constructors (e.g., using `$this->middleware('auth');`) rather than being centrally grouped in `routes/web.php`.
**Prevention:** Always verify if new or existing controllers have the `auth` middleware applied in their constructor, or refactor routing to use route groups with middleware in `routes/web.php` to prevent accidental exposure of protected endpoints.
