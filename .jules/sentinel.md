## 2024-05-15 - Remove hardcoded cookie-parser secret
**Vulnerability:** Found a hardcoded string `'cookie-parser-secret'` used for initializing the `cookie-parser` middleware in the Express application.
**Learning:** Hardcoded cryptographic secrets allow an attacker with source code access to forge or manipulate signed session cookies, bypassing authentication or other security mechanisms.
**Prevention:** Always use environment variables (e.g., `process.env.COOKIE_SECRET`) with a secure fallback (e.g., `crypto.randomBytes()`) for initializing cryptographic middleware.
