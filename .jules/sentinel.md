## 2025-02-18 - [Hardcoded cookie-parser secret]
**Vulnerability:** The Express `cookie-parser` middleware used a hardcoded secret string (`'cookie-parser-secret'`).
**Learning:** Development defaults for secrets are often committed and left in production by accident, posing a risk of session forgery.
**Prevention:** Use an environment variable for secrets (e.g., `process.env.COOKIE_SECRET`) with a cryptographically secure random fallback (e.g., `crypto.randomBytes(32).toString('hex')`) to ensure unique secrets per session if no explicit secret is provided.
