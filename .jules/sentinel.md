## 2026-06-13 - [Remove hardcoded cookie-parser secret]
**Vulnerability:** A hardcoded secret ('cookie-parser-secret') was used for the cookieParser middleware in Express.
**Learning:** Hardcoding cryptographic secrets in source code allows attackers who have access to the codebase to forge signatures or decipher encrypted cookies. This applies to Express middleware like cookie-parser which expects a secure secret.
**Prevention:** Always use environment variables for secrets, with a securely generated random fallback (e.g., `crypto.randomBytes`) for single-session deployments or development environments.
