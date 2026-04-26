## 2024-05-21 - Hardcoded cookie-parser secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') being used for the cookie-parser middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets can lead to predictable signed cookies, allowing attackers to forge cookies or manipulate session data if signed cookies are relied upon for security/auth state.
**Prevention:** Always use securely generated random secrets or environment variables for signing cookies, similar to how CSRF and JWT secrets are handled.
