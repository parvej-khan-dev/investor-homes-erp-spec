INVESTOR HOME’S

Real Estate ERP + CRM + Sales Management System

1. Project Objective

Investor Home’s के लिए एक ऐसा complete Real Estate ERP + CRM platform विकसित करना है, जिससे company के सभी projects, plots, customers, leads, sales associates, bookings, payments, commissions और management reports एक ही system से manage किए जा सकें।

System Web Admin Panel + Agent Mobile App (Android + iOS) & Dashboard + Customer Portal + Builder Portal + Franchise Investor Portal के रूप में विकसित किया जाए।

---

2. USER MODULES

Admin (Dashboard & Web Panel)

- Complete system control और web admin dashboard
- सभी projects, plots, flats, villas और users का management
- Builder submissions की approval / verification
- Franchise investments (1-year validity) tracking
- Financial reports, commission/incentive settings और user permissions

Agent (App + Dashboard Access — Android + iOS)

- Mobile App (Android + iOS) और dashboard access
- अपने leads, customer follow-up और site visits
- Live inventory / plot availability और booking request
- Target, sales और commission status

Customer

- Available projects, plots, flats और villas देखना
- Project details देखना और online buy / booking request करना
- Purchased booking details, payment schedule, receipts और documents

Builder

- अपने projects upload और manage करना
- Plots, Flats और Villas inventory upload करना
- Sizes, rates, images, brochure और legal/approval documents add करना
- Admin approval के बाद live listing status track करना

Franchises (Dynamic Plan-Based Plot Investor)

- सीधे कोई property buy या sell नहीं करते
- Database table `franchise_plans` से dynamic investment plans manage हों (Admin panel से पूरी तरह customizable):
  - **Example Plan 1 (1 Year):** Invest **₹10,00,000** → **1 साल बाद ₹20,00,000** maturity return
  - **Example Plan 2 (4 Years):** Invest **₹20,00,000** → **4 साल बाद ₹50,00,000** maturity return
  - **Example Plan 3 (10 Years):** Invest **₹50,00,000** → **10 साल बाद ₹1,00,00,000** maturity return
- Chosen plan के अनुसार Franchise को plots allocate किए जाएं (`FRANCHISE_LOCKED` status — maturity तक sale के लिए blocked)
- Active investments पर plan का **immutable snapshot** save हो (future में plan rate/amount बदलने से पुराने contracts न बदलें)
- Invested plots list, active plan, maturity countdown / expiry alerts और return payout status tracker
- Investment agreements, receipts, renewal / settlement / plot-release workflow (maturity पर Admin द्वारा)

---

3. PROJECT & INVENTORY MANAGEMENT

हर real-estate project को अलग manage किया जाए।

Project Details

- Project Name
- Location
- Google Map Location
- Total Land Area
- Total Plots
- Plot Sizes
- Rate per sq. yard
- Development Status
- Project Images
- Brochure
- Legal/Approval Documents

Live Inventory

हर plot का status:

🟢 Available
🟡 Hold
🔵 Booked
🔴 Sold
⚫ Cancelled

Plot पर click करने पर:

- Plot Number
- Size
- Rate
- Total Amount
- Facing
- Road Width
- Corner/Normal
- Customer Name
- Associate Name
- Booking Date
- Payment Status

---

4. DIGITAL PLOT MAP

यह system का महत्वपूर्ण feature होगा।

Project का interactive digital layout/map होना चाहिए।

Admin plot पर click करके:

- Available
- Hold
- Booked
- Sold

status बदल सके।

Sales Associate mobile से live inventory देख सके।

एक ही plot को दो sales persons द्वारा book करने की possibility रोकने के लिए real-time inventory locking होना चाहिए।

---

5. LEAD CRM

सभी leads एक जगह manage हों।

Lead Sources

- Facebook
- Instagram
- Google
- Website
- WhatsApp
- Referral
- Direct Calling
- Walk-in
- Associate
- Other

Lead Information

- Name
- Mobile
- WhatsApp
- Email
- City
- Budget
- Interested Project
- Plot Size
- Lead Source
- Assigned Associate
- Follow-up Date
- Remarks
- Lead Status

Lead Status

New
Contacted
Interested
Site Visit Planned
Site Visit Done
Negotiation
Booking
Not Interested
Future Follow-up
Lost

---

6. LEAD AUTO ASSIGNMENT

System में automatic lead distribution होना चाहिए।

उदाहरण:

10 sales associates हैं तो leads को:

- Round Robin
- Location Based
- Project Based
- Performance Based

rules के अनुसार automatically assign किया जा सके।

