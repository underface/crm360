## 2024-06-10 - Unauthenticated Endpoint in CustomerController
**Vulnerability:** The CustomerController was missing the `auth` middleware in its constructor, leaving sensitive customer data endpoints completely unauthenticated.
**Learning:** Authentication in this application is sometimes applied inconsistently inside individual controller constructors instead of being centrally grouped in `routes/web.php`.
**Prevention:** Always verify that newly created or modified controllers correctly implement the `$this->middleware('auth');` call in their constructor, or migrate to group routing for auth.
