## 2025-06-06 - Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded secret ('cookie-parser-secret') was used for `cookie-parser` middleware in `src/webserver/setup.ts`.
**Learning:** The secret used for cookie signing and validation was hardcoded into the source code, allowing attackers with access to the source code to potentially spoof signed cookies.
**Prevention:** Cryptographic secrets, such as those used for session or cookie management, should never be hardcoded. They should be configured securely via environment variables (e.g., `COOKIE_SECRET`) with a random secure fallback generation if the explicit value is missing.
