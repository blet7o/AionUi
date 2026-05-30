## 2025-02-14 - Fix Hardcoded Cryptographic Secret for Cookie Parser

**Vulnerability:** The Express application was using a hardcoded string `cookie-parser-secret` as the secret for the `cookie-parser` middleware. This allowed potential forgery of signed cookies.
**Learning:** Hardcoded cryptographic secrets are common in boilerplate or copy-pasted configuration code. They defeat the purpose of cryptographic signatures and pose a serious security risk.
**Prevention:** Always use environment variables (e.g. `COOKIE_SECRET`) to configure secrets. Provide a secure, dynamic fallback (e.g., `crypto.randomBytes(32).toString('hex')`) ensuring uniqueness on each process start to avoid predictable, hardcoded secrets.
