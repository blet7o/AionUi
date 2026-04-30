## 2025-02-14 - Fix Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded secret (`'cookie-parser-secret'`) was used for Express `cookie-parser` middleware.
**Learning:** Hardcoded secrets in Express configurations compromise session integrity and can allow signature forgery.
**Prevention:** Always use environment variables for cryptographic secrets with a runtime-generated fallback (`crypto.randomBytes`) to ensure a secure baseline when misconfigured.
