## 2025-05-05 - Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded secret ('cookie-parser-secret') was used for `cookie-parser` middleware.
**Learning:** The application had previously updated the CSRF secret to use an environment variable with a fallback to random generation but missed updating the cookie parser secret alongside it.
**Prevention:** Cryptographic secrets in the application (like session, CSRF, or cookie secrets) must never be hardcoded. They should use environment variables (e.g., `COOKIE_SECRET`) with a `crypto.randomBytes` fallback to ensure unique, secure secrets when not explicitly provided.
