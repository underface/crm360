## 2026-05-31 - Inconsistent Authentication Pattern
**Vulnerability:** Missing authentication on `CustomerController` endpoints, allowing unauthenticated access to customer data.
**Learning:** Authentication in this application is inconsistently applied inside individual controller constructors rather than being centrally managed via Route Groups (`routes/web.php`).
**Prevention:** When creating or auditing controllers, always verify that `__construct()` includes `$this->middleware('auth');` unless the endpoints are intentionally public. Consider refactoring routes to use a centralized `Route::group(['middleware' => 'auth'], function () { ... });` pattern.
