
## 2024-06-01 - Hardcoded Cookie Parser Secret
**Vulnerability:** The Express `cookie-parser` middleware was initialized with a hardcoded string (`'cookie-parser-secret'`).
**Learning:** Hardcoding cryptographic secrets in source code allows anyone with access to the code to forge signed cookies, leading to potential authentication bypass or session hijacking. It existed likely due to a quick copy-paste or lack of awareness during initial setup.
**Prevention:** Always use environment variables for sensitive keys and secrets. Implement a secure random fallback generator for non-production environments to ensure the application starts securely by default.
