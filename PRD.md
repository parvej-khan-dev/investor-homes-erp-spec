# Investor Home’s — Product Requirements Document (PRD v3.0)

> **Vision:** *“One Platform. Complete Real Estate Business Management.”*  
> **Project Owner:** Investor Home’s Management  
> **Consolidated Architecture:** 14 Zero-Duplication Modules · 5 User Portals · 10-Level Sales Hierarchy (`L1 President → L10 SO`) · Dual MLM Commission Waterfalls · Dynamic `franchise_plans` DB · 12 Third-Party Integrations  
> **Companion Interactive Spec (PDF-exportable):** [investor_homes_detailed_spec.html](./investor_homes_detailed_spec.html)

---

## 1. Executive Summary & Ecosystem

Investor Home’s requires a centralized, cloud-based, multi-brand Real Estate ERP + CRM + Sales Management platform uniting supply, distribution, investment, and buyer self-service on one shared backend (`Investor Home’s`, `Arsh Realty`, `Arsh Infra`, and future brands).

```text
Builder Portal (Supply)
   └──► Admin Web Panel (Approvals, Pricing, Plans, Finance, RBAC)
           ├──► Franchise Portal (Dynamic Plans · No Buy/Sell · Locked Plots)
           └──► Agent App [Android + iOS] & Dashboard (L1 Pres → L10 SO + MLM ₹10k Tree)
                   └──► Customer Portal (Browse · Buy · Payments · Receipts · Docs)
```

---

## 2. Finalized 5 User Portals

| Portal | Platform | Core Scope | Hard Guardrails |
| :--- | :--- | :--- | :--- |
| **Admin** | Web Admin Panel & Dashboard | Full control, Builder listing approvals, `franchise_plans` CRUD, pricing, payouts, RBAC, 16 reports & audit logs | Cannot edit/delete `audit_logs` |
| **Agent** | Mobile App (**Android + iOS**) + Dashboard | Leads, calls, WhatsApp, site visits, live plot map & holds, booking requests, ₹10k referral invites, L1–L10 downline tree & commissions | `PENDING_FEE` agents locked until ₹10k paid |
| **Customer** | Web Portal (Mobile-Responsive) | Browse live verified projects, instant cost sheet, online buy/token, payment schedule, receipts & KYC vault | Scoped strictly to own bookings/docs |
| **Builder** | Builder Web Portal | Upload & manage **Plots, Flats, and Villas**, rate cards, images, brochures, RERA/legal docs | Listings stay `PENDING_REVIEW` until Admin approves |
| **Franchises** | Investor Web Portal | View assigned DB plan, invested plots (`FRANCHISE_LOCKED`), maturity countdown, agreements, alerts & payouts | Starts **`PENDING_APPROVAL`** (Admin approval req.) · **No buy/sell** (`HTTP 403`) |

> **Initial Account Status Rule:** Only **`CUSTOMER`** starts directly as **`ACTIVE`** upon OTP verification. **`FRANCHISE`**, **`AGENT` (Salesman)**, and **`BUILDER`** all start pending and require explicit **Admin approval** before activation.

---

## 3. Consolidated 14-Module Architecture (Duplicates Removed)

*Consolidation notes vs. earlier draft:*
- Merged **Sales Hierarchy (`L1 President → L10 SO`) + Agent ₹10,000 Joining Fee + MLM Downline Tree** into **`MOD-11`** (eliminating duplicate `sponsor_id`, `hierarchy_level`, and cycle-check fields).
- Merged **Analytics/16 Reports + Notifications + Audit Trail + Backups + Ownership** into **`MOD-14`** (single cross-cutting governance module).

