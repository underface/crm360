## 2024-07-03 - Missing Authentication on Customer Controller
**Vulnerability:** The CustomerController was missing authentication checks, allowing unauthenticated users to access sensitive customer data and contract information.
**Learning:** Authentication is applied inconsistently within individual controller constructors (e.g., using `$this->middleware('auth');`) rather than centrally in the route definitions. This pattern increases the risk of new controllers inadvertently exposing protected endpoints.
**Prevention:** Consider grouping routes that require authentication under an `auth` middleware group in `routes/web.php` to ensure consistent and centralized access control. For now, always verify authentication is correctly implemented in new or existing controllers.
