## 2025-02-14 - Hardcoded Cookie Parser Secret

**Vulnerability:** Found `cookie-parser` initialized with a hardcoded string `'cookie-parser-secret'` in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets (like cookie signing keys) allow attackers to forge or tamper with signed cookies, potentially leading to unauthorized access. Similar to `CSRF_SECRET`, cookie secrets should be dynamic or configurable via environment variables.
**Prevention:** Avoid using static strings for cryptographic or signing purposes. Always use environment variables with fallback to generated random byte sequences (e.g., `crypto.randomBytes`) for secrets during the server process lifetime.
