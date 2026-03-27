## 2025-03-08 - Fix Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded secret string (`'cookie-parser-secret'`) passed to the `cookieParser` middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoding cryptographic secrets in source code allows attackers to easily forge or bypass security mechanisms (e.g. forging signed cookies). It existed likely because of a quick copy-paste from documentation during development.
**Prevention:** Always use environment variables for cryptographic secrets in production. A fallback using `crypto.randomBytes` to generate a secure random string at startup should be used if the environment variable is not provided, making it unique per session.
