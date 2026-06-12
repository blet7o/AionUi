## 2025-02-28 - Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') used as the cookie parser secret in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets in the codebase allow attackers who have access to the source code to potentially forge signed cookies, leading to authorization bypass or session hijacking.
**Prevention:** Always use environment variables for secrets with a secure random fallback if the environment variable is not provided, similar to what is done for CSRF_SECRET in the same file.
