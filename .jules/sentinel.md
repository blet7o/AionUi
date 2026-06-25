## 2025-02-28 - [Cookie-Parser Hardcoded Secret]
**Vulnerability:** A hardcoded secret ('cookie-parser-secret') was used for the cookie-parser middleware in `src/webserver/setup.ts`.
**Learning:** The hardcoded secret made cookie signing and session handling predictable, allowing attackers to forge signed cookies.
**Prevention:** Use an environment variable for secret configuration (e.g., `process.env.COOKIE_SECRET`), falling back to a dynamically generated, cryptographically secure string (`crypto.randomBytes(16).toString('hex')`) to ensure the secret is always unique per instance if not manually configured.
