## 2025-02-18 - Fix hardcoded cookie-parser secret
**Vulnerability:** A hardcoded secret ('cookie-parser-secret') was used for parsing cookies in Express setup (`app.use(cookieParser('cookie-parser-secret'))`). This can lead to session hijacking or spoofing if the same secret is used everywhere.
**Learning:** Hardcoded cryptographic secrets can expose multiple deployments to identical attack vectors if a secret is publicly known.
**Prevention:** Always use environment variables for application secrets with a securely generated random fallback (using `crypto.randomBytes`) when not explicitly configured.
