## 2024-05-24 - Hardcoded cookie-parser secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') used as the secret for Express `cookie-parser` middleware.
**Learning:** Hardcoding cryptographic secrets in source code allows anyone with access to the code (e.g., via a public repository) to forge signed cookies, bypassing intended security protections.
**Prevention:** Always use environment variables for secrets, with a randomly generated fallback (using `crypto.randomBytes`) for local development or when the environment variable is not provided, ensuring secrets are unique per environment/session.