Admin manually भी lead transfer कर सके।

---

7. WHATSAPP & CALLING INTEGRATION

Official WhatsApp Business API integration की सुविधा।

WhatsApp

Automatic messages:

- New Lead Welcome
- Project Details
- Brochure
- Location
- Site Visit Confirmation
- Booking Confirmation
- Payment Reminder
- Birthday/Wishes
- Follow-up Reminder

Calling

- Click-to-call
- Call history
- Call notes
- Follow-up reminder
- Call recording integration — यदि legally/technically supported हो

---

8. SITE VISIT MANAGEMENT

Associate customer की site visit create कर सके।

Details:

- Customer
- Project
- Date
- Time
- Sales Associate
- Pickup location
- Visit status

Status:

Planned
Confirmed
Completed
Cancelled
Rescheduled

Site visit के बाद associate:

- Customer feedback
- Interested plot
- Budget
- Next follow-up

update कर सके।

---

9. BOOKING MANAGEMENT

Online booking module।

Booking Form

- Customer Details
- Project
- Plot Number
- Plot Size
- Rate
- Total Amount
- Booking Amount
- Payment Mode
- Associate
- Manager
- Booking Date

System automatically:

- Booking ID
- Booking receipt
- Customer confirmation
- Plot status = BOOKED

generate करे।

---

10. PAYMENT & COLLECTION MANAGEMENT

हर customer की payment history।

Payment Types

- Booking Amount
- Installment
- Development Charges
- Other Charges
- Balance Payment

Dashboard पर:

Total Sale Value
Total Collection
Total Outstanding
Overdue Amount

दिखे।

Automatic payment reminder भी होना चाहिए।

---

11. RECEIPT & DOCUMENT GENERATION

System से PDF generate हो:

- Booking Receipt
- Payment Receipt
- Allotment Letter
- Demand Letter
- Agreement
- Customer Statement
- Commission Statement

Company logo और authorized signature के साथ professional format।

---

12. SALES TEAM MANAGEMENT

Investor Home’s की existing sales hierarchy को system में configure किया जाए।

उदाहरण:

President (L1) → VP (L2) → GM (L3) → AGM (L4) → BDM (L5) → Manager (L6) → RM (L7) → SM (L8) → SH (L9) → SO (L10)

हर level के लिए:

- Target
- Sales
- Collection
- Team Size
- Incentive
- Commission
- Performance

track किया जाए।

---

12A. AGENT JOINING, ₹10,000 JOINING FEE & MLM DOWNLINE NETWORK

हर active agent अपने नीचे नए sub-agents जोड़ (join) सकता है, और वे sub-agents अपने नीचे और sub-agents जोड़ सकते हैं — यह MLM networking tree की तरह **Level 1 से Level 10 (या future में configurable depth)** तक आगे बढ़ सकता है।

Joining Fee & Activation

- Standard Agent Joining Fee: **₹10,000** (Admin panel से configurable)
- Payment Mode: Online Payment Gateway (Razorpay/Cashfree) या NEFT/Cheque/Cash (Admin verification के साथ)
- Payment verify होने से पहले नया sub-agent `PENDING_FEE` status में रहेगा
- Fee clear होते ही account `ACTIVE` होगा, unique **Referral Code / Invite Link** generate होगा, और agent अपने sponsor के नीचे downline tree में automatically जुड़ जाएगा

MLM Tree & Sub-Agent Network

- हर agent के पास अपना unique Sponsor / Referral Link (WhatsApp/QR/Link share)
- Unlimited width + configurable depth (**Level 1 → Level 10**)
- Interactive visual **Genealogy / Downline Tree View** (Agent केवल अपनी downline देखे; Admin पूरा network देखे)
- Sponsor lock — activation के बाद `sponsor_id` केवल Admin audit-logged override से बदला जा सके
- Circular loop prevention — कोई भी agent अपने ही upline/ancestor के नीचे दोबारा join नहीं हो सकता
- Optional Admin-configurable joining-fee distribution / referral bonus rules (legal compliance review के बाद enable किया जाए)
- Sales roll-up — नीचे के किसी भी level पर हुई property booking से ऊपर के sponsor/upline levels तक target & level commission automatically track हो

---

13. COMMISSION MANAGEMENT

Commission rules admin panel / database से पूरी तरह बदलने योग्य हों। System दो मुख्य MLM commission waterfalls automatically calculate करेगा:

A. Direct Agent Joining Bonus Commission (₹10,000 Joining Fee पर — Strictly L1 to L6)

