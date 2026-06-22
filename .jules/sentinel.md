## 2024-06-22 - Missing Authentication on CustomerController
**Vulnerability:** The CustomerController endpoints were accessible without authentication because the controller lacked the `auth` middleware assignment in its constructor.
**Learning:** In this application architecture, authentication is enforced at the controller level rather than globally in routes. This pattern increases the risk of new controllers being created without proper authentication.
**Prevention:** Always verify that newly created controllers or existing controllers that expose sensitive data have `$this->middleware('auth');` in their constructor, or move authentication to the route grouping layer.
