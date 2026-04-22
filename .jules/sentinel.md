## 2025-02-26 - Hardcoded Cookie Parser Secret
**Vulnerability:** The cookie-parser middleware was configured with a hardcoded string `cookie-parser-secret`.
**Learning:** Hardcoded cryptographic secrets allow an attacker with source code access to forge or spoof sensitive cookie-based values across the application, bypassing session and state checks that rely on signed cookies.
**Prevention:** Avoid hardcoded secrets. Instead, inject secrets through environment variables or generate them cryptographically at startup if none are provided, ensuring secrets are sufficiently random and long.
