# Threat and Risk Assessment

Section 4 of the final report. Owner: Franzel (Member 2).

> **Draft basis.** Prepared from the team's Sections 1–3 draft, the data-flow diagram, the asset inventory, the TC4–TC5 records, the C3 control record and TC1–TC3 records (report repo `main` at `67cf294`, 2026-12-15) and the team's architecture update on the `dev` branch. The LuminaFlow application source code has **not** been inspected for this draft. Ratings are initial estimates for team review.

## 4.1 Scoring method

**Risk Score = Likelihood (1–5) × Impact (1–5)**

| Score | Likelihood | Meaning |
|---|---|---|
| 1 | Rare | Needs exceptional access or several unlikely conditions |
| 2 | Unlikely | Possible, but needs insider knowledge or a prior mistake |
| 3 | Possible | A motivated user or attacker could attempt it with common tools |
| 4 | Likely | Easy to attempt from a normal account or the public internet, and coverage of the defense is incomplete or unverified |
| 5 | Almost certain | Known to be exploitable or already observed |

| Score | Impact | Meaning |
|---|---|---|
| 1 | Negligible | No personal or financial data affected; no noticeable disruption |
| 2 | Minor | Internal information or one non-critical function; quickly corrected |
| 3 | Moderate | Limited personal data or a few records affected; manual correction needed |
| 4 | Major | Many records, billing accuracy or a core service affected |
| 5 | Severe | Mass personal data exposure, financial fraud or full database compromise |

| Priority | Score range |
|---|---|
| Critical | 17–25 |
| High | 10–16 |
| Medium | 5–9 |
| Low | 1–4 |

Scores are the **baseline** assessment, made before C1–C3. They are kept unchanged even where a control has since been implemented (R3); the reassessment is recorded in Section 9.

## 4.2 Risk register

**Existing control labels:** **[T]** shown by a test record; **[C]** stated in a merged control record (not independently checked in code); **[D]** described in team documentation but not yet checked in code.

| ID | Risk title | Assets | Threat | Vulnerability / condition |
|---|---|---|---|---|
| R1 | Broken access control between customers and roles | A1, A2 | A signed-in customer or staff member reaching data or functions outside their role | Six roles share one database. Each table policy and server route must enforce access; server code using the service-role key bypasses RLS. Coverage beyond customer bills is untested |
| R2 | Account takeover or session misuse | A2, A3 | An attacker with a guessed or stolen credential or token | Session lifetime, idle timeout and revocation behavior after the Supabase Auth migration are not yet verified |
| R3 | Forged, altered or replayed PayMongo webhook | A1, A5, A8 | An internet attacker posing as PayMongo | The webhook endpoint is public. Before C3 (per the C3 record) it failed open when the webhook secret was unset, honored a development bypass header, had no timestamp check, compared signatures with a non-constant-time check and accepted weakly validated amounts and references |
| R4 | Invalid or tampered meter reading uploads | A1, A7, A11 | A tampered client, a modified offline record or a faulty OCR value | Readings are created and stored offline on an untrusted device and synced later |
| R5 | Exposure of server secrets | A4, A5, A10 | Anyone who obtains a leaked key | A secret committed to the repository, printed by CI or bundled into client code |
| R6 | Missing audit trail or sensitive data in logs | A9 | An insider or attacker whose actions go unnoticed; a reader of logs | Coverage and content of audit and application logs are not verified |
| R7 | Lost or stolen Meter Reader phone | A7, A3 | A person holding the device | Route and customer data are cached locally for offline use; the C3 record states the local SQLite cache (WatermelonDB) is unencrypted |
| R8 | Data loss or service outage without tested recovery | A1, A6, A8 | Accidental deletion, faulty migration or provider outage | No documented backup restore test |
| R9 | Unrestricted meter photo uploads | A6, A7 | A tampered client or stolen reader session uploading unwanted files or overwriting evidence | The mobile app uploads photos straight to Supabase Storage from the client (C3 record: `photoUpload.ts`); bucket policies and file type or size limits are not verified |

