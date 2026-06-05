## 2026-06-05 - Inconsistent Authentication Implementation
**Vulnerability:** Missing authentication on CustomerController exposing sensitive customer records and contracts.
**Learning:** The application applies authentication inside individual controller constructors (e.g. `$this->middleware('auth');`) rather than centrally in `routes/web.php` route groups. This decentralized approach makes it easy to forget authentication on new or existing controllers.
**Prevention:** Consider refactoring authentication to route-level middleware groups in `routes/web.php` or implement a standard base controller for authenticated routes to ensure default-deny posture.
