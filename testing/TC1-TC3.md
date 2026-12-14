# Test Cases TC1-TC3: PayMongo Webhook Signature & Input Validation

**Tester:** Jayson Combate (Member 3) · **Date:** 2026-12-14 · **LuminaFlow commit:** `2a0cbeb46` (`dev`, PR `#411`)  
**Environment:** Next.js web app on a local development server (`http://localhost:3000`), verified with `PAYMONGO_WEBHOOK_SECRET` set in local process environment (`eslint` `0` errors, `7/7` unit tests passing, live HTTP checks). Production deployment and real PayMongo live keys were not touched.  
**Data & Redaction:** Synthetic JSON payloads, synthetic UUIDs, and a local test webhook secret only. HMAC digests are truncated (`...[REDACTED]`) and secret values are omitted (`***[REDACTED]***`).

## TC1 - Positive: valid HMAC-SHA256 signed PayMongo webhook accepted
| Field | Value |
|---|---|
| Requirement | [FR-x from Sec 5 - TBD] |
| Pre-condition | Local Next.js server running on `http://localhost:3000` with `PAYMONGO_WEBHOOK_SECRET` set; valid HMAC-SHA256 header (`t=<unix>,te=<digest>,li=`) signed over `${t}.${rawBody}` within 300s timestamp window |
| Steps | 1. Generate fresh timestamp `t` and HMAC-SHA256 signature for synthetic PayMongo event `{"data":{"type":"event","attributes":{"type":"source.chargeable"}}}`. 2. `POST http://localhost:3000/api/webhooks/paymongo` with `paymongo-signature` header. |
| Expected | `verifyPaymongoWebhookSignature` passes with `crypto.timingSafeEqual` within the 300s replay window; endpoint returns `HTTP 200` without authentication errors. |
| Actual | 2026-12-14 20:31:37 PHT, commit `2a0cbeb46`, local dev server. Signature verified cleanly; endpoint returned `HTTP 200 {"status":"ignored"}` in 135 ms (`POST /api/webhooks/paymongo 200`). |
| Status | Pass |
| Evidence | `evidence/TC1_20261214_signed-webhook-allowed.png` (`testing/TC1-TC3-terminal-output.txt`; `evidence/TC1-TC3_20261214_demo.mp4`) |

## TC2 - Negative: unauthorized, forged, and replayed webhooks denied
| Field | Value |
|---|---|
| Requirement | [FR-x Auth/Integrity - TBD] |
| Pre-condition | Local Next.js server running on `http://localhost:3000`; unauthorized payloads prepared for missing header, wrong secret + legacy bypass header, and stale timestamp (`now - 600s`) |
| Steps | 1. `(TC2a)` `POST /api/webhooks/paymongo` with no `paymongo-signature` header. 2. `(TC2b)` `POST /api/webhooks/paymongo` with forged signature digest and `x-dev-bypass-signature: true`. 3. `(TC2c)` `POST /api/webhooks/paymongo` with validly signed payload carrying timestamp `> 300s` old. |
| Expected | Fail-closed signature check rejects all three requests with `HTTP 401` before JSON parsing or Supabase writes; legacy `x-dev-bypass-signature` header is ignored. Unit suite also confirms `HTTP 500` fail-closed when `PAYMONGO_WEBHOOK_SECRET` is missing. |
| Actual | 2026-12-14 20:31:41 PHT, commit `2a0cbeb46`. `TC2a`: `HTTP 401 {"error":"No signature provided"}` (37 ms). `TC2b`: `HTTP 401 {"error":"Invalid signature"}` (35 ms). `TC2c`: `HTTP 401 {"error":"Webhook signature timestamp outside allowed window"}` (35 ms). Zero database mutations occurred. |
| Status | Pass |
| Evidence | `evidence/TC2_20261214_forged-webhook-denied.png` (`testing/TC1-TC3-terminal-output.txt`; `evidence/TC1-TC3_20261214_demo.mp4`) |

## TC3 - Negative: path traversal, negative amount, and invalid checkout input rejected
| Field | Value |
|---|---|
| Requirement | [FR-x Input Validation - TBD] |
| Pre-condition | Validly signed payloads carrying malformed/tampered input fields, plus malformed `create-checkout` body |
| Steps | 1. `(TC3a)` `POST /api/webhooks/paymongo` with valid HMAC signature and `metadata.reference_number = "../../etc/passwd"`. 2. `(TC3b)` `POST /api/webhooks/paymongo` with valid HMAC signature and `amount = -500`. 3. `(TC3c)` `POST /api/customer/payments/create-checkout` with `{"billId":"not-a-uuid","billNumber":"../bad","amount":-10}`. |
| Expected | `parsePaymongoReferenceNumber`, `validateWebhookAmountCents`, and `validateCheckoutInput` reject all invalid inputs with `HTTP 400` and clean error messages before database or PayMongo API calls. |
| Actual | 2026-12-14 20:31:45-20:31:46 PHT, commit `2a0cbeb46`. `TC3a`: `HTTP 400 {"error":"Invalid reference number format"}` (191 ms). `TC3b`: `HTTP 400 {"error":"Invalid payment amount in webhook payload"}` (61 ms). `TC3c`: `HTTP 400 {"error":"Invalid billId format."}` (735 ms). Automated unit tests (`7/7` pass) also verified underpayment tampering and invalid card parameter rejection. |
| Status | Pass |
| Evidence | `evidence/TC3_20261214_invalid-input-rejected.png` (`testing/TC1-TC3-terminal-output.txt`; `evidence/TC1-TC3_20261214_demo.mp4`) |

## Summary
| ID | Type | Result |
|---|---|---|
| TC1 | Positive: valid HMAC-SHA256 signed PayMongo webhook accepted | Pass |
| TC2 | Negative: unauthorized, forged, and replayed webhooks denied | Pass |
| TC3 | Negative: path traversal, negative amount, and invalid checkout input rejected | Pass |

Requirement IDs will be linked once Section 5 (Security Requirements) is pushed by Member 2.
