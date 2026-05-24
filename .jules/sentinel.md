## 2025-02-14 - Fix hardcoded cookie-parser secret
**Vulnerability:** A hardcoded cookie secret (`'cookie-parser-secret'`) was found being used in `cookieParser()` inside `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets allow an attacker with access to the source code to forge or tamper with cookies (and potentially sessions), completely bypassing security mechanisms that rely on cookie signatures.
**Prevention:** Use environment variables (e.g. `process.env.COOKIE_SECRET`) with a secure fallback (e.g. `crypto.randomBytes()`) generated at runtime. Ensure secrets are never hardcoded.
