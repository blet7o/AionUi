## 2025-05-02 - [CRITICAL] Fix hardcoded cookie-parser secret
**Vulnerability:** A hardcoded cookie-parser secret was discovered in `src/webserver/setup.ts`.
**Learning:** Hardcoding cryptographic secrets in source code makes them easily available to attackers to forge or tamper with signed cookies.
**Prevention:** Always use environment variables for application secrets, and implement a `crypto.randomBytes` generated fallback to ensure unique and secure session secrets across instances if no explicit value is configured.
