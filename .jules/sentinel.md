
## 2024-05-24 - Hardcoded cookie-parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') used as the secret for the `cookie-parser` middleware in the Express application.
**Learning:** Hardcoded cookie secrets in production allow attackers to trivially forge signed cookies, bypassing authentication or manipulating session state. A random fallback was missing despite similar patterns existing for CSRF secrets.
**Prevention:** Always use environment variables for cryptographic secrets, with a secure randomly-generated fallback (e.g., `crypto.randomBytes(32).toString('hex')`) ensuring unique secrets per session if none is provided.
