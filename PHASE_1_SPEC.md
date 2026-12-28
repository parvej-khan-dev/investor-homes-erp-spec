# Investor Home’s — Phase 1 Specification & Build Plan (MVP)

> **Status:** Locked & Ready for Engineering  
> **Platforms (Phase 1):** Web App (`Admin`, `Builder`, `Agent Dashboard`, `Customer Catalog`, `Franchise Shell`) + **Agent Mobile App (Android + iOS — Phase 1 features only)**  
> **Companion Interactive Doc:** [phase_1_spec.html](./phase_1_spec.html) *(Includes Light/Dark mode, animated flows, live calculator & PDF export)*  
> **Parent Master PRD:** [PRD.md](./PRD.md)

---

## 1. Locked Phase 1 Scope Decisions

| Decision | Confirmed Phase 1 Rule |
| :--- | :--- |
| **Client Platforms** | **Web App** + **Agent Mobile App (Android + iOS)** scoped strictly to the 3 Phase 1 modules below |
| **₹10,000 Joining Fee** | **Manual Admin verification only** — recruit uploads UPI/NEFT/Cash proof + UTR → Admin approves *(Razorpay/Cashfree PG deferred to Phase 2)* |
| **GST on ₹10,000 Fee** | **Inclusive of 18% GST** → Taxable Base **₹8,474.58** + GST **₹1,525.42** = **₹10,000.00** *(rules DB-editable)* |
| **Builder Publishing** | **Auto-Live after account approval** — once Admin approves a Builder account, new projects & inventory publish `LIVE` immediately *(Admin can Pause/Archive anytime)* |
| **Sale Commission Trigger** | **Minimal Record Sale / Booking Entry form** (Unit + Buyer + Deal Value + Payment % + Agent) freezes `L1–L10` upline snapshot and computes commissions |

### Explicitly Deferred to Phase 2+ *(Out of Scope for Phase 1)*
- Online Payment Gateway (Razorpay / Cashfree) & automated installment/EMI demand schedules
- Full CRM Lead auto-assignment, 99acres/MagicBricks webhooks, Meta/Google Ads integrations
- WhatsApp Business API automation & Exotel cloud calling / call recording
- Interactive CAD/SVG polygon plot map editor (Phase 1 uses fast tabular/grid inventory status cards!)
- Aadhaar e-Sign / e-Stamping, Zoho Books / Tally accounting sync, advanced 16-report analytics & AI scoring

---

## 2. Pillar 1 — Projects & Inventory (`Admin` + `Approved Builder`)

### 2.1 Builder Account Gate (Auto-Live on Approval)
- Builder submits registration + business KYC (`company_name`, `RERA ID`, `GSTIN`, `PAN`, `title/auth proof`).
- Account starts as `BUILDER_PENDING_APPROVAL` → cannot create or publish projects yet.
- Admin reviews & clicks **Approve Builder** → account flips `ACTIVE`.
- **Phase 1 Rule:** Once `ACTIVE`, any project or unit (Plots / Flats / Villas) created by that Builder publishes **`LIVE` immediately** (no per-project review queue). Admin retains **Pause / Unpublish / Archive** override with mandatory Audit Log reason.

### 2.2 Supported Asset Types & Fields
- **Plots:** Plot #, Dimensions (`30×45 ft`), Area (`sq.yd`), Rate/sq.yd, Facing, Road Width (`ft`), Corner/Park PLC flag.
- **Flats:** Tower, Floor, Unit #, BHK, Carpet & Super Built-up Area (`sq.ft`), Rate/sq.ft, Floor Rise, Parking.
- **Villas:** Villa #, Plot Area + Built-up Area, Bedrooms, Floors, Rate, PLC.
- **Shared Project Fields:** `company_id` (Investor Home’s / Arsh Realty / Arsh Infra), Project Name, Location, Google Map pin, Total Land Area, RERA #, Development Status, Images, Brochure PDF, Legal docs.
- **Phase 1 Unit Statuses:** `AVAILABLE` · `HOLD` · `BOOKED` · `SOLD` · `CANCELLED` · `FRANCHISE_LOCKED` *(read-only flag reserved for Franchise allocations)*.
- **Bulk Import:** CSV/Excel upload with dry-run validation preview (catches duplicate unit numbers before committing).
- **Minimal Price Snapshot:** Dynamic cost-sheet helper (`Base Price + PLC + Dev Charges + GST + 1% TDS note if ≥ ₹50L`). Editing a rate affects **only `AVAILABLE` units**.

---

## 3. Pillar 2 — Complete Auth & User Registration Flow (All 5 Roles)

