
## 2024-05-18 - Hardcoded Cookie Secret vulnerability fixed
**Vulnerability:** A hardcoded `cookie-parser-secret` was being used for Express.js session cookies.
**Learning:** Hardcoded cryptographic secrets allow forgery if the source code is compromised or known.
**Prevention:** Rely on dynamic environment variables like `COOKIE_SECRET`, supplemented with runtime random fallback generation via `crypto.randomBytes()`. Ensure generation occurs once per module lifecycle to avoid unexpected key rotation.
