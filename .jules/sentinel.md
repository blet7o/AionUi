## 2024-05-19 - Hardcoded Cookie Parser Secret
**Vulnerability:** The Express `cookie-parser` middleware was initialized with a hardcoded secret (`'cookie-parser-secret'`) in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets allow an attacker to sign and verify session cookies, potentially leading to session hijacking and authentication bypass. In Express, this means forged cookies could be accepted as valid.
**Prevention:** Never hardcode secrets. Always use environment variables (e.g., `process.env.COOKIE_SECRET`) and provide a secure, randomized fallback using `crypto.randomBytes(32).toString('hex')` to ensure secrets are unique per environment or session.
