## 2026-06-30 - Missing Controller-Level Authentication
**Vulnerability:** Missing authentication on sensitive endpoints exposing customer data.
**Learning:** Authentication is often applied inconsistently inside individual controller constructors (e.g., using `$this->middleware('auth');`) rather than being centrally grouped in `routes/web.php`.
**Prevention:** Enforce centralized authentication via route groups in `routes/web.php` or systematically audit all new controllers to verify the `__construct()` method properly implements `$this->middleware('auth');`.
