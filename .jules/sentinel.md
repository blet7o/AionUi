## 2025-02-14 - Fix Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded string `'cookie-parser-secret'` was being used for the `cookie-parser` middleware secret in `src/webserver/setup.ts`.
**Learning:** Hardcoding a secret in the source code can easily compromise session security if an attacker knows the key and can sign their own malicious cookies. This gap likely existed due to a copy-paste mistake or lack of a production-ready secret management system during initial development.
**Prevention:** Always use environment variables for sensitive keys and fall back to dynamically generated, cryptographically secure random bytes (e.g., `crypto.randomBytes()`) for session/cookie secrets if the environment variable is not provided.
