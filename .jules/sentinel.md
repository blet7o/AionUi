## 2023-10-27 - Hardcoded cookie-parser Secret Vulnerability
**Vulnerability:** A hardcoded secret (`cookie-parser-secret`) was being used for `cookie-parser` initialization in `src/webserver/setup.ts`.
**Learning:** This exposes signed cookies to potential forgery, allowing a malicious actor to create their own signed cookies. While the app uses `tiny-csrf`, cookie signatures are meant to establish trust and integrity. Using a hardcoded secret in open-source or easily accessible code compromises that trust.
**Prevention:** Always use environment variables (`process.env.COOKIE_SECRET`) with a dynamically generated, high-entropy fallback (like `crypto.randomBytes`) for cryptographic secrets in middleware configuration.
