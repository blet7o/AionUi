## 2025-03-09 - Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') being used to sign cookies in `src/webserver/setup.ts`.
**Learning:** Hardcoded cookie secrets undermine the security of signed cookies, making them predictable and susceptible to tampering or forgery. This is a common gap in express applications relying on `cookie-parser`.
**Prevention:** Always use environment variables (e.g., `process.env.COOKIE_SECRET`) with a high-entropy fallback (e.g., `crypto.randomBytes(32).toString('hex')`) to ensure unique, secure session secrets when not explicitly provided.
