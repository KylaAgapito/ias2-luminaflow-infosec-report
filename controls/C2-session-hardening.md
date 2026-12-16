# Control C2: Session Hardening

**Control ID:** C2  
**Owner:** Franzel Erin Bagania (Member 2, Security Developer)  
**Risk addressed:** R2, account takeover or session misuse  
**Requirements:** FR-03, FR-04 (NFR-03 partly, see limitations)  
**Test case:** TC7 (`testing/TC6-TC7.md`)  
**Status:** **Implemented.** Code merged to `dev` (PR #414) and TC7 **Pass** on 2026-12-16 at `dev` @ `8299ce91f`, recorded by Member 3 (Jayson) in the final report, Section 8.2. NFR-03 is only partly met (no idle timeout). The evidence image files are to be uploaded by Jayson.

| Item | Value |
|---|---|
| LuminaFlow branch | `feat/ias2-c2-session-hardening` (to `dev`) |
| Pull request | [KylaAgapito/LuminaFlow#414](https://github.com/KylaAgapito/LuminaFlow/pull/414), approved and merged |
| Merge commit | `c99336c7` (code commit `a39af167`) |
| Database migration | `20261216_c2_session_hardening.sql`, applied to the team's **dev** Supabase project on 2026-12-16 |

---

## 1. Security objective
An expired, tampered or revoked login stops working. Signing out, changing a password, or deactivating an account ends the person's existing sessions instead of leaving them valid until they time out.

## 2. How sessions work today (so the fix is easy to follow)
- **Web app:** Supabase Auth login cookies. Pages and server actions call `getUser()`, which asks Supabase whether the session still exists.
- **Mobile app (Meter Reader):** lf-api checks the password with Supabase, then issues its **own** tokens: an access token (60 min) and a refresh token (30 days). lf-api already re-reads the account (status, role) on every request.

## 3. Vulnerabilities found and fixed
| # | Finding | Effect |
|---|---|---|
| 1 | Deactivating a customer or staff account called `auth.admin.signOut(userId)`. Supabase needs the user's login **token**, not their id. | Supabase answered 403 `bad_jwt` (re-checked 2026-12-16), the code ignored it, and the deactivated person stayed signed in. The suspend-customer path used `updateUserById(... force_kick)`, which also does not end a session. |
| 2 | lf-api tokens could not be cancelled. There was no logout endpoint, and changing a password left old tokens valid. | A stolen refresh token worked for 30 days even after the owner changed their password. |
| 3 | lf-api accepted a correctly signed token with no expiry claim. | Such a token would never expire. (Only the server can sign one; this is defense in depth.) |
| 4 | The customer area did not check `is_active`. | A deactivated customer with a live session kept using the portal until the token expired. |

Checked and **not** a problem: PyJWT refuses an empty signing key, so a blank `LF_API_JWT_SECRET` cannot be used to forge tokens.

## 4. What was implemented
**lf-api (mobile)**
1. Every token carries a session version (`ver`). `staff_accounts.token_version` holds the current number. `current_staff` and `/auth/refresh` reject a token whose version is old: *"Session has been revoked"*.
2. New `POST /api/v1/auth/logout` raises the version, ending all of that user's sessions.
3. A successful password change raises the version in the same database commit as the new password.
4. Tokens must contain `exp`, `iat`, `sub`, `typ`. Tokens issued before this change have no `ver`; they count as version 0, so nobody is signed out by the rollout.

**Web app**
5. New database function `revoke_user_sessions(user_id)` (service role only) deletes the user's rows in `auth.sessions` (their refresh tokens go with them) and raises `token_version`, so web and mobile sessions both end. Wrapper: `lib/auth/revoke-sessions.ts`.
6. Used when a customer is suspended, when portal access is switched off, when a customer deactivates themselves, and when a staff account is deactivated. If revocation fails the admin is told instead of seeing a false success.
7. `app/customer/layout.tsx` sends a deactivated customer to the login page even if a session is still alive.

## 5. Source files
**lf-api:** `app/security.py`, `app/dependencies.py`, `app/routers/auth.py`, `app/routers/password_change.py`, `app/session_revocation.py` (new), `app/models.py`, `migrations/20261216_c2_session_hardening.sql`, `tests/test_session_revocation.py` (new), `tests/test_password_change.py`  
**lf-webapp:** `lib/auth/revoke-sessions.ts` (new), `app/admin/actions.ts`, `app/admin/(dashboard)/account-management/actions.ts`, `app/customer/profile/actions.ts`, `app/customer/layout.tsx`

## 6. How it works (plain language)
Think of each token as a ticket stamped with a version number. The server keeps the "current" number for each user. Logging out or changing the password raises that number, so every older ticket is refused even though it has not expired. On the web side, deactivation deletes the user's session record at Supabase, so the next time any page asks "is this session still valid?" the answer is no.

## 7. Verification procedure
1. lf-api: from `lf-api`, run `python -m pytest tests/test_session_revocation.py tests/test_password_change.py`. Each test name states what it proves (expired, wrong key, altered payload, `alg: none`, missing claim, logout, password change, refresh after logout).
2. Web (synthetic accounts only): sign in as a test customer in one browser; as IT Admin turn that customer's portal access off in Account Management; reload the customer's browser. Expected: sent to the login page; a `supabase.auth.getUser()` call in that browser returns "session not found".
3. Mobile token: log in, call `POST /api/v1/auth/logout`, then call any protected route with the old token. Expected: 401 "Session has been revoked".

## 8. Developer pre-check (not a test result)
On 2026-12-16: the lf-api suite passed (210 tests, 17 new for this control; 193 before). A live check on the dev Supabase project with one throwaway synthetic user (deleted afterwards) showed: the old call returned 403 and the session stayed valid; `revoke_user_sessions` returned 1 session removed; the same access token then got 403 `session_not_found`; the old refresh token was refused; and a signed-in user and an anonymous caller were both refused when they tried to call the function. TC7 was then executed and recorded by the tester (Pass, 2026-12-16); see `testing/TC6-TC7.md`.

## 9. Limitations and residual risk (for Sections 9 and 12)
- A Supabase access token that has already been issued stays cryptographically valid until it expires (default one hour). Pages and server actions call `getUser()`, so they refuse it at once, but the route guard in `proxy.ts` only checks the token locally. Pages were checked; every individual API route was not.
- **15-minute staff idle timeout (NFR-03): Not Implemented.** It is a Supabase project setting (plan dependent), not application code. Cookie flags and token lifetime were also not changed.
- The mobile app does not call `/auth/logout` yet, so a normal in-app sign-out does not revoke the token until the app is updated (owner: mobile team). Changing a password now signs the phone out, so the reader logs in again.
- Revocation is all-devices; there is no per-device session list for staff and no refresh-token reuse detection.
- Not covered: password strength rules, rate limiting of sign-in attempts, two-factor sign-in for the web app.
