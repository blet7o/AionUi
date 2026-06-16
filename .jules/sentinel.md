
## 2024-06-16 - Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded value `'cookie-parser-secret'` in `src/webserver/setup.ts` being used directly as the `cookieParser` secret.
**Learning:** Hardcoded cryptographic secrets allow an attacker to sign and verify cookies easily, circumventing session protections if `cookie-parser` signed cookies are relied on. It existed likely as a developer placeholder.
**Prevention:** Always use dynamically generated secrets or load secrets from environment variables (e.g., `process.env.COOKIE_SECRET`) using an order of precedence (Env > dynamic generation) combined with `crypto.randomBytes()`.
