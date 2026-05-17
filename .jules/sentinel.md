## 2024-05-20 - Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded string (`'cookie-parser-secret'`) was used as the secret for the `cookie-parser` Express middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets allow attackers to forge signed cookies, potentially leading to session hijacking or authentication bypass if signed cookies are used for authentication. This pattern indicates a lack of dynamic secret management for critical middleware components.
**Prevention:** Always use environment variables for cryptographic secrets (e.g., `process.env.COOKIE_SECRET`). Provide a secure, randomly generated fallback (using `crypto.randomBytes`) for local development or when the environment variable is not explicitly set, ensuring unique secrets per session.
