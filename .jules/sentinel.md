## 2025-02-14 - Fix Hardcoded Cookie Secret
**Vulnerability:** A cryptographic secret used by `cookieParser` was hardcoded (`'cookie-parser-secret'`) in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets are a significant security risk as they can be extracted from source code and used to forge or read cookies.
**Prevention:** Avoid hardcoding secrets. Always use dynamically generated secrets or environment variables for cryptographic keys, tokens, or passwords.
