## 2025-06-26 - [CRITICAL] Fix Hardcoded Cookie Secret
**Vulnerability:** A hardcoded string ('cookie-parser-secret') was used for the `cookie-parser` middleware secret in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets are a critical vulnerability as they allow attackers to bypass security mechanisms or decrypt sensitive data (e.g. session cookies) if the source code is compromised or if it's open source. The application already had a good pattern for the CSRF secret but it wasn't applied to the cookie parser.
**Prevention:** Always use environment variables (e.g., `process.env.COOKIE_SECRET`) combined with a dynamic, cryptographically secure fallback (e.g., `crypto.randomBytes(32).toString('hex')`) for all secrets.
