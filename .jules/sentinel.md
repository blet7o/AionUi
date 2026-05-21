## 2025-02-14 - Hardcoded cookie-parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') used as the secret for the cookie-parser middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets allow attackers to forge signed cookies, bypassing any authentication or integrity checks relying on them. The existing code correctly secured the CSRF token but neglected the underlying cookie parsing mechanism.
**Prevention:** Always use environment variables for cryptographic secrets with a cryptographically secure fallback (e.g., `crypto.randomBytes(32).toString('hex')`) generated at runtime. Ensure security reviews cover all middleware initializations.