| ID | Module | Phase | Key Scope |
| :--- | :--- | :---: | :--- |
| **MOD-01** | Auth, Multi-Brand Tenancy & RBAC | MVP | OTP/Password/2FA, `company_id` isolation, dynamic per-user RBAC, Franchise `HTTP 403` policy |
| **MOD-02** | Projects, Multi-Asset Inventory & RERA Vault | MVP | Builder upload (`Plots / Flats / Villas`), Admin approval (`DRAFT → PENDING_REVIEW → LIVE`), dynamic Cost Sheet (`PLC + Floor Rise + GST + TDS 194-IA`), RERA/QPR docs |
| **MOD-03** | Interactive Digital Plot Map & Atomic Locking | MVP | Clickable SVG/Canvas plot map + Flat Stack Chart, 6 statuses incl. `FRANCHISE_LOCKED`, `FOR UPDATE` race lock + WebSocket live sync |
| **MOD-04** | Lead CRM, Deduplication & Portal Capture | MVP | 14+ sources (`FB/IG/Google/Web/99acres/MagicBricks/Housing`), 10-stage pipeline, mobile dedup timeline, source-protection lock window |
| **MOD-05** | Lead Auto-Assignment & SLA Engine | MVP | Round Robin, Location, Project & Performance routing, On-Duty/On-Leave toggle, SLA escalation & audited bulk transfer |
| **MOD-06** | WhatsApp Business API, SMS (DLT) & Cloud Calling | Growth | 9 automated WA templates, Meta callbacks, opt-out compliance, Exotel click-to-call + consent recording, DLT SMS fallback |
| **MOD-07** | Site Visit Management & GPS Check-In | MVP | Scheduling, pickup/drop, 5 statuses, geo-fenced check-in, mandatory post-visit feedback & shortlisted units |
| **MOD-08** | Online Booking & Atomic Checkout | MVP | Customer self-book + Agent booking request, sequential Booking ID, frozen `cost_sheet_snapshot` & `hierarchy_snapshot`, idempotency, cancellation/refunds |
| **MOD-09** | Payment Schedule, Demands & Collection Ledger | MVP | 5 payment types, EMI & Construction-Linked Plans, live Sale/Collection/Outstanding/Overdue KPIs, 7/0/+3/+7 reminders, late interest, cheque bounce reversal |
| **MOD-10** | PDF Document Engine, e-Sign & Cloud File Vault | Growth | 7+ branded PDFs (Receipts, Allotment, Demand, Agreement, Statements, Joining Receipt), QR verify, Aadhaar e-Sign/e-Stamp, private AES-256 S3 signed URLs |
| **MOD-11** | Sales Hierarchy (`L1→L10`), ₹10k Joining & MLM Tree | MVP | Reversed hierarchy (`L1 President → L10 SO`), ₹10,000 fee-gated activation, referral link/QR, Closure Table/Materialized Path tree, monthly targets, leaderboards & Tour/Car/Cash schemes |
| **MOD-12** | Dual Commission Engine (Joining L1–L6 & Sale L1–L10) | Growth | Exact DB-editable waterfalls below + milestone release gating, TDS deduction, payout UTR & cancellation clawback |
| **MOD-13** | Dynamic Franchise Plans & Plot Investor Portal | MVP | DB-driven `franchise_plans` CRUD, frozen `plan_snapshot_json`, `FRANCHISE_LOCKED` plot freeze, 90/60/30/7d alerts, maturity Renew/Settle/Release |
| **MOD-14** | Dashboards, 16 Reports, Search, Audit & Ownership | Growth | Role dashboards, all 16 XLSX/PDF reports, `<200ms` global search, notification matrix, append-only `audit_logs`, daily backups & 100% ownership handover |

---

## 4. Exact Business Rules & Formulas

### 4.1 Reversed 10-Level Sales Hierarchy
`L1` **President** → `L2` **VP** → `L3` **GM** → `L4` **AGM** → `L5` **BDM** → `L6` **Manager** → `L7` **RM** → `L8` **SM** → `L9` **SH** → `L10` **SO**

### 4.2 Agent Joining Fee & MLM Network (`MOD-11`)
- Default Joining Fee: **₹10,000** (Admin-configurable, GST receipt generated on payment).
- New sub-agent starts as `PENDING_FEE` (referral link disabled, plot hold disabled) until PG webhook or Admin bank approval flips status to `ACTIVE`.
- Every `ACTIVE` Agent receives a unique `referral_code` / invite link / QR to recruit sub-agents recursively down to `Level 10+` with sponsor lock and graph cycle prevention.

### 4.3 Waterfall A — Direct Agent Joining Bonus *(from ₹10,000 Fee · Strictly Stops at `L6`)*
| Level | L1 | L2 | L3 | L4 | L5 | L6 | L7+ | Total Paid | Company Share |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bonus (₹)** | **₹3,000** | **₹2,000** | **₹1,000** | **₹800** | **₹500** | **₹200** | **₹0** | **₹7,500** | **₹2,500** |

### 4.4 Waterfall B — Property Sale Commission *(% of Deal Amount · Strictly Stops at `L10`)*
| Level | L1 | L2 | L3 | L4 | L5 | L6 | L7 | L8 | L9 | L10 | L11+ | Max Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **% of Deal** | **8%** | **5%** | **3%** | **2%** | **1%** | **0.5%** | **0.25%** | **0.25%** | **0.25%** | **0.25%** | **0%** | **20.5%** |

