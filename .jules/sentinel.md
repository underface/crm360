## 2026-06-28 - Missing Controller Authentication
**Vulnerability:** CustomerController lacked authentication middleware, exposing sensitive customer and contract data to unauthenticated users.
**Learning:** Authentication is applied inconsistently via controller constructors instead of route groups in this application, making it easy to forget when creating new controllers.
**Prevention:** Always verify that `$this->middleware('auth');` is present in the constructor of any new or existing controller that handles sensitive data, or consider migrating to route-based middleware.
