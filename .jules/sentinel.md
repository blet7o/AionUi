## 2025-02-14 - Fix Hardcoded cookie-parser Secret
**Vulnerability:** Found a hardcoded secret `'cookie-parser-secret'` in `src/webserver/setup.ts` being used for `cookieParser`.
**Learning:** Hardcoded secrets allow anyone with access to the source code to forge signed cookies.
**Prevention:** Use an environment variable (like `COOKIE_SECRET`) with a secure fallback using `crypto.randomBytes(16).toString('hex')` generated at server startup, similarly to how `tiny-csrf` handles the CSRF token.