*Worked example on a ₹10,00,000 deal:* L1 ₹80,000 · L2 ₹50,000 · L3 ₹30,000 · L4 ₹20,000 · L5 ₹10,000 · L6 ₹5,000 · L7–L10 ₹2,500 each (**Total ₹2,05,000**).

### 4.5 Dynamic Franchise Plans (`franchise_plans` DB Table — `MOD-13`)
| Seeded Example Plan | Investment | Term | Maturity Return | Status Handling |
| :--- | :---: | :---: | :---: | :--- |
| Plan 1 *(Editable)* | **₹10,00,000** | **1 Year** (`365d`) | **₹20,00,000** | Plot stays `FRANCHISE_LOCKED` until Admin settles |
| Plan 2 *(Editable)* | **₹20,00,000** | **4 Years** (`1,460d`) | **₹50,00,000** | Frozen via `plan_snapshot_json` |
| Plan 3 *(Editable)* | **₹50,00,000** | **10 Years** (`3,650d`) | **₹1,00,00,000** | Renew / Settle w/ UTR / Release Plot |

---

## 5. Third-Party Integrations (12 Total — Indicative 2025–2026 India Rates)

- **Core (7):** WhatsApp Business API (`₹3.5k–₹32k/mo`), SMS Gateway + TRAI DLT (`₹5,900/yr` + `₹0.8k–₹7.5k/mo`), Cloud Calling/Exotel (`₹2.8k–₹24k/mo`), Google Maps Platform (`₹0–₹6.5k/mo`), Cloud Hosting/DB/S3 (`₹4.5k–₹38k/mo`), Firebase FCM + Google Play Console (`$25` one-time), Apple Developer Program (`$99/yr ≈ ₹708/mo` for Agent iOS App).
- **Growth (3):** Payment Gateway/Razorpay (`₹0` setup, `2% + GST/txn`), Transactional Email/SES (`₹200–₹1.8k/mo`), Meta/Google Lead Ads Webhooks (`₹0–₹2.5k/mo`).
- **Enterprise (2):** Aadhaar e-Sign/e-Stamp (`Leegality ₹25/sign`), Accounting Sync (`Zoho Books ₹749–₹4,999/mo`).

---

## 6. Ownership, Security & Legal Checklist

1. **100% Ownership:** Source code (Git), DB schema/data, Cloud/AWS, Domain, WhatsApp API, DLT, Payment Gateway, Play Console & Apple Developer accounts MUST be owned by **Investor Home’s**.
2. **Pre-Launch Legal Review Required:**
   - Joining-fee **₹7,500** recruitment-bonus split (`L1–L6`) under India’s Direct Selling / Prize Chits regulations.
   - Fixed multi-fold return Franchise plans (`₹10L→₹20L`, `₹20L→₹50L`, `₹50L→₹1Cr`) under **SEBI CIS / RBI NBFC / BUDS Act** disclosures.
3. **Open Config Decisions:**
   - Is **₹10,000** joining fee inclusive or exclusive of 18% GST?
   - Minimum buyer payment % required to unlock Property Sale Commissions (e.g., 25%)?
   - Default Hold TTL for Agents (e.g., 15 min checkout / 24 hr Admin hold)?
   - Should Lead-Tagging source protection lock for 30 or 60 days?

---

## 7. Delivery Roadmap (9 Phases · ~20 Weeks Indicative) & Vendor Packages

- **P1 (W1–2):** Requirements + UI/UX Prototypes → **P2 (W3–5):** Auth, RBAC, Lead CRM & Auto-Assign → **P3 (W5–7):** Multi-Asset Projects, Builder Approval, Plot Map & Lock → **P4 (W7–9):** Bookings, Payments & PDF Engine → **P5 (W9–11):** Hierarchy, ₹10k MLM Tree, Franchise Plans & Dual Commissions → **P6 (W11–14):** Agent App (`Android + iOS`) → **P7 (W14–16):** WhatsApp, SMS, Calling, Maps, PG & Ads APIs → **P8 (W17–18):** QA, Race-Lock Load Test & Security Audit → **P9 (W19–20):** Production Deploy, Handover & Training.
- **Vendor Quote Packages:** **Basic** (single-brand CRM/plots) · **Professional** *(Recommended)* (full plot map, Android+iOS Agent app, MLM/commissions, Franchise plans, WA/SMS/Calls, 16 reports) · **Enterprise** (multi-brand, e-Sign, accounting sync, dedicated SLA).
