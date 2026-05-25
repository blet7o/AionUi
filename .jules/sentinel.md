
## 2025-05-25 - [CRITICAL] Fix Hardcoded Cookie Secret
**Vulnerability:** The cookie-parser middleware was configured with a hardcoded string `cookie-parser-secret`.
**Learning:** Hardcoded secrets in middleware configurations (even standard ones like cookie-parser) compromise session integrity and can allow attackers to forge signed cookies. The codebase already had a dynamic secret generator for CSRF (`getCsrfSecret`), but it wasn't extended to cookies.
**Prevention:** Always use environment variables for cryptographic secrets with secure fallback mechanisms (like `crypto.randomBytes`) for local development, ensuring no static secrets are ever committed to the repository.
