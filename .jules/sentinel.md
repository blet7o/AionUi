## 2025-04-16 - [Hardcoded Cookie Secret]
**Vulnerability:** A hardcoded secret (`cookie-parser-secret`) was being used for `cookie-parser` initialization in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets allow attackers to forge cookies or sessions, completely bypassing authentication or impersonating users if they know the secret.
**Prevention:** Always use environment variables for cryptographic secrets (like `COOKIE_SECRET`) with a secure fallback mechanism using `crypto.randomBytes` to ensure unique keys are generated if none is provided.