## 2025-06-03 - Fix Hardcoded Cookie Secret
**Vulnerability:** The Express `cookie-parser` middleware was initialized with a hardcoded, static string (`'cookie-parser-secret'`).
**Learning:** Hardcoding cryptographic secrets in source code allows anyone with access to the code to forge or tamper with signed cookies, completely bypassing their integrity protection.
**Prevention:** Always use environment variables (e.g., `process.env.COOKIE_SECRET`) for cryptographic secrets, and provide a secure, randomly generated fallback (`crypto.randomBytes`) for development/session scope to ensure secrets are unique and unpredictable.
