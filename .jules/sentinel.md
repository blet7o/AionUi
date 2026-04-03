## 2025-04-03 - Hardcoded Cookie Secret
**Vulnerability:** A hardcoded cookie secret (`'cookie-parser-secret'`) was found in the `src/webserver/setup.ts` file.
**Learning:** Hardcoded secrets allow attackers to forge signed cookies, leading to potential session hijacking or other security breaches. This occurred because a placeholder secret was used during development and not updated for production.
**Prevention:** Always use environment variables for secrets, with a secure random fallback (`crypto.randomBytes`) for local development or when the environment variable is not provided.
