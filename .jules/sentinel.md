## 2025-02-12 - Hardcoded Cryptographic Secret for Cookie Parser
**Vulnerability:** The Express cookie parser was initialized with a hardcoded string `app.use(cookieParser('cookie-parser-secret'))`.
**Learning:** Application-level secrets must never be hardcoded, even seemingly trivial ones like cookie parser secrets, as they can be extracted from source code leading to potential cookie tampering or forgery.
**Prevention:** Always use dynamically generated values using cryptographic utilities (e.g., `crypto.randomBytes`) or environment variables, maintaining random generation as a fallback.