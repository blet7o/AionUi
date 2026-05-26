
## 2025-05-26 - Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') being used as the secret for the `cookie-parser` middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets in middleware configurations can lead to predictable and easily forgeable signed cookies, posing a significant security risk for session management and related features.
**Prevention:** Always use environment variables for cryptographic secrets (e.g., `process.env.COOKIE_SECRET`). Implement a fallback to randomly generated secrets (e.g., using `crypto.randomBytes`) for local development or when explicit configuration is missing, ensuring uniqueness per session.
