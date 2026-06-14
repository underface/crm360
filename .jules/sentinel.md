## 2024-05-24 - Missing Authentication Middleware on Controllers
**Vulnerability:** Unauthenticated access to `CustomerController` endpoints, allowing anyone to view customer records.
**Learning:** The project inconsistently applies the `auth` middleware inside controller `__construct` methods rather than defining it globally or through route groups in `routes/web.php`.
**Prevention:** Group authenticated routes together in `routes/web.php` with `Route::middleware('auth')->group(function () { ... });` instead of relying on developers remembering to add the `__construct` method to each controller.
