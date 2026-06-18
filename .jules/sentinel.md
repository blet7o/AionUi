## 2025-02-24 - Hardcoded cookie-parser secret
**Vulnerability:** A hardcoded secret ('cookie-parser-secret') was used for `cookieParser()` in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets lead to predictable and interceptable signed cookies, negating the security value of signing them.
**Prevention:** Use an environment variable like `COOKIE_SECRET` with a secure random bytes fallback using `crypto.randomBytes` to ensure unique session secrets on startup.
