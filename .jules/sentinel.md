## 2025-05-20 - Hardcoded cookie-parser secret removed
**Vulnerability:** Found a hardcoded string `'cookie-parser-secret'` being used as the secret for the Express `cookie-parser` middleware.
**Learning:** Hardcoded cryptographic secrets allow an attacker with source code access or knowledge of the default value to forge cookies, potentially bypassing authentication or security mechanisms.
**Prevention:** Always use environment variables for secrets, with securely generated random fallback values (e.g., via `crypto.randomBytes`) for local testing.
