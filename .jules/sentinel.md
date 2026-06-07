## 2024-06-07 - Inconsistent Authentication Implementation

**Vulnerability:** Found `CustomerController` endpoints exposed without authentication, while other controllers like `ContractController` and `HomeController` correctly protected their routes.
**Learning:** Authentication in this application is inconsistently applied inside individual controller constructors (e.g., using `$this->middleware('auth');`) rather than being centrally grouped in `routes/web.php`. This architectural pattern requires careful verification when auditing or creating controllers to prevent accidental exposure of protected endpoints.
**Prevention:** When adding or auditing a controller, always check for the `$this->middleware('auth');` constructor call if its routes are not grouped under auth middleware in `routes/web.php`. Consider refactoring route definitions to centrally apply auth middleware in `routes/web.php` for better visibility and security.
