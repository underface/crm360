## 2024-05-18 - Missing Authentication on Sensitive Endpoints
**Vulnerability:** The CustomerController was missing the `auth` middleware, exposing sensitive customer and contract data to unauthenticated users.
**Learning:** Authentication is inconsistently applied in individual controller constructors rather than centrally grouped in routes. This architectural pattern increases the risk of exposing protected endpoints if a controller constructor omits the middleware.
**Prevention:** Consider refactoring authentication application to `routes/web.php` for centralized control, or ensure every controller has strict middleware application in its constructor.