### 3.1 Auth & Security Baseline
- **Password + Optional 2FA:** Admin, Builder, Franchise (`Email/Mobile + bcrypt/argon2 password + optional TOTP/OTP 2FA`).
- **Mobile OTP + Password:** Agent (`Android + iOS + Web`) & Customer (`Web`).
- **Tokens:** Short-lived JWT Access Token (15 min) + Rotating Refresh Token (30d, device-bound, revocable sessions).
- **Multi-Brand Isolation:** `company_ids[]` scoping on every query.
- **Hard Guardrail:** `FRANCHISE` role receives `HTTP 403` on all property buy, sell, lead, booking, and commission endpoints.
- **Audit Logging:** Every login success/failure, role change, Builder approval, fee approval, and rate edit writes `actor_id`, `IP`, `timestamp`, `before_json`, `after_json`.

### 3.2 Registration Matrix by Role

| Role | Entry Path | Starting Status | Activation Gate | Platform in Phase 1 |
| :--- | :--- | :--- | :--- | :--- |
| **Customer** *(only direct-active public role)* | Self-signup via Mobile OTP | **`ACTIVE`** | OTP verified (direct immediate access) | Web Catalog (Browse + View Own Purchases) |
| **Agent / Salesman** | Self-signup **with Referral Code/Link** (or Admin root) + KYC + **₹10,000 fee proof upload** | `PENDING_FEE` → **`PENDING_APPROVAL`** | **Admin approves KYC + UPI/NEFT/Cash proof** → flips `ACTIVE` + unlocks Referral Link/QR | Web Dashboard + **Android/iOS App** |
| **Builder** | Self-signup + KYC docs upload | **`PENDING_APPROVAL`** | **Admin approves Builder account** → auto-live uploads unlocked | Web Builder Portal |
| **Franchise** | Signup / Admin onboarding (no buy/sell access) | **`PENDING_APPROVAL`** | **Admin approves Franchise account** before portal activation *(full dynamic plans UI in Phase 2)* | Web Portal (Read-only Shell) |
| **Admin** | Internal seeded Super Admin creates additional Admins *(not public signup)* | `ACTIVE` | Seeded / Super Admin issued (+ 2FA) | Web Admin Panel |

> **Strict Rule:** Among external/user signups, **only `CUSTOMER`** starts directly as `ACTIVE`. **`AGENT` (Salesman)**, **`BUILDER`**, and **`FRANCHISE`** ALL start pending and require explicit **Admin approval** before becoming `ACTIVE`.

