## 2024-05-06 - Hardcoded Cookie Secret
**Vulnerability:** A hardcoded `cookie-parser-secret` was being used in `src/webserver/setup.ts` to sign cookies.
**Learning:** Hardcoding secrets like cookie parser keys allows attackers to easily forge signed cookies since the key is easily available in the source code.
**Prevention:** Use environment variables (like `COOKIE_SECRET`) to securely store keys. Additionally, provide a random fallback using `crypto.randomBytes` to ensure a unique key per session if not explicitly defined in the environment.
