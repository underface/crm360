## 2024-05-24 - [Critical] Inconsistent Authentication Protection Pattern
**Vulnerability:** Missing authentication on Customer endpoints allowing unauthorized public access to sensitive customer data.
**Learning:** Authentication in this Laravel application is applied inconsistently inside individual controller constructors (e.g., `$this->middleware('auth');`) rather than being centrally grouped in `routes/web.php`. This architectural pattern makes it easy to forget protecting new controllers or endpoints.
**Prevention:** Always verify authentication implementation when auditing or creating controllers in this codebase. Consider moving authentication logic to route groups in `routes/web.php` for centralized protection.
