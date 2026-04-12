## 2025-04-12 - Hardcoded Cookie Secret

**Vulnerability:** A hardcoded cookie secret (`'cookie-parser-secret'`) was found in `src/webserver/setup.ts` during the `cookie-parser` middleware setup.

**Learning:** This existed because a placeholder value was likely used during development or setup, but not updated for production use, presenting a critical security risk by exposing the mechanism used to sign and verify cookies. This makes session cookies vulnerable to forgery.

**Prevention:** To avoid this next time, secrets must be dynamically generated via `crypto.randomBytes` or retrieved securely from an environment variable (e.g., `process.env.COOKIE_SECRET`) rather than hardcoded in the codebase. Static analysis tools or pre-commit hooks can be employed to automatically catch standard hardcoded secret structures.
