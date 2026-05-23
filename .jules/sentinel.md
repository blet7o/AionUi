## 2024-05-23 - Hardcoded Cookie Parser Secret
**Vulnerability:** A hardcoded string `'cookie-parser-secret'` was being used as the secret for the `cookie-parser` middleware in `src/webserver/setup.ts`.
**Learning:** Hardcoding secrets directly in the source code can easily be leaked and is a security risk, particularly in public repositories or distributed applications. This could allow attackers to forge signed cookies.
**Prevention:** Instead of hardcoding secrets, use environment variables (`process.env.COOKIE_SECRET`) with a secure randomized fallback (like `crypto.randomBytes`) for situations where a persistent but unique per-session secret is acceptable and no explicit secret is provided.
