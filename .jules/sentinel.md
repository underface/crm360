## 2024-05-15 - Missing Authentication on CustomerController
**Vulnerability:** The CustomerController (and potentially other controllers) was missing authentication middleware, exposing sensitive customer data and contracts.
**Learning:** Authentication in this application is applied inconsistently inside individual controller constructors rather than being centrally grouped in `routes/web.php`.
**Prevention:** Whenever creating or auditing controllers, always verify that `$this->middleware('auth');` is present in the constructor, or refactor routes to use route groups with the auth middleware.
