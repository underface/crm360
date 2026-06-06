## 2024-06-06 - Inconsistent Controller Authentication
**Vulnerability:** Missing authentication on Customer endpoints (`CustomerController`).
**Learning:** In this legacy Laravel 5.4 application, authentication is applied inside individual controller constructors (e.g., `$this->middleware('auth');`) instead of being centrally grouped in `routes/web.php`. This pattern makes it easy to accidentally expose protected endpoints when creating new controllers or if a constructor is forgotten.
**Prevention:** Always verify that newly created controllers or existing controllers without constructors explicitly declare the auth middleware if they are meant to be protected. Alternatively, centralize authentication routing in `routes/web.php`.
