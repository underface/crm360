## 2024-06-26 - Missing Authentication on Sensitive Endpoints
**Vulnerability:** Missing authentication on endpoints exposing customer data in `CustomerController.php`.
**Learning:** Authentication is applied inconsistently within individual controller constructors rather than being centrally managed. This can lead to unauthenticated access to sensitive data if forgotten.
**Prevention:** Apply authentication middleware centrally in `routes/web.php` for groups of sensitive routes, or consistently ensure `__construct` correctly configures it for all sensitive controllers.
