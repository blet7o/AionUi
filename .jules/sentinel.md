## 2025-02-26 - Hardcoded Cryptographic Secrets
**Vulnerability:** A hardcoded string (`cookie-parser-secret`) was being used as the secret for Express `cookie-parser` middleware.
**Learning:** Hardcoding secrets for middleware like `cookie-parser` exposes session information, allows tampering of signed cookies, and creates severe security holes in the application. This was likely added temporarily for development but merged to production logic.
**Prevention:** Always use environment variables (e.g. `process.env.COOKIE_SECRET`) to pass secrets to cryptographic utilities or middleware, and consider using `crypto.randomBytes(32).toString('hex')` to auto-generate secure secrets as a fallback when none are specified.
