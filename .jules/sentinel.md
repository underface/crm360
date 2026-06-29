## 2024-06-29 - [Missing Authentication on Customer Controller]
**Vulnerability:** The CustomerController lacked the `auth` middleware, potentially exposing sensitive customer endpoints to unauthenticated access.
**Learning:** Authentication is inconsistently applied within controllers rather than centralized in `routes/web.php`. Controllers created without the constructor middleware bypass authentication entirely if not protected by route groups.
**Prevention:** Always verify that newly created or modified controllers explicitly apply the `auth` middleware in their constructor or are confirmed to be within protected route groups.
