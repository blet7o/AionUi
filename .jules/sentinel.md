## 2023-10-27 - Hardcoded Cryptographic Secret for Cookie Parser
**Vulnerability:** The Express web server used a hardcoded string ('cookie-parser-secret') to sign cookies.
**Learning:** Developers sometimes hardcode secrets in initial setups or boilerplates and forget to replace them with environment-based secrets before production, undermining the security of signed cookies.
**Prevention:** Always use environment variables for cryptographic secrets with a secure fallback (e.g., `crypto.randomBytes(32).toString('hex')`) ensuring unique session secrets when not explicitly set.
