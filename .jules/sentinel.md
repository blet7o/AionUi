## 2025-02-14 - Fix Hardcoded cookie-parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') used as the secret for the cookie-parser middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets allow attackers to forge signed cookies, which can lead to session hijacking if cookies rely on this signature.
**Prevention:** Always use environment variables for application secrets, with a secure cryptographic fallback (e.g., `crypto.randomBytes()`) when appropriate.
