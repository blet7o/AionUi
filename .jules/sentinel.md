
## 2024-04-02 - Hardcoded Cookie Secret
**Vulnerability:** A hardcoded secret (`'cookie-parser-secret'`) was used to initialize `cookie-parser`. This compromises the security of signed cookies and sessions globally if the source code is visible or if default configurations are used.
**Learning:** Hardcoding secrets exposes the application to predictable session forgery and tampering attacks. Although a similar protection existed for the CSRF token, the cookie parser token remained static.
**Prevention:** Always use environment variables for sensitive secrets (e.g. `COOKIE_SECRET`). Implement a fallback that securely generates a random byte string at application startup so that each running instance creates unique, valid but unpredictable signatures if an environment variable is omitted.
