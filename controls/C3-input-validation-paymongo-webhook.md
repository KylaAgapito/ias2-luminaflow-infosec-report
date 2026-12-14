# Control C3: Input Validation and PayMongo Webhook Signature Hardening

**Owner:** Jayson Combate (Member 3 - Tester & Evidence Lead)  
**LuminaFlow Merge Commit:** `2a0cbeb46` (PR `#411`, branch `feat/ias2-c3-webhook-validation` -> `dev`)  
**Code Commit:** `9a528b7b0` (`fix(security): harden PayMongo webhook signature and payment input validation`)  
**Status:** Implemented (verified via `eslint`, `7/7` unit tests, and `TC1-TC3` live checks)

---

## 1. Risk Addressed
Previously, `POST /api/webhooks/paymongo` failed **open** whenever `PAYMONGO_WEBHOOK_SECRET` was omitted (logging a warning and accepting unauthenticated webhook requests), honored an `x-dev-bypass-signature: true` header in development, compared digests with standard string inequality (`!==`), lacked timestamp freshness validation against replay attacks, and accepted untrusted checkout amounts/references without strict format or sufficiency checks.

---

## 2. Files Changed in LuminaFlow (`dev @ 2a0cbeb46`)
1. `lf-webapp/lib/validation/paymongo.ts` *(new shared helper)*
   - `verifyPaymongoWebhookSignature`: Fail-closed when `PAYMONGO_WEBHOOK_SECRET` is unset (`500`), enforces `t=<unix>,te=<hex>,li=<hex>` parsing, validates `300s` replay window, and uses `crypto.timingSafeEqual`.
   - `parsePaymongoReferenceNumber`: Enforces strict UUID + safe `billNumber` patterns (`RECON::<uuid>` or `<uuid>::<billNumber>`) and blocks path traversal / malformed identifiers (`400`).
   - `validateWebhookAmountCents` & `isPaidAmountSufficient`: Validates non-negative integer centavos and ensures paid webhook amounts cover DB `total_amount_due` on success events.
   - `validateCheckoutInput` & `parseCardPaymentDetails`: Validates UUIDs, positive finite amounts, allow-listed `paymentMethod` values, and optional card fields.
2. `lf-webapp/app/api/webhooks/paymongo/route.ts`
   - Removed `x-dev-bypass-signature` and the unset-secret bypass.
   - Enforces signature check before JSON parsing, validates payload schema/reference/amount, blocks underpaid `"paid"` payloads, adds an `already_paid` idempotency guard, and sanitizes internal error responses.
3. `lf-webapp/app/api/customer/payments/create-checkout/route.ts`
   - Enforces JSON body validation, `validateCheckoutInput`, bill status check, and DB `total_amount_due` sufficiency check.
4. `lf-webapp/app/api/customer/payments/create-intent/route.ts` & `lf-webapp/app/api/customer/payments/create-recon-intent/route.ts`
   - Enforces JSON parsing, UUID/checkout/card input validation, and bill amount validation.
5. `lf-webapp/lib/validation/paymongo.test.ts` *(new unit suite)*
   - `7` Node.js `node --test` assertions covering `TC1` valid signatures, `TC2` missing secret / forged / stale replay webhooks, and `TC3` malformed references / underpayment / invalid checkout inputs.

---

## 3. Limitations & Residual Risk (For Sections 9 & 12)
1. **300-second replay window without per-event-ID deduplication:** Identical signed non-settling webhook payloads can be replayed within 5 minutes (settled `paid` events short-circuit via `already_paid`).
2. **Environment secret dependency:** Fail-closed checks require `PAYMONGO_WEBHOOK_SECRET` to be configured in every active deployment environment.
3. **Other surfaces out of scope of C3:** Direct Supabase Storage client uploads in mobile (`photoUpload.ts`) and unencrypted local SQLite cache (`WatermelonDB`) remain open / proposed for future controls.
