# Test Cases TC4–TC5: Customer Bill Isolation

**Tester:** Kyla Agapito (Member 1) · **Date:** 2026-12-13 · **LuminaFlow commit:** `ffbcfe49`
**Environment:** web app on a local development server, connected to the team's development Supabase project (non-production, synthetic data only). The production deployment was not tested.
**Accounts:** Customer A = a dummy customer account (identity redacted). The target bill in TC5 belongs to a different dummy customer.

## TC4 – Positive: customer views own bill
| Field | Value |
|---|---|
| Requirement | [FR-x from Sec 5 – TBD] |
| Pre-condition | Logged in as Customer A |
| Steps | 1. Log in at `/auth/login/customer` as Customer A. 2. Open `/customer/bills` → bill `TEST-BILL-A-001` (`/customer/bills/<A bill_id>`). |
| Expected | Bill detail loads and shows only Customer A's data. |
| Actual | 2026-12-13, commit `ffbcfe49`, local dev server + team dev Supabase. Logged in as Customer A. `/customer/bills/d87f3350-…` loaded the Statement View for bill 000000040 (period 2026-09) with Customer A's own consumer profile, account and meter only. |
| Status | Pass |
| Evidence | `evidence/TC4_20261213_own-bill.png` (name, account number, address, meter serial redacted) |

## TC5 – Negative: customer cannot read another customer's bill
| Field | Value |
|---|---|
| Requirement | [FR-x RBAC/RLS – TBD] |
| Pre-condition | Logged in as Customer A; know a bill ID that belongs to Customer B |
| Steps | 1. Open `/customer/bills/<B bill_id>` while logged in as Customer A. 2. With Customer A's session, run `supabase.from('billing_records').select('*').eq('bill_id','<B bill_id>')` from the browser console. |
| Expected | Step 1: 404 page. `fetchStatementDetails` (`lf-webapp/app/customer/bills/actions.ts:172`) uses the admin client but filters by the session's own `customer_id`, so no row matches. Step 2: `data: []` with no error. RLS policy `customers select own billing records` allows only rows where `customer_id` belongs to `auth.uid()`. No Customer B data shown. |
| Actual | 2026-12-13, commit `ffbcfe49`, local dev server + team dev Supabase. Logged in as Customer A. Step 1: `/customer/bills/1891e97f-…` (another customer's bill) returned the 404 page; server log: "Error fetching statement details". Step 2: direct PostgREST request with Customer A's session returned HTTP 200 with `[]`. No other customer's data shown. |
| Status | Pass |
| Evidence | `evidence/TC5_20261213_idor-denied.png` (404 page and console output; no token or key shown) |

Names verified against the LuminaFlow repo (commit ffbcfe49): table `billing_records`, route `/customer/bills/[id]`. Step 1 of TC5 tests the server-side ownership check, not RLS (the admin client bypasses RLS). Step 2 tests RLS.

## Summary
| ID | Type | Result |
|---|---|---|
| TC4 | Positive: customer views own bill | Pass |
| TC5 | Negative: customer cannot read another customer's bill | Pass |

Requirement IDs will be linked once Section 5 (Security Requirements) is final.
