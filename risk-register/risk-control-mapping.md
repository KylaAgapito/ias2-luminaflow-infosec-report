# Preliminary Risk-to-Control Mapping (Section 6)

Owner: Franzel (Member 2).

> **Revision note (2026-12-16).** **C1, C2 and C3 are Implemented.** C1 (PR #413) and C2 (PR #414) are merged to `dev`, and TC6 and TC7 passed on 2026-12-16 at `dev` @ `8299ce91f` (recorded by Jayson). C3 (PR #411) passed TC1–TC3 on 2026-12-14. The TC6 and TC7 evidence image files are to be uploaded by Jayson.

## 6.1 Controls

| Control | Scope | Owner | Status |
|---|---|---|---|
| C1 | Server-side authorization (RLS, column privileges and route checks). Record: `controls/C1-server-side-authorization.md` | Franzel | Implemented (PR #413 merged to `dev`, merge commit `8299ce91`; TC6 Pass) |
| C2 | Session hardening on Supabase Auth + `lf-api`: token versioning, logout, revocation on password change and deactivation. Record: `controls/C2-session-hardening.md` | Franzel | Implemented (PR #414 merged to `dev`, merge commit `c99336c7`; TC7 Pass) |
| C3 | Input validation and PayMongo webhook signature hardening: fail closed without a secret, 300 s replay window, strict reference and amount validation, checkout input validation. Record: `controls/C3-input-validation-paymongo-webhook.md` | Jayson | Implemented (PR #411 merged to `dev`, merge commit `2a0cbeb46`; TC1–TC3 Pass) |

## 6.2 Mapping

| Risk | Requirements | Control | Owner | Expected evidence | Priority | Status |
|---|---|---|---|---|---|---|
| R1 | FR-01, FR-02, NFR-01 | C1 (FR-01 already covered by existing controls) | Franzel | Control record; TC6 probe output and role-denied screenshots | 1 – Critical | Implemented; reassess in Section 9 |
| R2 | FR-03, FR-04, NFR-01, NFR-03 | C2 | Franzel | Control record; TC7 pytest output and deactivated-session screenshot | 2 – High | Implemented; reassess in Section 9 |
| R3 | FR-05, FR-06, FR-08, NFR-02 | C3 | Jayson | Control record; TC1–TC3 records and screenshots (available) | 2 – High | Implemented; reassess in Section 9 |
| R4 | FR-07, NFR-07 | None assigned | Franzel (to confirm) | Rejected invalid batch | 3 – High | Proposed |
| R5 | NFR-02 | None assigned | Jayson (to confirm) | Redacted secret-scan result | 3 – High | Proposed |
| R6 | NFR-04, NFR-05 | None assigned | Nyzel (to confirm) | Sample audit record; redacted error response | 4 – Medium | Proposed |
| R7 | NFR-08 | None assigned | Kyla (to confirm) | Storage check after logout | 4 – Medium | Proposed |
| R8 | NFR-06, NFR-07 | None assigned | Kyla (to confirm) | Restore test record | 4 – Medium | Proposed |
| R9 | FR-09 | None assigned | Franzel (to confirm) | Rejected non-image and oversized upload | 4 – Medium | Proposed |

## 6.3 Proposed schedule

The submission date has not been announced, so these dates need team agreement.

| Target date (2026) | Activity | Owner | Status |
|---|---|---|---|
| Dec 14 | C3 merged into `dev`; TC1–TC3 run | Jayson | Done (per repo records) |
| Dec 15 | Review Sections 4–5; confirm C1 scope | Franzel, team | Done |
| Dec 16 | C1 (#413) and C2 (#414) pull requests opened, approved and merged into `dev` | Franzel, Kyla | Done |
| Dec 16 | TC6 and TC7 run on `dev` @ `8299ce91f`; statuses updated | Jayson, Franzel | Done |
| Pending | Upload TC6 and TC7 evidence images to `evidence/` | Jayson | Pending |

## 6.4 Test traceability

| Test | Scenario | Requirements | Control | Result |
|---|---|---|---|---|
| TC1 | Valid signed PayMongo webhook accepted (positive) | FR-05 | C3 | Pass (2026-12-14, `2a0cbeb46`) |
| TC2 | Missing, forged and stale-signature webhooks denied (negative) | FR-05 | C3 | Pass (2026-12-14, `2a0cbeb46`) |
| TC3 | Traversal reference, negative amount and invalid checkout input rejected (negative) | FR-06 | C3 | Pass (2026-12-14, `2a0cbeb46`) |
| TC4 | Customer views own bill (positive) | FR-01 | Existing | Pass (2026-12-13, `ffbcfe49`) |
| TC5 | Customer cannot read another customer's bill (negative) | FR-01 | Existing | Pass (2026-12-13, `ffbcfe49`) |
| TC6 | Role and ownership denied outside its authorization; permitted role allowed | FR-02 | C1 | Pass (2026-12-16, `8299ce91f`) |
| TC7 | Expired, altered, signed-out or deactivated session rejected by `lf-api` and the web app | FR-03, FR-04, NFR-03 (partly) | C2 | Pass (2026-12-16, `8299ce91f`) |

**Requirement fields to fill in** (the test files still show "[FR-x – TBD]"):
- Kyla, `testing/TC4-TC5.md`: TC4 and TC5 → FR-01.
- Jayson, `testing/TC1-TC3.md`: TC1 → FR-05; TC2 → FR-05; TC3 → FR-06.

**No dedicated test yet:** FR-07, FR-08, FR-09 and NFR-01 to NFR-08. FR-02 to FR-04 are covered by TC6 and TC7.

## 6.5 Limitations

- Controls C1–C3 address R1–R3 only. R4–R9 have no assigned control.
- C3 limitations (per Jayson's record): no per-event-ID deduplication within the 300-second replay window; dependence on `PAYMONGO_WEBHOOK_SECRET` being set in every deployment.
- The application source code was not inspected for this mapping. C3 details come from Jayson's control record in the report repo.
