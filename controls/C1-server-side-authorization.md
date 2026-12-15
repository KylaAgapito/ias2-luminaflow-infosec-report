# Control C1: Server-Side Authorization

**Control ID:** C1  
**Owner:** Franzel Erin Bagania (Member 2, Security Developer)  
**Risk addressed:** R1, broken access control between customers and roles  
**Requirements:** FR-02 (primary), FR-01 (existing, unchanged)  
**Test case:** TC6 (`testing/TC6-TC7.md`)  
**Status:** **Implemented (code merged to `dev`); verification pending.** The code is merged and was run against the dev database by the developer. TC6 has not been executed yet, so no pass is claimed. The *Actual* and *Status* fields in `testing/TC6-TC7.md` are filled in by the tester.

| Item | Value |
|---|---|
| LuminaFlow branch | `feat/ias2-c1-server-side-authorization` (to `dev`) |
| Pull request | [KylaAgapito/LuminaFlow#413](https://github.com/KylaAgapito/LuminaFlow/pull/413), approved and merged |
| Merge commit | `8299ce91` (code commit `a55252e1`) |
| Database migration | `20261216_c1_server_side_authorization.sql`, applied to the team's **dev** Supabase project on 2026-12-16 (rollback file included) |

---

## 1. Security objective
A user can read or change only what their role needs, and the **database and server enforce it**, not just the screens. A request made straight to the API with a stolen or ordinary login must be refused the same way as one made through the web page.

## 2. Vulnerabilities found and fixed
Found by inspecting the live RLS policies and column grants on 2026-12-15, then reproduced with a synthetic customer session inside a transaction that was rolled back (no data changed).

| # | Finding | Before C1 |
|---|---|---|
| 1 | Any signed-in user could change their own `profiles.role` and `is_active`. | A customer set `role = 1` (IT Admin) on their own row; the update succeeded. Policies elsewhere trust `profiles.role`, so this was a full privilege escalation. |
| 2 | `skip_flag_reports` (field-damage reports) allowed anonymous read, insert and update. | Anyone holding the public anon key could read and edit every report. |
| 3 | `outage_incidents`, `scheduled_interruptions`, `interruption_areas`, `community_impact_content` accepted writes from any signed-in user. | A customer's session could update or delete outage records and public content. The web app checked the module grant, but the database did not. |
| 4 | The Meter Reader role could read billing, payment and customer-contact tables through "any staff" policies. | A meter reader's session returned all 51 billing records. |
| 5 | `POST /api/customer/payments/create-checkout` had no login check and used the service-role client. | Any caller could start a checkout for any bill id. |
| 6 | `GET /api/cron/disconnection-notices` had no secret ("for now, we allow it"). | Anyone on the internet could trigger customer notifications. |

## 3. What was implemented
**Database (`lf-api/migrations/20261216_c1_server_side_authorization.sql`)**
1. Helper functions `current_staff_role()`, `is_active_staff()`, `has_module_access(module, level)`. The last one mirrors the web app's module check (`lib/auth/module-access.ts`): IT Admin always passes; others need an active module grant, and `edit` implies `view`.
2. `profiles`: clients keep UPDATE on cosmetic columns only (name, phone, avatar, username). `role`, `is_active`, `force_password_change`, `created_by`, `id` can be changed only by the server (service role). A second layer, the trigger `profiles_block_privileged_changes`, refuses those changes from client roles even if a grant is added back later.
3. `skip_flag_reports`: anonymous access removed. A reader can insert and edit only their own *pending* reports, for their own assignments. Reading needs ownership or the Meter Reading Hub module.
4. Outage, interruption and community tables: writes need the same module `edit` grant the server action already requires. Public reads that the landing page and customer dashboard use are kept.
5. Billing, payment, payment-method, customer-profile and reconnection-bill policies now exclude the Meter Reader role.

**Application routes**
6. `create-checkout`: requires a signed-in customer and only finds the bill if it belongs to them (a bill that is not theirs looks the same as a missing one).
7. `cron/disconnection-notices`: requires `Authorization: Bearer <CRON_SECRET>`, compared in constant time; if `CRON_SECRET` is not set, nobody is authorized. Same rule as lf-api's `/cron/overdue-bills`.

## 4. Source files
- `lf-api/migrations/20261216_c1_server_side_authorization.sql`
- `lf-api/migrations/20261216_c1_server_side_authorization_rollback.sql`
- `lf-api/tests/sql/c1_authorization_probes.sql` (repeatable probes, rolls itself back)
- `lf-webapp/app/api/customer/payments/create-checkout/route.ts`
- `lf-webapp/app/api/cron/disconnection-notices/route.ts`

## 5. How it works (plain language)
Supabase evaluates a row-level-security policy for every database request made with a user's login, including requests sent straight to the API, so these rules apply even if the website is bypassed. The server's own admin connection skips them by design, which is why the two API routes above also check the caller themselves.

## 6. Verification procedure
1. Run `lf-api/tests/sql/c1_authorization_probes.sql` in the Supabase SQL editor (dev project). It impersonates a customer, meter reader, supervisor, encoder, admin and anonymous caller, prints one result per probe, then rolls everything back. Expected results are listed at the top of the file.
2. Browser check as a customer (same method as TC5): run an update on your own `profiles` row setting `role` to 1. Expected: permission denied; role unchanged.
3. `POST /api/customer/payments/create-checkout` with no login: 401. With another customer's bill id: "Bill not found". `GET /api/cron/disconnection-notices` without the secret: 401.

## 7. Developer pre-check (not a test result)
On 2026-12-15 a 20-probe baseline on the dev database reproduced findings 1 to 4 (inside rolled-back transactions). The migration was applied on 2026-12-16 and the saved probe script (26 probes) then returned the expected result for every probe. The two routes passed type-checking and the project build, and a locally started build answered 401 to an unauthenticated checkout request and to cron requests with no secret, a wrong secret, and a same-length wrong secret. The permitted paths of the two routes were not exercised, to avoid writing to the shared database. These are the developer's own checks; TC6 is executed and recorded by the tester.

## 8. Limitations and residual risk (for Sections 9 and 12)
- `staff_accounts` is still readable by every signed-in user (customer pages join it for the assigned staff member's name). Narrowing it needs a column-level or view-based change to those pages. **Not Implemented.**
- Staff roles other than Meter Reader can still read each other's data through the broader "any staff" policies. Per-module read rules for every table are **Not Implemented**.
- The service-role key bypasses RLS by design; any server code using it must do its own check (as the two routes above now do). Other service-role routes were not re-audited in this control.
- `CRON_SECRET` must be set in the deployment and sent by the scheduler, or the cron endpoint will refuse every call.
- Tested against the dev database with synthetic data only; the production database was not touched.
