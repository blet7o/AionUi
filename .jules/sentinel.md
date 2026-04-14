## 2026-04-14 - Hardcoded Cookie Secret
**Vulnerability:** Found a hardcoded `cookie-parser-secret` string used as the cookie parser middleware secret.
**Learning:** Default boilerplate configuration often leaves hardcoded secrets in place. Similar to the `CSRF_SECRET` implementation, secrets should be dynamically generated or loaded from environment variables to prevent session/cookie forgery.
**Prevention:** Implement a fallback mechanism using `crypto.randomBytes(32).toString('hex')` if the `COOKIE_SECRET` environment variable is not defined, ensuring out-of-the-box deployments do not rely on hardcoded static secrets.
