## 2025-03-09 - Hardcoded Cookie Secret
**Vulnerability:** A hardcoded string 'cookie-parser-secret' was used as the secret for parsing signed cookies.
**Learning:** The application was already handling CSRF secrets correctly via random generation or environment variables, but the `cookie-parser` was neglected, leaving the session structure predictable. Cryptographic secrets must always be managed securely to prevent predictable session structures and potential spoofing.
**Prevention:** Use a secure runtime generation (`crypto.randomBytes`) as a fallback if the environment variable (`process.env.COOKIE_SECRET`) is missing, similar to the existing CSRF secret handling. Add an automated scanner rule to detect hardcoded secrets passed to standard Express middleware like `cookieParser()`.
