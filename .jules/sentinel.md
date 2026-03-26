## 2025-03-26 - [Weak Random Number Generation in Security Contexts]
**Vulnerability:** Found `Math.random()` being used to generate sensitive data such as pairing codes in `PairingService.ts` and random passwords in `resetPasswordCLI.ts`.
**Learning:** `Math.random()` is not a cryptographically secure pseudo-random number generator (CSPRNG), which makes generated values predictable and susceptible to brute-forcing. Security-critical values must use `crypto` module methods.
**Prevention:** Always use `crypto.randomInt()`, `crypto.randomBytes()`, or other secure random generation APIs when generating security tokens, passwords, session IDs, or any security-sensitive material.
