# Preliminary Risk-to-Control Mapping (Section 6)

Owner: Franzel (Member 2).

> **Revision note (2026-12-15).** Updated after the merge of Jayson's C3 record and TC1–TC3 into the report repo. **C3 is Implemented** (PR #411 merged to `dev`, per Jayson's record). **C1 and C2 are not:** their pull requests are not yet merged into `dev`.

## 6.1 Controls

| Control | Scope | Owner | Status |
|---|---|---|---|
| C1 | Server-side authorization (RLS and role checks). **Provisional:** inferred from priority (1) in Section 1; confirm against the agreed C1 definition | Franzel | Proposed |
| C2 | Session hardening on Supabase Auth + `lf-api` | Franzel | Proposed |
| C3 | Input validation and PayMongo webhook signature hardening: fail closed without a secret, 300 s replay window, strict reference and amount validation, checkout input validation. Record: `controls/C3-input-validation-paymongo-webhook.md` | Jayson | Implemented (PR #411 merged to `dev`, merge commit `2a0cbeb46`; TC1–TC3 Pass) |

## 6.2 Mapping

| Risk | Requirements | Control | Owner | Expected evidence | Priority | Status |
|---|---|---|---|---|---|---|
| R1 | FR-01, FR-02, NFR-01 | C1 (FR-01 already covered by existing controls) | Franzel | Merged PR; allowed and denied screenshots for staff roles | 1 – Critical | C1 Proposed |
| R2 | FR-03, FR-04, NFR-01, NFR-03 | C2 | Franzel | Merged PR; expired or revoked session rejected | 2 – High | C2 Proposed |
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
| Dec 15 | Review Sections 4–5; confirm C1 scope | Franzel, team | In progress |
| Dec 17 | C1 pull request opened and reviewed | Franzel | Proposed |
| Dec 19 | C2 pull request opened and reviewed | Franzel | Proposed |
| Dec 20 | Merge C1 and C2 into `dev` | Franzel | Proposed |
| Dec 21 | Run tests for C1 and C2; collect redacted evidence | Jayson | Proposed |
| Dec 22 | Update statuses and Section 9 reassessment | Franzel, Jayson | Proposed |

## 6.4 Test traceability

| Test | Scenario | Requirements | Control | Result |
|---|---|---|---|---|
| TC1 | Valid signed PayMongo webhook accepted (positive) | FR-05 | C3 | Pass (2026-12-14, `2a0cbeb46`) |
| TC2 | Missing, forged and stale-signature webhooks denied (negative) | FR-05 | C3 | Pass (2026-12-14, `2a0cbeb46`) |
| TC3 | Traversal reference, negative amount and invalid checkout input rejected (negative) | FR-06 | C3 | Pass (2026-12-14, `2a0cbeb46`) |
| TC4 | Customer views own bill (positive) | FR-01 | Existing | Pass (2026-12-13, `ffbcfe49`) |
| TC5 | Customer cannot read another customer's bill (negative) | FR-01 | Existing | Pass (2026-12-13, `ffbcfe49`) |
| TC6 (suggested) | Staff role denied on a route or table outside its role; permitted role allowed | FR-02 | C1 | Pending (not yet written) |
| TC7 (suggested) | Expired, altered or revoked session rejected by `lf-api` and the web app | FR-03, FR-04, NFR-03 | C2 | Pending (not yet written) |

**Requirement fields to fill in** (the test files still show "[FR-x – TBD]"):
- Kyla, `testing/TC4-TC5.md`: TC4 and TC5 → FR-01.
- Jayson, `testing/TC1-TC3.md`: TC1 → FR-05; TC2 → FR-05; TC3 → FR-06.

**No dedicated test yet:** FR-02, FR-03, FR-04, FR-07, FR-08, FR-09 and NFR-01 to NFR-08. C1 and C2 are the two controls without a test, so TC6 and TC7 are needed before they can be marked Implemented. The tester for them has not been assigned.

## 6.5 Limitations

- Controls C1–C3 address R1–R3 only. R4–R9 have no assigned control.
- C3 limitations (per Jayson's record): no per-event-ID deduplication within the 300-second replay window; dependence on `PAYMONGO_WEBHOOK_SECRET` being set in every deployment.
- The application source code was not inspected for this mapping. C3 details come from Jayson's control record in the report repo.
