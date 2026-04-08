## 2024-05-18 - Hardcoded Cookie Secret

**Vulnerability:** Found a hardcoded string (`'cookie-parser-secret'`) used to initialize `cookie-parser` in `src/webserver/setup.ts`.
**Learning:** Hardcoding secrets like this makes session hijacking trivially easy if the cookie values are ever intercepted or guessed. The codebase was already correctly securing CSRF secrets using env variables with a fallback to `crypto.randomBytes()`. This pattern should be standard for *all* secrets, not just CSRF tokens.
**Prevention:** Adopt the environment variable with `crypto.randomBytes` fallback pattern for all secrets during initialization, and ensure no secrets are hardcoded in the source code.
