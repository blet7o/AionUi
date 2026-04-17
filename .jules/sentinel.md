## 2025-04-17 - Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded secret (`'cookie-parser-secret'`) was used for Express cookie-parser middleware in `src/webserver/setup.ts`, allowing an attacker to forge signed cookies.
**Learning:** It existed because it was likely left over from development or copy-pasted without realizing the security implications of signed cookies. The application did dynamically generate a CSRF token in the same file but missed doing it for the cookie parser.
**Prevention:** Always use environment variables for cryptographic secrets with secure, randomized fallbacks (`crypto.randomBytes(32).toString('hex')`) on application startup if an environment variable isn't provided. Do not use generic string literals for secrets.
