
## 2024-05-18 - Fix hardcoded cookie-parser secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') used as the secret for the cookie-parser middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets are a critical security vulnerability as they allow attackers to forge or tamper with session cookies. It likely existed because it was left over from initial development or boilerplate code.
**Prevention:** Always use environment variables for cryptographic secrets (like `process.env.COOKIE_SECRET`) and provide a secure, random fallback (e.g., `crypto.randomBytes(32).toString('hex')`) so each application instance has unique secrets when not explicitly configured.
