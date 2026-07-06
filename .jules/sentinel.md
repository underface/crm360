## 2024-07-06 - Missing Authentication on CustomerController
**Vulnerability:** The CustomerController endpoints were accessible to unauthenticated users, exposing sensitive customer records and contracts.
**Learning:** In this application, authentication is often applied inconsistently inside individual controller constructors (e.g., using `$this->middleware('auth');`) rather than being centrally grouped in `routes/web.php`.
**Prevention:** Always verify that every controller handles its own authentication if the routing logic does not enforce it, and prefer centralizing authentication middleware in `routes/web.php` for consistency.
