# IAS2 – LuminaFlow InfoSec Implementation Report

Final project for **Information Assurance and Security 2 (IAS2)**: Group 2, BSIT 4-1N.

This repository holds the security assessment, implemented controls and test evidence for **LuminaFlow**, our capstone system.

> **Note:** All testing was done in a local/staging environment with synthetic or de-identified data. Screenshots are redacted: no real passwords, tokens or personal data appear in this repository.

## Contents

| Folder / File | Description |
|---|---|
| `report/` | Final report (`IAS2_Group2_LuminaFlow_Final.pdf`) and presentation slides |
| `diagrams/` | System and data-flow diagram with trust boundaries |
| `risk-register/` | Asset inventory, risk register (likelihood × impact) and security requirements |
| `controls/` | Code and notes for each implemented security control |
| `testing/` | Test-case records (expected vs. actual, pass/fail, date) |
| `evidence/` | Redacted screenshots, organized by test case |
| `awareness/` | User advisory, admin checklist and developer onboarding material |

## Implemented Security Controls

| # | Control | Risk Addressed | Owner | Status |
|---|---|---|---|---|
| C1 | Server-side authorization (RLS, column privileges, route checks) | R1 | Member 2 (Franzel) | Implemented |
| C2 | Session hardening on Supabase Auth + `lf-api` | R2 | Member 2 (Franzel) | Implemented |
| C3 | Input validation + PayMongo webhook signature check | R3 | Member 3 (Jayson) | Implemented |

Planned controls are labeled **Proposed** or **Not Implemented** in the report.

## Test Cases

| ID | Test Case | Type | Result | Tester |
|---|---|---|---|---|
| TC1 | Valid HMAC-SHA256 signed PayMongo webhook allowed | Positive | Pass | Member 3 |
| TC2 | Unauthorized, forged, and replayed webhooks denied | Negative | Pass | Member 3 |
| TC3 | Path traversal, negative amount, and invalid checkout input rejected | Negative | Pass | Member 3 |
| TC4 | Customer views own bill | Positive | Pass | Member 1 |
| TC5 | Customer cannot read another customer's bill | Negative | Pass | Member 1 |
| TC6 | Role and ownership changes denied (C1) | Negative | Pass | Member 3 |
| TC7 | Expired, tampered or revoked session rejected (C2) | Negative | Pass | Member 3 |

## Members and Roles

| Member | Role |
|---|---|
| Kyla Agapito | System Analyst & Diagram |
| Franzel Erin Bagania | Security Developer |
| Jayson Combate | Tester & Evidence Lead |
| Nyzel Cayat | Compliance, Response & Formatter |

See the contribution matrix in the final report for each member's full work.

## Responsible Disclosure

These findings are for educational use only. Do not use this material to test any system without written permission.
