## 2025-02-28 - Hardcoded Cookie Secret
**Vulnerability:** A hardcoded cookie-parser secret (`'cookie-parser-secret'`) was used in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets compromise the security of signed cookies across all deployments, allowing attackers to forge or tamper with session/cookie data.
**Prevention:** Use an environment variable (`COOKIE_SECRET`) with a cryptographically secure random fallback generated at runtime (`crypto.randomBytes`) for secrets.
