## 2025-06-05 - Fix Hardcoded cookie-parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') used as the cryptographic secret for the `cookie-parser` middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoding cryptographic secrets in source code is a critical vulnerability as it exposes the secret to anyone with access to the source code, allowing attackers to forge signed cookies, bypass authentication, and potentially gain unauthorized access.
**Prevention:** Never hardcode secrets. Always use environment variables (e.g., `process.env.COOKIE_SECRET`) and provide a secure, high-entropy randomly generated fallback (e.g., using `crypto.randomBytes()`) when an explicit secret is not provided in the environment.
