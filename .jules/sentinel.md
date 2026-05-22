## 2025-03-05 - Fix Hardcoded cookie-parser Secret
**Vulnerability:** A hardcoded secret (`'cookie-parser-secret'`) was used for initializing `cookie-parser`. This makes the cryptographic keys for signing and parsing cookies predictable, potentially allowing an attacker to spoof or tamper with signed cookies.
**Learning:** The application utilizes `cookie-parser` for handling HTTP cookies, and its initialization accepted a static string directly in the source code.
**Prevention:** Always use environment variables for cryptographic secrets in production. Fall back to secure random generation (e.g., `crypto.randomBytes`) for local or temporary sessions to ensure unique keys are used when an environment variable is not explicitly provided.
