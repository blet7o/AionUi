## 2026-05-14 - Removed hardcoded cookie-parser secret
**Vulnerability:** A hardcoded secret (`'cookie-parser-secret'`) was used for Express `cookie-parser` configuration in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets allow an attacker with access to the source code to forge or tamper with signed cookies (like session cookies or CSRF tokens). This happens when developers use placeholder values during initial setup and forget to replace them with environment variable-driven secrets.
**Prevention:** Always use environment variables (`process.env.*`) for cryptographic secrets, falling back to a securely generated random string (`crypto.randomBytes`) per session if no explicit secret is provided.