- **L1** (Direct Joined Agent): **₹3,000**
- **L2** (Agent 1 joined Agent 2): **₹2,000**
- **L3**: **₹1,000**
- **L4**: **₹800**
- **L5**: **₹500**
- **L6**: **₹200**
- **L7 और उसके आगे**: **₹0** *(L6 के बाद joining bonus बंद हो जाएगा)*
- *Total distributed: **₹7,500** | Remaining company onboarding share: **₹2,500** (from ₹10,000 fee)*

B. Property Sale Commission Waterfall (Deal Amount % पर — Strictly L1 to L10)

- **L1** (Direct Seller): **8%**
- **L2**: **5%**
- **L3**: **3%**
- **L4**: **2%**
- **L5**: **1%**
- **L6**: **0.5%**
- **L7**: **0.25%**
- **L8**: **0.25%**
- **L9**: **0.25%**
- **L10**: **0.25%**
- **L11 और उसके आगे**: **0%** *(L10 के बाद sale commission बंद हो जाएगा)*
- *Max total sale payout across 10 levels: **20.5%** of deal amount*

अतिरिक्त Commission Types:

- Project-wise Commission
- Plot-wise Commission
- Flat Commission
- Special Incentive
- Campaign Bonus

Commission statement में:

Sale Value / Joining Fee
Level (L1–L6 / L1–L10)
Commission % या Flat ₹
Gross Amount
TDS
Paid
Pending

दिखे।

---

14. TARGET & INCENTIVE MODULE

हर associate/manager के लिए monthly target।

Example:

Monthly Target
Achieved
Pending
Achievement %

Leaderboard भी बनाया जा सके।

Special schemes:

- Tour
- Car
- Cash Incentive
- Bonus
- Gift

admin द्वारा create की जा सकें।

---

15. SALES DASHBOARD

Management को एक ही screen पर complete business picture मिले।

Dashboard

Total Leads
Today's Leads
Site Visits
Bookings
Sales Value
Collection
Outstanding
Available Inventory
Sold Inventory
Cancellation
Team Sales

Charts और graphs के साथ।

---

16. PROJECT-WISE REPORT

हर project की अलग report:

- Total Inventory
- Available
- Hold
- Booked
- Sold
- Total Sales
- Collection
- Outstanding
- Average Rate
- Associate-wise Sales

---

17. ASSOCIATE DASHBOARD

हर sales associate को mobile में:

- My Leads
- New Leads
- Follow-ups
- Site Visits
- My Bookings
- My Sales
- Commission
- Target
- Achievement
- Available Inventory

दिखना चाहिए।

---

18. CUSTOMER PORTAL

Customer अपने mobile number/login से देख सके:

- Booking
- Plot Details
- Payment History
- Outstanding
- Receipts
- Documents
- Project Details
- Contact Person

---

19. NOTIFICATION SYSTEM

Notifications:

- New Lead
- Lead Assignment
- Follow-up Due
- Site Visit
- Booking
- Payment
- Overdue Payment
- Target Achievement
- Commission Update

Push notification + WhatsApp/SMS integration का option।

---

20. ADMIN PERMISSION SYSTEM

Admin प्रत्येक user की permission control कर सके।

Example:

Sales Associate:

- अपने leads देखे
- अपनी booking देखे

Manager:

- अपनी team देखे

Management:

- सभी teams देख सके

Super Admin:

- पूरा system control करे।

---

21. DOCUMENT & FILE MANAGEMENT

Customer/project के documents upload किए जा सकें।

- Aadhaar
- PAN
- Agreement
- Payment Proof
- Registry Documents
- Project Documents
- Brochure
- Images

Secure cloud storage में रखे जाएं।

---

22. SEARCH SYSTEM

Global search:

Customer Name
Mobile Number
Plot Number
Booking ID
Project
Associate
Receipt Number

से तुरंत record मिले।

---

23. SECURITY

System में:

- Secure Login
- OTP Login option
- Role-based access
- Data encryption
- Daily backup
- Activity logs
- Login history
- Password security
- Two-factor authentication option

होना चाहिए।

---

24. MOBILE APP

Android application mandatory.

Future में iOS support का option।

Associate App

- Leads
- Calling
- WhatsApp
- Site Visit
- Inventory
- Booking
- Payment
- Target
- Commission
- Notifications

Management App

- Dashboard
- Sales
- Collection
- Team Performance
- Inventory
- Reports

---

25. WEBSITE / LANDING PAGE INTEGRATION

Future projects के लिए landing pages बनाए जा सकें।

Website से आने वाली lead automatically CRM में create हो।

Lead सीधे selected sales team को assign हो।

---

