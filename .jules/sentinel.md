## 2025-05-18 - [CRITICAL] Hardcoded cookie-parser secret
**Vulnerability:** A hardcoded string `'cookie-parser-secret'` was being used as the secret for the `cookie-parser` middleware.
**Learning:** Hardcoded cryptographic secrets in source code allow attackers to forge signed cookies, bypass authentication, and conduct other attacks based on manipulating cookie data. It was likely added for quick setup or testing, and left in production code.
**Prevention:** Always use environment variables (e.g., `process.env.COOKIE_SECRET`) with a secure fallback mechanism using `crypto.randomBytes` to ensure unique, secure secrets when an explicit value is not provided.
