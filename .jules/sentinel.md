## 2024-05-09 - Remove Hardcoded Cookie Secret
**Vulnerability:** The cookie-parser secret was hardcoded as 'cookie-parser-secret' in `src/webserver/setup.ts`.
**Learning:** Hardcoded secrets compromise the security of all sessions relying on cookies signed with this secret. It leaves the application vulnerable to session forging or tampering.
**Prevention:** Use randomly generated secrets or environment variables for all cryptographic operations. Do not commit secrets to the repository.
