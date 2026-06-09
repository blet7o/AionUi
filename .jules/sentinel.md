## 2026-06-09 - Hardcoded Cookie Parser Secret
**Vulnerability:** The `cookie-parser` middleware was initialized with a hardcoded secret (`'cookie-parser-secret'`), which could allow attackers to forge or tamper with signed cookies.
**Learning:** This existed because a placeholder was never replaced with a secure, randomly generated or environment-provided secret. In development it's convenient, but in production it's a severe vulnerability.
**Prevention:** Cryptographic secrets must always be loaded from environment variables or dynamically generated using secure random bytes on startup if missing. Never hardcode secrets in source code.
