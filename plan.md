1. **Remove hardcoded cookie-parser secret in `src/webserver/setup.ts`**:
   - Create a function `getCookieSecret()` that checks for `process.env.COOKIE_SECRET` and falls back to `crypto.randomBytes(32).toString('hex')`.
   - Call this function to initialize a `COOKIE_SECRET` variable.
   - Update `app.use(cookieParser('cookie-parser-secret'));` to use `COOKIE_SECRET`.
2. **Add a journal entry in `.jules/sentinel.md`**:
   - Document the hardcoded secret finding and learning as requested.
3. **Verify changes**:
   - Run linter and tests to ensure no regressions are introduced.
4. **Pre-commit checks**:
   - Complete pre-commit steps to make sure proper testing, verifications, reviews, and reflections are done.
5. **Submit the fix**:
   - Submit the fix with an appropriate commit message.
