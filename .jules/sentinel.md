## 2024-05-18 - [Hardcoded Cookie Secret]
**Vulnerability:** Found a hardcoded `cookie-parser` secret (`cookie-parser-secret`) in `src/webserver/setup.ts`.
**Learning:** Hardcoded cryptographic secrets allow an attacker to forge signed cookies, leading to session hijacking.
**Prevention:** Always use environment variables for sensitive cryptographic material, with a randomly generated fallback for session uniqueness.