### 3.3 Agent ₹10,000 Joining Fee — Manual Verification Workflow
1. Recruit opens Sponsor’s referral link (`?ref=IH-XXXXXX`) or enters referral code during signup.
2. Enters Name, Mobile (OTP verified), Email, City, Aadhaar/PAN docs, and sets password.
3. Uploads **₹10,000 Payment Proof** (Screenshot/PDF + Payment Mode: `UPI / NEFT / RTGS / CHEQUE / CASH` + UTR/Ref # + Payment Date).
4. Record saves as `joining_fee_status = PENDING_VERIFICATION` *(referral link locked; cannot recruit sub-agents or record sales yet)*.
5. Admin reviews proof in **Pending Fee Queue** → clicks **Approve** (or **Reject w/ reason** so recruit can re-upload).
6. **Atomic Activation Transaction on Approve:**
   - Sets Agent `account_status = ACTIVE`, `joining_fee_status = PAID`, freezes `sponsor_id` (`is_sponsor_locked = true`).
   - Computes `tree_path` (Materialized Path `/root/l1/l2/...`) & `network_depth`.
   - Generates unique `referral_code` + shareable QR/invite link.
   - Issues sequential GST-compliant **Joining Fee Receipt PDF** (`Base ₹8,474.58 + 18% GST ₹1,525.42 = ₹10,000.00`).
   - Triggers **Joining Bonus Commission Waterfall (`L1 → L6`)**.

---

## 4. Pillar 3 — Agent Level Commissions (Joining + Sale Both)

All rates are stored in the **`commission_rules`** DB table (Admin-editable, zero code deploys). Editing rules **never** mutates historical frozen transaction snapshots.

### 4.1 Waterfall A — Direct Agent Joining Bonus *(₹10,000 Fee · Strictly Stops at `L6`)*

| Level | Relationship | Bonus (₹) | Cumulative Paid |
| :---: | :--- | :---: | :---: |
| **L1** | Direct Sponsor (`Me → Agent 1`) | **₹3,000** | ₹3,000 |
| **L2** | `Agent 1 → Agent 2` | **₹2,000** | ₹5,000 |
| **L3** | Depth 3 | **₹1,000** | ₹6,000 |
| **L4** | Depth 4 | **₹800** | ₹6,800 |
| **L5** | Depth 5 | **₹500** | ₹7,300 |
| **L6** | Depth 6 *(Hard Cap)* | **₹200** | **₹7,500** |
| **L7+** | Stopped | **₹0** | *Stopped* |

**Fee & GST Breakdown (₹10,000 Inclusive of 18% GST):**
- Gross Collected: **₹10,000.00**
- 18% GST Liability: **₹1,525.42** (`10000 × 18 / 118`)
- Net Taxable Onboarding Fee: **₹8,474.58**
- Max Total Joining Bonus (`L1–L6`): **₹7,500.00**
- **Net Company Retained Margin (excl. GST):** **₹974.58** *(Admin UI blocks saving rules where `sum(L1..L6) > taxable_base` or `> gross_fee` per company policy!)*

> *Compliance Note (India):* Legal counsel should confirm recruitment-linked joining-fee bonuses under Direct Selling / Prize Chits guidelines prior to automated bank disbursement.

### 4.2 Minimal Record Sale / Booking Entry Form *(Phase 1 Trigger)*
To calculate Property Sale Commissions accurately without waiting for the full Phase 2 Payment Ledger:
- **Inputs:** Project → Unit (`AVAILABLE` or `HOLD` only) → Buyer Name & Mobile (links/creates Customer) → Direct Selling Agent (`L1`) → Total Deal Value (₹) → Payment Received Amount / % → Payment Mode + UTR/Ref + Date.
- **On Submit (Atomic):**
  - Generates sequential Deal/Booking ID (`IH-YYYY-XXXX`).
  - Flips Unit status → `BOOKED` (or `SOLD` if 100% paid).
  - Freezes **`hierarchy_snapshot_json`** (exact `L1 → L10` upline chain at deal time!) and **`commission_rules_snapshot_json`**.
  - Runs **Waterfall B** creating ledger entries (`ACCRUED` if payment % below threshold, `ELIGIBLE` if threshold met).

### 4.3 Waterfall B — Property Sale Commission *(% of Deal Value · Strictly Stops at `L10`)*

| Level | L1 | L2 | L3 | L4 | L5 | L6 | L7 | L8 | L9 | L10 | L11+ | Max Total |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **% Deal** | **8%** | **5%** | **3%** | **2%** | **1%** | **0.5%** | **0.25%** | **0.25%** | **0.25%** | **0.25%** | **0%** | **20.5%** |
| **On ₹10L** | ₹80,000 | ₹50,000 | ₹30,000 | ₹20,000 | ₹10,000 | ₹5,000 | ₹2,500 | ₹2,500 | ₹2,500 | ₹2,500 | ₹0 | **₹2,05,000** |

### 4.4 Payout Lifecycle & TDS
- **Statuses:** `ACCRUED` → `ELIGIBLE` → `APPROVED` → `PAID` *(w/ Bank UTR)* → or `CLAWBACK` *(negative reversal if sale is cancelled)*.
- **TDS:** Configurable deduction % (`u/s 194H/194O`) stored per payout row (`gross - tds = net_payable`).
- **Skipped/Inactive Upline Rule:** Inactive/suspended mid-tree node stays in `tree_path` so deeper agents never orphan; Admin toggles whether an inactive node's slot holds or retains in company pool.

---

## 5. Phase 1 Mobile App Scope (Android + iOS — Agent Only)

Strictly limited to the 3 Phase 1 modules:
1. **Auth & Signup:** Mobile OTP / Password login + Referral Signup + ₹10,000 UPI/NEFT Proof Upload + `PENDING_VERIFICATION` status screen.
2. **Live Projects & Inventory:** Browse `LIVE` projects (Plots / Flats / Villas), filter by status/size/rate, view unit specs & brochure PDF.
3. **My Referral & MLM Tree:** Copy/Share Referral Link & QR via WhatsApp, view direct recruits + `PENDING_FEE` list + `L1–L10` downline tree.
4. **Record Sale Request:** Minimal booking submission form against an `AVAILABLE` unit.
5. **My Commissions Ledger:** Separate tabs for **Joining Bonus (`L1–L6`)** & **Sale Commission (`L1–L10`)** showing Accrued, Eligible, TDS, Paid & Pending.

---

## 6. Phase 1 Core Database Tables & Key APIs

### Core Tables (PostgreSQL)
1. `companies` — Multi-brand tenants (`Investor Home’s`, `Arsh Realty`, `Arsh Infra`)
2. `users` — Auth credentials, `role`, `account_status`, `kyc_status`, `is_2fa_enabled`
3. `builder_profiles` — `rera_id`, `gstin`, `approval_status`, `approved_by`, `approved_at`
4. `agent_network` — `sponsor_id`, `referral_code`, `tree_path`, `network_depth`, `joining_fee_amount` (`10000`), `joining_fee_base` (`8474.58`), `joining_fee_gst` (`1525.42`), `joining_fee_status`, `fee_proof_url`, `fee_utr`, `is_sponsor_locked`
5. `projects` & `units` — Multi-asset (`PLOT`/`FLAT`/`VILLA`), specs, PLC, `status`, `is_live`
6. `sales_deals` — Minimal booking/sale entry with `deal_value`, `paid_pct`, `hierarchy_snapshot_json`, `rules_snapshot_json`, `status`
7. `commission_rules` — DB-editable `JOINING_BONUS` (`L1–L6`) & `SALE_COMMISSION` (`L1–L10`) rows
8. `commission_ledger` — Immutable payout entries (`gross`, `tds`, `net`, `status`, `utr`, `clawback_of_id`)
9. `documents` — Private S3 keys (KYC, payment proofs, receipts, brochures)
10. `audit_logs` — Append-only (`NO UPDATE/DELETE`) forensic table

### Essential REST Endpoints
- `POST /api/v1/auth/otp/send` · `POST /api/v1/auth/login` · `POST /api/v1/auth/refresh`
- `POST /api/v1/builder/register` · `POST /api/v1/admin/builders/:id/approve`
- `POST /api/v1/agents/register` · `POST /api/v1/agents/:id/joining-proof` · `POST /api/v1/admin/agents/:id/approve-fee`
- `GET /api/v1/agents/me/downline-tree` · `GET /api/v1/agents/me/commissions`
- `POST /api/v1/projects` · `POST /api/v1/projects/:id/units/import` · `GET /api/v1/projects/live`
- `POST /api/v1/sales/record` · `POST /api/v1/sales/:id/cancel`
- `GET/PUT /api/v1/admin/commission-rules` · `POST /api/v1/admin/commissions/payout`

---

## 7. Suggested Phase 1 Sprint Plan (8 Weeks Indicative)

| Sprint | Weeks | Deliverables |
| :--- | :---: | :--- |
| **Sprint 1** | W1–W2 | DB schema, Auth/OTP/JWT/RBAC, Multi-brand tenants, Builder KYC + Admin approval, Agent signup + ₹10k manual proof upload |
| **Sprint 2** | W3–W4 | Projects & Units CRUD (Plots/Flats/Villas), Bulk CSV import, Auto-live Builder publish, Media/Brochure private S3 vault, Customer catalog |
| **Sprint 3** | W5–W6 | Admin ₹10k Fee Queue + Atomic Activation + GST Receipt PDF, MLM Tree (`L1–L10`), Minimal Record Sale Form, Dual Commission Engine (`L1–L6` + `L1–L10`), TDS & Clawback |
| **Sprint 4** | W7–W8 | Agent Mobile App (Android + iOS — scoped Phase 1 screens), QA (cycle/race/math tests), Staging deploy, Store build & Handover |

---

## 8. Phase 1 Sign-Off Acceptance Checklist
- [ ] Approved Builder creates a project + plots → immediately visible `LIVE` with zero extra approval step; unapproved Builder gets `HTTP 403`.
- [ ] Agent signing up with referral code stays `PENDING_VERIFICATION` until Admin approves ₹10,000 proof (cannot invite or record sales beforehand).
- [ ] Approving ₹10,000 generates GST receipt (`₹8,474.58 + ₹1,525.42 = ₹10,000.00`), unlocks referral link/QR, locks `sponsor_id`, and credits exact `L1 ₹3,000 → L6 ₹200` (`₹7,500` total; `L7+ = ₹0`).
- [ ] Recording a ₹10,00,000 sale freezes `hierarchy_snapshot_json`, flips unit to `BOOKED`, and computes exact `L1 ₹80,000 → L10 ₹2,500` (`₹2,05,000` total; `L11+ = ₹0`).
- [ ] Cancelling a sale generates negative `CLAWBACK` ledger rows and restores unit cleanly.
- [ ] Franchise JWT receives `HTTP 403` on all buy/sell/lead/commission endpoints.
- [ ] Graph cycle check rejects any circular sponsor assignment.
- [ ] Agent Android & iOS builds pass all 5 scoped Phase 1 flows end-to-end.
