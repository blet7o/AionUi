## 2025-04-25 - Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded string `'cookie-parser-secret'` used as the secret for the `cookie-parser` middleware.
**Learning:** Hardcoding secrets directly in code, even for seemingly innocuous middleware, exposes the application to potential security risks. If an attacker knows the secret used to sign cookies, they could forge signed cookies, leading to potential authentication bypass or session hijacking.
**Prevention:** Always use dynamically generated secrets or environment variables (e.g., `process.env.COOKIE_SECRET` with a fallback to `crypto.randomBytes(32).toString('hex')`) to ensure unique and secure secrets that are not exposed in the source code.