| ID | L | I | Score | Priority | Existing controls | Proposed mitigation | Owner | Mitigation status |
|---|---|---|---|---|---|---|---|---|
| R1 | 4 | 5 | 20 | Critical | [T] RLS on a customer's own billing records and server-side ownership filter on the bill page (TC4, TC5). [D] RLS as main authorization layer | C1: server-side authorization (RLS, column privileges, route checks) | Franzel | **C1 Implemented** (PR #413 merged to `dev`; TC6 Pass 2026-12-16); reassess in Section 9 |
| R2 | 3 | 5 | 15 | High | [D] Supabase Auth for sign-in; `lf-api` JWT verification; server-side session cookies (web); `expo-secure-store` for tokens (mobile) | C2: session hardening on Supabase Auth + `lf-api` | Franzel | **C2 Implemented** (PR #414 merged to `dev`; TC7 Pass 2026-12-16); reassess in Section 9 |
| R3 | 3 | 5 | 15 | High | Baseline: [D] signed webhook (Figure 1); card details handled only on PayMongo pages. Since C3: [C] fail-closed signature check, 300 s replay window, strict reference and amount validation, already-paid guard; [T] TC1–TC3 Pass (2026-12-14) | C3: fail-closed webhook handling and input validation. Remaining: per-event-ID deduplication; webhook secret set in every deployment | Jayson | **C3 Implemented** (PR #411 merged to `dev`, per Jayson's record); reassess in Section 9 |
| R4 | 3 | 4 | 12 | High | [D] A person confirms each OCR reading; staff review of flagged readings; meter photo proof | Server-side validation and duplicate handling in the sync path | Franzel (to confirm) | Proposed |
| R5 | 2 | 5 | 10 | High | [D] Privileged operations run server-side only | Secret scan of repository history and client bundle; key rotation procedure | Jayson (to confirm) | Proposed |
| R6 | 3 | 3 | 9 | Medium | [D] Service request events, reading reviews, application logs | Audit records for sensitive actions; redact logs and error responses | Nyzel (to confirm) | Proposed |
| R7 | 3 | 3 | 9 | Medium | [D] Tokens kept in `expo-secure-store` | Minimize cached data; clear it on logout; device screen lock policy | Kyla (to confirm) | Proposed |
| R8 | 2 | 4 | 8 | Medium | [D] Managed Supabase project (backup coverage not verified) | Confirm backup plan and run a restore test in non-production | Kyla (to confirm) | Proposed |
| R9 | 3 | 3 | 9 | Medium | [D] Photo proof stored per reading. Storage policies not verified | Upload restrictions: image types only, size limit, path tied to the assigned reader, no overwrite | Franzel (to confirm) | Proposed |

## 4.3 Mitigation priority

1. **R1 (Critical, 20).** A single missing check can expose other customers' personal and billing data. TC4 and TC5 cover only customer bill access, so staff roles and other tables remain open.
2. **R2 and R3 (High, 15).** A taken-over staff account could change readings or bills, and a forged webhook could mark an unpaid bill as paid. Both affect money directly. R3 already has an implemented control (C3), so R2 is now the highest-scored High risk without one.
3. **R4 (High, 12)** then **R5 (High, 10).** R4 affects billing accuracy. R5 has severe impact but needs a prior leak.
4. **R6–R9 (Medium).** These improve detection, device protection, upload safety and recovery.

## 4.4 For Section 9 reassessment

Keep the IDs R1–R9. A risk may be marked *reduced* only when its control is merged into `dev` and its test has passed. R3 currently meets this condition. Its residual items are the 300-second replay window without per-event-ID deduplication and the dependence on the webhook secret being set in every environment. Otherwise it stays *open*, or is *accepted* with a stated reason.
