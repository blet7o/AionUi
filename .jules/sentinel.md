## 2025-05-18 - Hardcoded Cookie Secret
**Vulnerability:** A hardcoded string `'cookie-parser-secret'` was being used for the `cookie-parser` middleware secret in `src/webserver/setup.ts`.
**Learning:** The pattern for securely managing the CSRF secret was already present in the file (`getCsrfSecret()`), but wasn't applied to `cookie-parser`. This highlights a gap where new security mechanisms (CSRF) were implemented with dynamic/env-based secrets, while older ones (cookie parsing) were left with hardcoded defaults.
**Prevention:** Ensure all cryptographic secrets, regardless of the middleware they belong to, follow a consistent pattern of prioritizing environment variables with a secure, randomly generated fallback (e.g., `crypto.randomBytes(32).toString('hex')`) upon initialization.
