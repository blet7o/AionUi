## 2025-06-07 - [CRITICAL] Fix hardcoded cookie parser secret
**Vulnerability:** The `cookie-parser` middleware was initialized with a hardcoded string `cookie-parser-secret`. This makes any signed cookies predictable, potentially allowing an attacker to forge signed cookies or bypass signature verification.
**Learning:** Hardcoded cryptographic secrets in configuration or setup scripts are a recurring risk. Even when intended for a local environment or prototype, they often persist into production.
**Prevention:** Always use environment variables for secrets, with a fallback to securely generated random strings (`crypto.randomBytes`) for local testing environments to ensure unique, unpredictable values per instance.
