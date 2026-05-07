## 2025-03-09 - Hardcoded Secret in cookie-parser
**Vulnerability:** A hardcoded secret (`'cookie-parser-secret'`) was used to sign cookies in the Express application (`src/webserver/setup.ts`).
**Learning:** Hardcoded credentials can easily be checked in by developers for quick testing without later securing them before merging.
**Prevention:** Establish processes to scan for hardcoded secrets, and utilize `crypto.randomBytes` or environment variables for dynamic secret generation during instantiation.
