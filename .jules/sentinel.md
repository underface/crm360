## 2025-02-13 - Authentication Middleware Inconsistency
**Vulnerability:** The `CustomerController` lacked an authentication check, potentially allowing unauthenticated users to access sensitive customer data and contract details.
**Learning:** This legacy Laravel 5.4 application applies authentication inconsistently inside individual controller constructors (e.g., using `$this->middleware('auth');`) rather than centrally grouping them in `routes/web.php`.
**Prevention:** Always verify if a newly discovered or created controller has the required authentication middleware explicitly added to its constructor, or consider refactoring routing to apply middleware centrally via route groups.
