## 2024-05-24 - [CRITICAL] Hardcoded Cookie Parser Secret
**Vulnerability:** The cookie-parser middleware uses a hardcoded secret string "cookie-parser-secret".
**Learning:** Hardcoded secrets in security-sensitive middleware like cookie-parser make signed cookies completely predictable and insecure, allowing attackers to forge signed cookies.
**Prevention:** Always use environment variables for secrets, with a randomly generated fallback for development/local execution where persistence across restarts is not strictly required or can be managed otherwise.
