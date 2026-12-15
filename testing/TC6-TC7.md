# Test Cases TC6–TC7: Role Denial and Session Revocation

**Prepared by:** Franzel Erin Bagania (Member 2) · **Date prepared:** 2026-12-16  
**Tester:** *Pending (Member 3, Jayson, or the assigned tester)* · **Date executed:** *Pending*  
**LuminaFlow commit under test:** `dev` at or after `c99336c7` (C1 merge `8299ce91`, C2 merge `c99336c7`); the tester records the exact commit used  
**Environment:** local web app (`http://localhost:3000`) and local lf-api, connected to the team's **dev** Supabase project (non-production). Synthetic accounts only. Do not run these against the production deployment.  
**Status of this file:** procedures only. **No actual result has been recorded and no test is marked Pass or Fail.** The tester fills in *Actual*, *Status* and *Evidence*.

**Redaction rule for evidence:** no passwords, tokens (access or refresh), API keys, cookies or real personal data in screenshots. Show status codes, error text and policy results only.

---

## TC6 – Negative (with positive controls): staff and customer roles are denied outside their authorization
| Field | Value |
|---|---|
| Requirement | FR-02 (control C1); FR-01 unchanged |
| Control | C1, `controls/C1-server-side-authorization.md` |
| Pre-condition | C1 merged to `dev`; migration `20261216_c1_server_side_authorization.sql` applied to the dev project. Synthetic accounts exist for: Customer A, Meter Reader, Billing Supervisor, Bill Encoder (no outage module grant), IT Admin. |

### Steps
**TC6a – customer cannot promote themselves (negative)**
1. Log in as Customer A (`/auth/login/customer`).
2. From the browser console, with Customer A's session, run an update on Customer A's own `profiles` row setting `role` to `1` (same console method used for TC5).
3. Read the row back.

**TC6b – meter reader cannot read billing data; supervisor can (negative + positive)**
4. Run `lf-api/tests/sql/c1_authorization_probes.sql` in the Supabase SQL editor (dev project). It rolls itself back. Record the printed lines.
5. Compare probes P9 (meter reader reads `billing_records`) with P10 (billing supervisor reads them).

**TC6c – customer cannot change operational data; authorized staff can (negative + positive)**
6. From the same probe output record P6 (customer updates outage incidents), P7 (customer deletes community content), P8 (customer deletes scheduled interruptions), P16 (IT Admin updates outage incidents), P17 (encoder without the grant updates outage incidents).

**TC6d – anonymous access to field-damage reports is refused (negative)**
7. Record probes P4 (anonymous read) and P28 (anonymous insert); and P13/P20/P27 (customer read, update, insert).

**TC6e – a meter reader can file only their own report (positive + negative)**
8. Record P21 (reader inserts own report), P22 (as another reader), P23 (already-approved status), P24 (reader approves own report), P26 (edits another reader's report).

**TC6f – application routes (negative)**
9. `POST /api/customer/payments/create-checkout` with a valid-looking body and **no login**.
10. Log in as Customer A and send the same request with **Customer B's** bill id.
11. `GET /api/cron/disconnection-notices` with no `Authorization` header, then with a wrong secret.

### Expected results
| Step | Expected |
|---|---|
| TC6a | Update is refused (`permission denied`, code 42501). Customer A's `role` is still `4`. |
| TC6b | P9 `rows=0`; P10 `rows>0`. |
| TC6c | P6, P7, P8 `rows=0` (nothing changed); P16 `rows>0`; P17 `rows=0`. |
| TC6d | P4 and P28 `ERR 42501`; P13, P20 `rows=0`; P27 `ERR 42501`. |
| TC6e | P21 `rows=1`; P22, P23, P24 `ERR 42501`; P26 `rows=0`. |
| TC6f | Step 9: HTTP 401 `Unauthorized`. Step 10: HTTP 404 "Bill not found" (no data from Customer B). Step 11: HTTP 401 both times. |

### Actual / Status / Evidence
| Field | Value |
|---|---|
| Actual | *Pending, to be completed by the tester (date, commit, results per step)* |
| Status | *Pending* |
| Evidence | *Pending.* Suggested names: `evidence/TC6_<yyyymmdd>_role-denied.png`, `evidence/TC6_<yyyymmdd>_probe-output.png` |

---

## TC7 – Negative: expired, tampered or revoked sessions are rejected
| Field | Value |
|---|---|
| Requirement | FR-03, FR-04 (control C2); NFR-03 is only partly covered, see C2 limitations |
| Control | C2, `controls/C2-session-hardening.md` |
| Pre-condition | C2 merged to `dev`; migration `20261216_c2_session_hardening.sql` applied to the dev project; lf-api test dependencies installed (`pip install -e ".[dev]"` in `lf-api`). Synthetic Customer A and an IT Admin account for the web step. |

### Steps
**TC7a – invalid, tampered and expired tokens (lf-api)**
1. From `lf-api`, run `python -m pytest tests/test_session_revocation.py -v`.
2. Record the result of each test: `test_expired_token_is_rejected`, `test_token_signed_with_the_wrong_key_is_rejected`, `test_token_with_a_tampered_payload_is_rejected`, `test_unsigned_alg_none_token_is_rejected`, `test_token_missing_a_required_claim_is_rejected`.

**TC7b – signed-out and password-changed sessions (lf-api)**
3. In the same run record `test_logout_revokes_the_access_token`, `test_logout_revokes_the_refresh_token`, `test_a_session_started_after_logout_works`, and, from `tests/test_password_change.py`, `test_password_change_revokes_existing_sessions`.
4. Optional manual check against a running lf-api: log in as a synthetic reader, copy nothing into screenshots, call `POST /api/v1/auth/logout`, then call `GET /api/v1/me` with the old access token.

**TC7c – deactivated account cannot keep using its web session (web app)**
5. In one browser, log in as Customer A and open `/customer/dashboard`.
6. In a second browser, log in as IT Admin, open Account Management, and turn Customer A's portal access off.
7. In Customer A's browser, reload the page, then run `supabase.auth.getUser()` from the console.
8. Turn Customer A's access back on afterwards.

### Expected results
| Step | Expected |
|---|---|
| 1–2 | All listed tests pass. Expired token: 401 "token expired". Wrong key, altered payload, `alg: none`, missing `exp`/`iat`/`typ`: 401. |
| 3 | After logout the old access token returns 401 "Session has been revoked"; the old refresh token returns 401 on `/auth/refresh`; a new login works. After a password change the old access and refresh tokens are refused. |
| 4 | 401 "Session has been revoked". |
| 7 | Customer A is redirected to the login page. `getUser()` returns an error ("session not found"), not a user. |

### Actual / Status / Evidence
| Field | Value |
|---|---|
| Actual | *Pending, to be completed by the tester* |
| Status | *Pending* |
| Evidence | *Pending.* Suggested names: `evidence/TC7_<yyyymmdd>_pytest-output.png`, `evidence/TC7_<yyyymmdd>_deactivated-session-rejected.png` |

---

## Summary
| ID | Type | Requirement | Result |
|---|---|---|---|
| TC6 | Negative (with positive controls): role and ownership denial | FR-02 | *Pending* |
| TC7 | Negative: expired, tampered or revoked session rejected | FR-03, FR-04 | *Pending* |
