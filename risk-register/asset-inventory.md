# Asset Inventory and Data Classification

Section 3 of the final report. Owner: Kyla Agapito (Member 1).

Assets are classified on a four-level scale: Public (no harm if disclosed), Internal (minor harm), Confidential (personal or financial data; harm to customers or the cooperative), and Restricted (secrets whose exposure gives an attacker wide control). Impact is rated for Confidentiality (C), Integrity (I), and Availability (A) as High, Medium, or Low.

**Table 4. Asset inventory and data classification**

| ID | Asset | Description | Class. | C / I / A | Impact if compromised |
|---|---|---|---|---|---|
| A1 | Supabase PostgreSQL database | Customers, meters, readings, bills, payments, accounts | Confidential | H / H / H | Mass exposure of customer personal data (RA 10173 breach); altered bills |
| A2 | User accounts (customer and staff) | Supabase Auth identities, roles, module access | Confidential | H / H / M | Account takeover; staff account could alter readings or approve bills |
| A3 | Password hashes and session tokens | Stored hashes, JWTs, refresh tokens, cookies | Restricted | H / H / L | Impersonation of any user until tokens expire or are revoked |
| A4 | Supabase service-role key and JWT secret | Server-side keys that bypass RLS | Restricted | H / H / H | Full read/write of the whole database, bypassing all RLS |
| A5 | PayMongo secret key and webhook secret | Payment API key; signature secret | Restricted | H / H / M | Forged payment confirmations; fraudulent API calls |
| A6 | Meter photo storage bucket | Photo proof of each reading | Confidential | M / H / M | Disputed readings lose evidence; photos may show customer premises |
| A7 | Mobile local database (WatermelonDB) | Offline route, customer, and reading cache on the phone | Confidential | M / H / M | Lost or stolen phone exposes route customer data; tampered readings before sync |
| A8 | Web app and API endpoints | Next.js routes, PayMongo webhook, FastAPI, Edge Functions | Internal | M / H / H | Unauthorized actions, forged webhooks, service outage |
| A9 | Audit and event logs | Service request events, reading reviews, app logs | Internal | M / H / M | Attacks go undetected; no evidence for incident response |
| A10 | Source code repository | GitHub monorepo and CI/CD workflows | Internal | M / H / M | Leaked secrets in history; malicious change deployed through CI |
| A11 | Rate configurations and billing rules | Rate items, surcharge policy, billing date offsets | Internal | L / H / M | Every bill computed wrongly |

The highest-value assets are the Restricted secrets (A3–A5), because one leak bypasses every other control, and the central database (A1), because it holds the personal and financial data protected by RA 10173. These assets drive the risk ranking in Section 4.
