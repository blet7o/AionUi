## 2025-02-28 - Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded string ('cookie-parser-secret') being used to sign cookies in `src/webserver/setup.ts`.
**Learning:** Hardcoding the cookie parser secret allows attackers with access to the source code to forge signed cookies, bypassing any validation checks tied to cookie signatures.
**Prevention:** Always use environment variables (e.g., `process.env.COOKIE_SECRET`) or randomly generate secrets (`crypto.randomBytes(32).toString('hex')`) per session if persistence is not strictly required across reboots.
