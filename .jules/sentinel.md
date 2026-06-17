## 2025-02-28 - Hardcoded Cookie Parser Secret
**Vulnerability:** Found a hardcoded string `cookie-parser-secret` used as the secret for Express `cookie-parser` middleware.
**Learning:** Hardcoded secrets in middleware configurations (like cookie parsers) can allow attackers to forge signed cookies or bypass security mechanisms if the application uses signed cookies for session management or other security checks. It existed likely due to a placeholder being left in production code.
**Prevention:** Always use environment variables (e.g., `process.env.COOKIE_SECRET`) with a secure random fallback (`crypto.randomBytes`) for cryptographic secrets in middleware configuration. Never commit static secrets to the codebase.
