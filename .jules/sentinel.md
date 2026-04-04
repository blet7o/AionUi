
## 2024-05-18 - [CRITICAL] Fix hardcoded cookie-parser secret
**Vulnerability:** A hardcoded secret (`'cookie-parser-secret'`) was used to initialize `cookie-parser` in `src/webserver/setup.ts`.
**Learning:** Hardcoding cryptographic secrets in source code allows attackers to potentially forge signed cookies, leading to session hijacking. The previous implementation lacked dynamic secret generation like what was present for CSRF tokens.
**Prevention:** Always retrieve secrets from environment variables (e.g. `process.env.COOKIE_SECRET`) with a secure random fallback (`crypto.randomBytes(32).toString('hex')`) when initializing libraries that sign or encrypt sensitive data.