26. API INTEGRATIONS

Future-ready architecture होना चाहिए।

Integration possibilities:

- WhatsApp Business API
- SMS Gateway
- Payment Gateway
- Google Maps
- Facebook Lead Ads
- Instagram Lead Ads
- Google Ads
- Website
- Accounting software
- E-signature

---

27. REPORTING

Required reports:

1. Daily Sales Report
2. Daily Collection Report
3. Lead Report
4. Follow-up Report
5. Site Visit Report
6. Booking Report
7. Cancellation Report
8. Project-wise Sales
9. Associate-wise Sales
10. Manager-wise Sales
11. Commission Report
12. Outstanding Report
13. Payment Due Report
14. Inventory Report
15. Target vs Achievement
16. Profit/Revenue Report

Reports Excel/PDF में export हो सकें।

---

28. AUDIT TRAIL

System में हर important action का record रहे:

- किसने plot hold किया
- किसने booking की
- किसने price बदला
- किसने payment update किया
- किसने lead transfer की
- किसने booking cancel की

Date + Time + User के साथ।

---

29. MULTI-PROJECT / MULTI-COMPANY SUPPORT

System future में Investor Home’s के multiple projects और brands manage कर सके।

Example:

Investor Home’s
Arsh Realty
Arsh Infra
Other Future Projects

एक ही backend से manage किए जा सकें।

---

30. TECHNOLOGY REQUIREMENT

Vendor से modern scalable technology stack मांगा जाए।

System:

- Cloud Based
- Mobile Responsive
- Android App
- API Based Architecture
- Secure Database
- Scalable Infrastructure

होना चाहिए।

Technology vendor proposal में clearly mention करे।

---

31. OWNERSHIP

सबसे महत्वपूर्ण contractual requirement:

Complete source code और database का ownership Investor Home’s का होगा।

Vendor केवल development/maintenance service provider होगा।

Domain, hosting, cloud account, WhatsApp API account और payment gateway accounts ideally Investor Home’s के नाम पर होने चाहिए।

---

32. DATA OWNERSHIP

सभी:

Customer Data
Lead Data
Sales Data
Payment Data
Inventory Data
Documents
Reports

Investor Home’s की property होंगे।

Vendor बिना written permission data का commercial use नहीं करेगा।

---

33. AMC & SUPPORT

Vendor proposal में अलग से बताए:

- Development Cost
- Hosting Cost
- API Cost
- WhatsApp Cost
- SMS Cost
- App Publishing Cost
- AMC
- Bug Support
- New Feature Cost

कम से कम initial warranty/support period clearly mention किया जाए।

---

34. EXPECTED DEVELOPMENT TIMELINE

Vendor से milestone-based timeline मांगी जाए:

Phase 1

Requirement + UI/UX

Phase 2

CRM + Lead Management

Phase 3

Project + Inventory + Plot Map

Phase 4

Booking + Payment

Phase 5

Commission + Team Management

Phase 6

Mobile App

Phase 7

WhatsApp/API integrations

Phase 8

Testing + Security

Phase 9

Final Deployment + Training

Vendor total estimated timeline और प्रत्येक milestone की delivery date proposal में दे।

---

35. BUDGET

Final quotation vendor द्वारा complete scope के आधार पर दिया जाए।

Vendor तीन options दे:

Basic Package
Professional Package
Enterprise Package

साथ में प्रत्येक package की features list दें।

---

36. VENDOR QUOTATION FORMAT

हर software company से quotation लेते समय यह जानकारी अनिवार्य रूप से मांगी जाए:

1. Company Profile
2. Real Estate Projects Experience
3. Demo
4. Proposed Technology
5. Complete Feature List
6. Development Cost
7. Timeline
8. AMC Cost
9. Hosting Cost
10. API Cost
11. Mobile App Cost
12. Source Code Ownership
13. Data Ownership
14. Security Policy
15. Backup Policy
16. Payment Milestones
17. Warranty Period
18. Support SLA
19. Customization Cost
20. Previous Client References

---

37. FINAL GOAL

Investor Home’s के लिए ऐसा centralized platform तैयार करना है जिससे:

LEAD → CALL → FOLLOW-UP → SITE VISIT → PLOT SELECTION → BOOKING → PAYMENT → COMMISSION → REGISTRATION → CUSTOMER SERVICE

पूरी process digitally manage हो सके।

SYSTEM VISION

“One Platform. Complete Real Estate Business Management.”

---

CONTACT / PROJECT OWNER

INVESTOR HOME’S

Real Estate Sales & Investment Platform

Project Owner: Investor Home’s Management
