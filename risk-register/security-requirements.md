# Security Requirements

Section 5 of the final report. Owner: Franzel (Member 2).

> **Revision note (2026-12-16).** FR-02, FR-03 and FR-04 are now backed by TC6 and TC7 (Pass, 2026-12-16, `dev` @ `8299ce91f`), recorded by Jayson. Earlier (2026-12-15): FR-05 and FR-06 backed by TC1–TC3; FR-09 added for risk R9. FR-08 is recorded as open (card data passes through the server); R4–R9 remain Proposed with no design, test or evidence recorded.

**Status meaning:** **Implemented** = shown by test evidence. **Proposed** = planned, or reported to exist but not yet verified. **Not Implemented** = confirmed absent. No requirement is marked Not Implemented yet because the source code has not been inspected.

Numeric limits marked † are proposed targets for the team to confirm.

## 5.1 Functional requirements

| ID | Requirement | Risk | Control | Verification method | Status |
|---|---|---|---|---|---|
| FR-01 | A signed-in customer shall be able to read only their own billing records, through both the web page and direct Supabase queries | R1 | Existing RLS and ownership filter | TC4, TC5 | Implemented (at commit `ffbcfe49`) |
| FR-02 | Every staff page, `lf-api` endpoint and database table shall allow only the roles that need it; a Meter Reader shall access only the assigned route | R1 | C1 | TC6: customer role self-promotion refused; 26 allowed and denied probes across roles; route checks | Implemented, partial (C1, PR #413; TC6 Pass, 2026-12-16). Covers the tables and routes found exploitable, not every table |
| FR-03 | All web and mobile sign-ins shall use Supabase Auth, and `lf-api` shall reject a missing, invalid or expired JWT with HTTP 401 | R2 | C2 | TC7: expired, wrong-key, altered, unsigned and revoked tokens (37 of 37 tests); live logout | Implemented (C2, PR #414; TC7 Pass, 2026-12-16) |
| FR-04 | Logout and account deactivation shall revoke refresh tokens, and the app shall remove its stored session | R2 | C2 | TC7: logout, password change and deactivation, then reuse of the old session | Implemented (C2, PR #414; TC7 Pass, 2026-12-16). The mobile app does not yet call the new logout endpoint |
| FR-05 | The PayMongo webhook shall reject a request with a missing or invalid signature, or a signature timestamp older than 300 seconds, with HTTP 401 and no database change, and shall fail closed (HTTP 500) when the webhook secret is not configured | R3 | C3 | TC1 (valid signature accepted), TC2 (missing, forged and stale signatures rejected); unit test for the unset secret | Implemented (C3, PR #411 merged to `dev`; TC1, TC2 Pass 2026-12-14). Unset-secret case shown by unit test only |
| FR-06 | The system shall reject a webhook or checkout request with a malformed reference number, an invalid amount or an invalid bill ID with HTTP 400 before any database or PayMongo call; a paid event with an amount below the bill's amount due shall not mark the bill as paid; a bill already paid shall not be processed again | R3 | C3 | TC3 (traversal reference, negative amount, invalid checkout body); unit tests for underpayment | Implemented (C3, PR #411 merged to `dev`; TC3 Pass 2026-12-14). Underpayment shown by unit test only |
| FR-07 | The sync path shall reject non-numeric or negative readings, meters outside the reader's route and duplicate uploads | R4 | None | Not verified | Proposed |
| FR-08 | LuminaFlow shall not store or log card details; card data shall go only to PayMongo | R3 | Existing design | Code review of payment routes and logs; database schema not inspected | Open: card data passes through the server and is not stored; carried to Section 12 (see 5.3) |
| FR-09 | Meter photo uploads shall be accepted only from an authenticated Meter Reader for an assigned meter, only as image files up to 5 MB†, and shall not overwrite an existing photo | R9 | None | Not verified | Proposed |

## 5.2 Non-functional requirements

| ID | Quality | Requirement | Risk | Control | Verification method | Status |
|---|---|---|---|---|---|---|
| NFR-01 | Confidentiality | Personal and billing data shall be sent only over HTTPS (TLS 1.2 or later) outside local development | R1, R2 | None | Not verified | Proposed |
| NFR-02 | Secret protection | The service-role key, JWT secret and PayMongo secrets shall not appear in client bundles, the repository or logs; the PayMongo webhook secret shall be set in every deployment environment | R3, R5 | None | Not verified | Proposed |
| NFR-03 | Session security | Access tokens shall expire within 60 minutes†; staff sessions shall end after 15 minutes† of inactivity; web session cookies shall use `Secure` and `SameSite` | R2 | C2 | Token lifetime checked in code; cookie flags and idle timeout not tested | Partly met: lf-api access token lifetime is 60 minutes (C2). Idle timeout Not Implemented; cookie flags not verified |
| NFR-04 | Accountability | Changes to readings, bills, rates, payment status and accounts shall record the actor, action, target and time, and ordinary users shall not be able to edit these records | R6 | None | Not verified | Proposed |
| NFR-05 | Data exposure | Logs and error responses shall not contain passwords, tokens, keys, card data or unnecessary personal data | R6 | None | Not verified | Proposed (the webhook route's error responses were sanitized under C3) |
| NFR-06 | Recovery | Database backups shall allow recovery with at most 24 hours† of data loss within 4 hours† | R8 | None | Not verified | Proposed |
| NFR-07 | Availability | The Meter Reader app shall keep unsynced readings while offline and retry without loss or duplication | R4, R8 | None | Not verified | Proposed |
| NFR-08 | Device data protection | Session tokens shall be kept in secure storage; the local cache of customer data shall be encrypted or minimized and cleared on logout without discarding unsynced readings | R7 | None | Not verified | Proposed |

## 5.3 Design notes and open points

- Revoking a refresh token in Supabase Auth does not cancel an access token already issued. FR-04 therefore takes full effect by the end of the access token lifetime unless `lf-api` also checks account or session state.
- Cookies managed by `@supabase/ssr` may need to be readable by the browser client, so NFR-03 does not require `HttpOnly`. Confirm against the actual setup.
- **Card data handling (FR-08).** The payment routes (`create-intent` and `create-recon-intent`) receive the card number, expiry and security code from LuminaFlow's own payment form, validate them (C3, tested in TC3) and forward them to PayMongo's payment-method API. The routes do not write the card details to the database, and their error logs print PayMongo's responses, not the request. The server therefore handles card data in transit, which may bring LuminaFlow into the scope of the PCI DSS card-data standard. The existing flow is retained for this assessment because it is covered by the C3 validation and TC3, and changing the payment flow is outside controls C1 to C3. FR-08 remains open. Moving card entry to PayMongo-hosted pages, for which the system already has a hosted checkout route (`create-checkout`), is a follow-up in Section 12.
- **C3 limitations (from Jayson's record):** no per-event-ID deduplication, so a signed non-settling webhook can be replayed within the 300-second window; the fail-closed check depends on the secret being configured in each environment.
