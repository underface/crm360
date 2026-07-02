## 2024-05-15 - Missing Authentication on Sensitive Customer Endpoints
**Vulnerability:** The CustomerController was missing the `$this->middleware('auth');` constructor, leaving endpoints that access sensitive customer data publicly accessible.
**Learning:** In this application, authentication is often applied inside individual controller constructors rather than being centrally grouped in `routes/web.php`. This pattern makes it easy to accidentally expose protected endpoints when creating new controllers.
**Prevention:** When creating or modifying controllers, always verify that appropriate authentication middleware is present in the constructor, or consider grouping routes under an auth middleware in `routes/web.php`.
