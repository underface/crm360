## 2024-06-18 - Missing Authentication in Controllers
**Vulnerability:** The CustomerController was missing the auth middleware, exposing sensitive customer data publicly.
**Learning:** Authentication is applied inconsistently within controller constructors in this legacy application.
**Prevention:** Verify routing and controller constructors to ensure all endpoints have authentication middleware applied properly.