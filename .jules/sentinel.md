## 2024-05-14 - [Missing Authentication Middleware]
**Vulnerability:** Missing authentication on `CustomerController`. Endpoints were accessible to unauthenticated users.
**Learning:** In this legacy Laravel codebase, authentication middleware is applied individually in controller constructors rather than via route groups in `routes/web.php`. This makes it easy to forget and expose new controllers.
**Prevention:** Whenever creating or auditing a controller, always verify if it has `public function __construct() { $this->middleware('auth'); }` unless it is explicitly meant to be public.
