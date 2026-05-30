## 2024-05-24 - Missing Authentication on Customer Controller
**Vulnerability:** Missing authentication check on the `CustomerController`, which meant any external user could access the `/customer` endpoints and potentially view sensitive data.
**Learning:** Authentication is inconsistently applied across controllers in this legacy application. Some use constructor middleware (`$this->middleware('auth');`), while others omit it.
**Prevention:** Apply authentication middleware centrally in `routes/web.php` for resource groups, rather than relying on individual controller constructors.
