## 2026-07-01 - Hardcoded Cookie Parser Secret
**Vulnerability:** The cookie-parser middleware was initialized with a hardcoded secret string ('cookie-parser-secret').
**Learning:** Hardcoded cryptographic secrets can be easily extracted from source code, allowing attackers to forge signed cookies and potentially bypass authentication or perform session hijacking.
**Prevention:** Always use environment variables for secrets with a secure fallback (e.g., crypto.randomBytes) generated once at module load time to maintain session persistence.
