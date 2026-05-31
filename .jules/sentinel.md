## 2025-05-31 - [CRITICAL] Fix Hardcoded Cookie Secret
**Vulnerability:** A hardcoded cookie-parser secret was used directly in `app.use(cookieParser('cookie-parser-secret'))` in `src/webserver/setup.ts`. This allows attackers to forge or manipulate cookies, compromising session integrity or leading to privilege escalation, depending on how cookies are used.
**Learning:** The secret was likely added for quick testing or as a default string and wasn't replaced with an environment-based configuration for production.
**Prevention:** Always use environment variables for cryptographic secrets and secrets used in middleware. Provide a robust fallback, such as `crypto.randomBytes()`, to ensure a unique secret per session if an environment variable is not explicitly set.
