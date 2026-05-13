## 2025-05-13 - [CRITICAL] Fixed Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded secret (`cookie-parser-secret`) was being used for `cookie-parser` initialization in the Express app.
**Learning:** This hardcoded secret could allow attackers who know the open source code to forge signed cookies, leading to session spoofing or CSRF token bypassing depending on how signed cookies are used within the application.
**Prevention:** Cryptographic secrets for components like `cookie-parser` should use environment variables (e.g. `COOKIE_SECRET`) with a `crypto.randomBytes` fallback to ensure unique and secure secrets on every run when not explicitly configured.
