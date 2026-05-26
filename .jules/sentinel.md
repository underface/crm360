## 2026-05-26 - [Inconsistent Controller Authentication]
**Vulnerability:** Unprotected endpoints in CustomerController allowing unauthorized access to customer data.
**Learning:** The application applies authentication inconsistently within individual controller constructors (e.g., `$this->middleware('auth');`) instead of grouping protected routes in `routes/web.php`. This architecture makes it easy to forget authentication on newly created or existing controllers.
**Prevention:** During code review or auditing, always verify that sensitive controllers either have the `auth` middleware applied in their constructor or that their corresponding routes are properly grouped under the `auth` middleware in the routing configuration.
