## 2025-02-27 - Hardcoded cookie-parser Secret
**Vulnerability:** Found a globally hardcoded secret (`'cookie-parser-secret'`) passed directly to `cookieParser()` middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoding cryptographic secrets in source code allows anyone with access to the code (including through public repositories) to forge signed cookies or compromise session data. The application already had a secure pattern for CSRF secrets but failed to apply it to cookie parsing.
**Prevention:** All cryptographic secrets must be dynamically generated per session using `crypto.randomBytes()` as a fallback, and ideally provided via environment variables (e.g., `process.env.COOKIE_SECRET`) in production. Avoid hardcoded fallback strings for any security-sensitive middleware.
