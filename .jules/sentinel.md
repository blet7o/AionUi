## 2025-06-19 - Hardcoded Cookie Secret
**Vulnerability:** A hardcoded `cookie-parser` secret was found in `src/webserver/setup.ts`. The secret 'cookie-parser-secret' was used to parse cookies.
**Learning:** The secret used for session management should not be hardcoded as it can lead to compromised sessions if attackers are able to sign malicious cookies using this known secret.
**Prevention:** Use an environment variable for `COOKIE_SECRET` with a strong cryptographic fallback (`crypto.randomBytes(32).toString('hex')`) to prevent easily guessable or hardcoded secrets being used across instances.
