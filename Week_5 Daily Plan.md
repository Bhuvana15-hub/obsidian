**HRMS MVP — 5-Week Accelerated Task Plan**

Bhuvana N  ·  Reg No: P05MG24S038009  ·  Global Zenith Tech

PG Department of Computer Science, MGM College Udupi  ·  2025–2026

**Sprint 1 (V1) — COMPLETE**  ✔   **|   Remaining Work: Weeks 1–5  (Days 11–40, 5 days/week)**

  

**Quick Overview — 5-Week Plan**

  

|   |   |   |   |
|---|---|---|---|
|**Week**|**Days**|**Sprint / Version**|**Focus**|
|**Week 1**|Day 11–15|**Sprint 2 · V2**|_Attendance, Payroll, Department Management & Data Integrity_|
|**Week 2**|Day 16–20|**Sprint 3 · V3**|_Recruitment ATS, Onboarding / Offboarding & Module Toggle_|
|**Week 3**|Day 21–25|**Sprint 4 · V4**|_Performance Integration (Team Mate API), Pre-built Reports & Real-time Attendance Dashboard_|
|**Week 4**|Day 26–30|**Sprint 5 · V5**|_Benefits Admin, Learning & Development, AI Features & Pulse Check_|
|**Week 5**|Day 31–35|**Sprints 6 & 7 · V6 + V7**|_Talent Management, Digital Twin, Smart Meeting Scheduler, GDPR, MFA, Tax Engine & Production Hardening_|

  

  

  **Week 1  ·  Sprint 2  ·  V2**

  **Days 11–15  ·  Attendance, Payroll, Department Management & Data Integrity**

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**11**|**Department & Position Management**|**Reqs:** HR-07|✔ Dept & position admin UI live|
|1.  Build department CRUD endpoints: POST / GET / PUT /departments|||
|2.  Build position CRUD linked to departments|||
|3.  Admin UI: department list, add/edit forms|||
|4.  Wire department dropdown into employee records|||
|5.  Add department filter to employee list|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**12**|**Data Integrity & Duplicate Detection**|**Reqs:** HR-08, HR-09, ADM-02|✔ Duplicate detection + field validation active|
|1.  HR-08: Duplicate detection on employee creation (name + DOB or national ID), confirmation modal|||
|2.  HR-09: Server-side field validators on all employee endpoints (email regex, date format, required fields), inline error messages|||
|3.  ADM-02: Org settings page — company name, logo upload, timezone, date format, primary currency|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**13**|**Shift & Attendance Setup**|**Reqs:** ATT-01, ATT-02, ATT-03|✔ Punch in/out working with auto-calculation|
|1.  ATT-01: Shift management — POST/GET/PUT /shifts (name, start, end, grace period, overtime multiplier), admin UI|||
|2.  ATT-02: Employee punch in/out via web — POST /attendance/punch-in & punch-out, store timestamps in Firestore, mobile-responsive layout|||
|3.  ATT-03: Auto-calculate total hours worked, late arrivals, early departures, overtime from punch timestamps|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**14**|**Attendance Views & Payroll Period Setup**|**Reqs:** ATT-04, ATT-05, ATT-06, PAY-01, PAY-02|✔ Full attendance views per role + payroll periods configured|
|1.  ATT-04: Employee attendance history (daily/weekly/monthly filter) in ESS|||
|2.  ATT-05: HR Admin view — GET /admin/attendance, manual add/edit with audit trail|||
|3.  ATT-06: Manager view — direct reports real-time and historical attendance widget|||
|4.  PAY-01: Payroll period management — POST/GET/PUT /payroll/periods (name, start, end, payment date, status)|||
|5.  PAY-02: Per-employee salary config — basic, allowances, recurring deductions, version history, salary history UI|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**15**|**Payroll Engine, Payslips, Export & V2 Tag**|**Reqs:** PAY-03, PAY-04, PAY-05, PAY-06, LVE-08, LVE-09, NFR-13, NFR-18|✔ v2.0.0 tagged — Payroll + Attendance live|
|1.  PAY-03: Payroll run engine — POST /payroll/run/{periodId}, fetch all active employees, calculate gross/deductions/net, store atomically in Firestore|||
|2.  PAY-04: PDF payslips using ReportLab/WeasyPrint — logo, name/ID, period, salary breakdown, store in Firebase Storage|||
|3.  PAY-05: ESS payslip portal — view and download historical payslips, dashboard widget|||
|4.  PAY-06: CSV bank export — GET /payroll/{periodId}/export-csv with name, account, net pay|||
|5.  LVE-08: Manual leave balance adjustment by HR Admin with mandatory reason, logged in audit trail|||
|6.  LVE-09: Leave calendar view — monthly calendar for managers and HR Admin|||
|7.  NFR-13: Verify all configs adjustable via admin UI without code changes|||
|8.  NFR-18: Uniqueness constraints on work email + national ID at API layer; update Firestore rules for attendance/ and payroll_runs/|||
|9.  End-to-end V2 test (all roles), security check, Docker clean deploy, update Swagger & Postman, tag v2.0.0|||

  

  **Week 2  ·  Sprint 3  ·  V3**

  **Days 16–20  ·  Recruitment ATS, Onboarding / Offboarding & Module Toggle**

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**16**|**Job Postings & Public Careers Page**|**Reqs:** REC-01, REC-02, CAN-01|✔ Careers page live, jobs listed publicly|
|1.  REC-01: Job posting management — POST/GET/PUT /recruitment/postings (title, description, department, location, type, required skills, closing date)|||
|2.  REC-02: Public-facing careers page (no login required) — build careers.html, filter by department and type|||
|3.  CAN-01: Confirm public careers listing accessible without auth|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**17**|**Candidate Applications & ATS Pipeline**|**Reqs:** REC-03, REC-04, REC-05, CAN-02, CAN-04|✔ Applications submittable + full ATS pipeline with status management|
|1.  REC-03: Online application form — name, email, phone, resume upload (PDF/DOC max 5MB to Firebase Storage), cover letter; POST /recruitment/apply|||
|2.  CAN-02: Application submission from careers page; CAN-04: Auto email to candidate on submission|||
|3.  REC-05: Email to HR Admin on new application; build application_received.html template|||
|4.  REC-04: HR Admin applicant management — view all applicants per posting, update pipeline status (New → Screened → Interviewed → Offered → Hired → Rejected), hr_recruitment.html with status dropdown and resume download modal|||
|5.  REC-05 (candidate side): Trigger email notification on every status change|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**18**|**Onboarding Templates & Auto-Tasks**|**Reqs:** ONB-01, ONB-02, ONB-03, ONB-04, ONB-05|✔ Onboarding tasks auto-created on activation + progress dashboard|
|1.  ONB-01: Onboarding task template management — POST/GET/PUT /onboarding/templates (task name, assignee role, due offset in days, description)|||
|2.  ONB-02: On employee set to Active — auto-generate tasks from template and assign to IT/HR/Finance roles|||
|3.  ONB-03: Employees and assigned personnel can view and mark tasks complete from their dashboard widget|||
|4.  ONB-04: HR Admin onboarding progress dashboard — % completion, task breakdown, overdue indicators|||
|5.  ONB-05: Offboarding templates (same structure) triggered on employee deactivation/exit|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**19**|**Module Toggle, Leave & Payroll Extras**|**Reqs:** ADM-04, LVE-10, PAY-07, PAY-08|✔ Module toggle live + half-day leave + bonus payroll entries|
|1.  ADM-04: Module enable/disable — System Admin toggles individual modules (Recruitment, Onboarding, Payroll etc.) from admin settings; disabled modules hide nav items system-wide|||
|2.  LVE-10: Half-day leave support — AM/PM option in leave request form, 0.5-day working-day calculation and balance deduction|||
|3.  PAY-07: One-time bonuses and reimbursements — HR Admin adds manual entries per payroll period, shown on payslip|||
|4.  PAY-08: Refactor payroll run to use Firestore atomic transactions (runTransaction); unit test to verify rollback on failure|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**20**|**V3 Integration Testing, UI Polish & Tag**|**Reqs:** NFR-10, NFR-11, All V3|✔ v3.0.0 tagged — ATS + Onboarding live|
|1.  Full V3 integration test: post job → candidate applies → HR updates status → candidate email → new hire → onboarding tasks auto-generated → tasks marked complete|||
|2.  Test module toggle: disable Recruitment → careers page 404 → re-enable; security audit on public careers page|||
|3.  NFR-10: Responsive testing at 375px / 768px / 1280px — fix all layout breakages|||
|4.  NFR-11: Navigation review — max 3 clicks to any primary function per role; add breadcrumbs; skeleton loaders on data-heavy pages|||
|5.  Docker clean deploy, bug fixes, write CHANGELOG V3, tag v3.0.0, update README & Postman collection|||

  

  **Week 3  ·  Sprint 4  ·  V4**

  **Days 21–25  ·  Performance Integration (Team Mate API), Pre-built Reports & Real-time Attendance Dashboard**

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**21**|**Team Mate API Integration & Performance Views**|**Reqs:** PRF-01, PRF-02, PRF-03, PRF-05, ADM-05|✔ Team Mate API connected + performance visible in ESS & MSS|
|1.  PRF-01: Integrate Team Mate API — configure API key/endpoint via ADM-05 settings, write team_mate_client.py (fetch goals, feedback cycles, appraisals by employee ID), map Team Mate IDs to HRMS IDs in Firestore|||
|2.  PRF-02: ESS performance panel — current goals, feedback received, appraisal status fetched from Team Mate via HRMS proxy|||
|3.  PRF-03: Manager MSS — direct reports performance panel: goals summary and appraisal status|||
|4.  PRF-05: OKRs, KPIs, 360-degree feedback tabs (read-only, data from Team Mate)|||
|5.  ADM-05: Integration config page — email SMTP, Team Mate API key/endpoint, email test button|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**22**|**Performance Sync & Pre-built Reports**|**Reqs:** PRF-04, REP-02, REP-03|✔ Daily sync job running + 4 pre-built reports exportable as PDF & CSV|
|1.  PRF-04: Daily background sync job (FastAPI BackgroundTask / APScheduler) — fetch latest Team Mate data for all employees, write to performance_cache/ in Firestore; System Admin dashboard shows last sync timestamp and errors|||
|2.  REP-02: Pre-built reports — (1) Employee roster, (2) Leave taken by department, (3) Monthly attendance summary, (4) Payroll cost summary; each filterable by date range / department|||
|3.  REP-03: Export all reports as PDF (WeasyPrint) and CSV; build reports.html with report type selector and download buttons|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**23**|**Real-time Attendance Dashboard & Analytics Expansion**|**Reqs:** ATT-07, REP-01|✔ Live attendance dashboard with alerts + analytics dashboard fully populated|
|1.  ATT-07: Real-time attendance dashboard (managers & HR Admin) — current punch status, late arrivals today, missed punch alerts, absent employees; data refreshes every 30 seconds; build attendance_dashboard.html|||
|2.  Missed-punch alert logic: if shift start + grace period elapsed and no punch recorded, flag employee|||
|3.  REP-01 enhancement: Expand HR analytics dashboard — add payroll cost this period, avg attendance rate, top leave-takers by department, recruitment pipeline counts; auto-refresh every 60 seconds|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**24**|**V4 Security Hardening & Integration Testing**|**Reqs:** NFR-03, NFR-04, NFR-05, NFR-06, NFR-07, All V4|✔ Security hardened + V4 integration verified end-to-end|
|1.  NFR-03: Verify TLS enforced in nginx config for all routes|||
|2.  NFR-04: Review JWT verification on all new V4 endpoints|||
|3.  NFR-05: Check Firestore rules for performance_cache/ (employee read own, manager read team, HR Admin read all — no client writes)|||
|4.  NFR-07: Audit all V4 write operations for atomic transaction usage; OWASP checklist for new endpoints|||
|5.  Full V4 integration test: sync job fires → updates cache; run payroll → export CSV; manager views real-time attendance → missed-punch alert; all pre-built reports generate correctly; performance data in ESS and MSS|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**25**|**Code Quality, Docs & V4 Tag**|**Reqs:** NFR-12, All V4|✔ v4.0.0 tagged — Performance + Reports live|
|1.  NFR-12: PEP 8 compliance check with flake8 across all Python files; fix violations; add docstrings to all services and utility functions|||
|2.  Update Swagger endpoint descriptions for all V4 routes|||
|3.  Update Postman collection and API documentation in /docs folder|||
|4.  Docker clean deploy test; final bug fixes; write CHANGELOG V4; tag v4.0.0; update README|||
|5.  Verify AI/ML API access and test connection (needed for Week 4 Day 26)|||

  

  **Week 4  ·  Sprint 5  ·  V5**

  **Days 26–30  ·  Benefits Admin, Learning & Development, AI Features & Pulse Check**

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**26**|**Benefits Admin & Enrollment**|**Reqs:** BEN-01, BEN-02, BEN-03, BEN-04, BEN-05, BEN-06|✔ Benefits enrollment + payroll integration live|
|1.  BEN-01: Benefit plan management — POST/GET/PUT /benefits/plans (name, type, provider, employee/company contribution, eligibility); HR Admin UI|||
|2.  BEN-03: Employee enrollment tracking — HR Admin view of all enrollments with dependent info|||
|3.  BEN-02: ESS enrollment portal — employees view available plans and enroll/change during open enrollment; POST /benefits/enroll|||
|4.  BEN-04: Auto-link benefit deductions to payroll run|||
|5.  BEN-05: Enrollment deadline enforcement — send reminder email if not enrolled by deadline|||
|6.  BEN-06: Cost analysis report — total company vs. employee contribution by benefit type|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**27**|**Learning & Development — Courses & AI Skill-Gap**|**Reqs:** LRN-01, LRN-02, LRN-03, LRN-04, ADM-06, NFR-19|✔ Course catalog live + skill-gap analysis displayed per employee|
|1.  LRN-01: Course catalog management — POST/GET/PUT /learning/courses (title, description, category, duration, mode, instructor, skills gained, certification flag); HR Admin UI|||
|2.  LRN-02: ESS course catalog — employees browse and self-enroll|||
|3.  LRN-03: Enrollment tracking — status (Enrolled/In Progress/Completed), completion certificate PDF on completion|||
|4.  LRN-04: AI skill-gap analysis — compare employee skills vs. job role requirements, call AI/ML API to identify gaps; display gap report in ESS and HR Admin views|||
|5.  NFR-19: Show confidence level and data basis alongside all AI recommendations|||
|6.  ADM-06: Full data export — System Admin triggers encrypted archive download of all employee data + audit logs|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**28**|**AI Resume Screening & Attrition Risk Scoring**|**Reqs:** REC-06, REC-07, CAN-03, REP-04, REP-05|✔ AI-ranked candidate shortlist + attrition risk scores in HR dashboard|
|1.  REC-06: AI resume analysis — call AI/ML API to extract skills/experience/qualifications from uploaded resume and generate match score against job posting requirements|||
|2.  REC-07: AI candidate ranking — HR Admin sees candidates ranked by AI match score with override capability; score and rationale displayed on candidate card|||
|3.  CAN-03: Optional candidate account registration to track application status|||
|4.  REP-04: AI attrition risk scoring — calculate risk score per employee (tenure, leave frequency, performance trend, attendance pattern) via AI/ML API; display Low/Medium/High in HR Admin dashboard|||
|5.  REP-05: Workforce planning alerts — auto-flag when department headcount falls below threshold or projected attrition is high|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**29**|**Pulse Check Survey Engine & Learning Recommendations**|**Reqs:** BIM-01, BIM-02, BIM-03, BIM-04, LRN-05, HR-11, ATT-08, NFR-20|✔ Pulse Check surveys live + sentiment scores in manager dashboard|
|1.  BIM-01: Pulse Check config — HR Admin configures question text, response type (1-5 scale / Yes/No/Maybe / free text), cadence, minimum cohort size (default 5, results suppressed below)|||
|2.  BIM-02: ESS survey prompt — appears each cycle, dismissible once; records participation rate per department without individual attribution; midpoint reminder email to non-respondents|||
|3.  NFR-20: FastAPI strips all identifying metadata before writing to pulse_aggregates/|||
|4.  BIM-03: Sentiment scoring — weighted average for numeric; positive/negative/neutral ratio for categorical; word cloud for free-text (HR Admin only)|||
|5.  BIM-04: Manager MSS panel — team sentiment trend line (3 cycles), colour-coded status (Green/Amber/Red), participation rate %|||
|6.  LRN-05 (partial): Learning path recommendations — suggest courses from catalog that address skill gaps; display in ESS|||
|7.  HR-11: Document expiry alerts — automated alert to HR and employee when visa/work permit/passport expiry is within configurable lead time (30/60/90 days)|||
|8.  ATT-08: GPS location tagging on mobile punch — capture browser geolocation on punch, store coordinates|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**30**|**V5 Full Testing & Tag**|**Reqs:** All V5|✔ v5.0.0 tagged — AI features + Benefits + Pulse Check live|
|1.  V5 full integration test: enroll benefits → verify payroll deduction; complete course → certificate downloads; AI resume screen test application; view attrition risk scores; Pulse Check full cycle|||
|2.  Security: verify AI endpoints return 403 without correct role|||
|3.  Docker clean deploy; write CHANGELOG V5; tag v5.0.0|||
|4.  Begin Google Calendar / Microsoft Outlook OAuth app registration (needed for Week 5)|||

  

  **Week 5  ·  Sprints 6 & 7  ·  V6 + V7**

  **Days 31–35  ·  Talent Management, Digital Twin, Smart Meeting Scheduler, GDPR, MFA, Tax Engine & Production Hardening**

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**31**|**Talent Pools, Succession Planning & Pulse Check Heatmap**|**Reqs:** TAL-01, TAL-02, TAL-03, TAL-04, TAL-05, PRF-06, BIM-05|✔ Talent pools + succession plans + heatmap & morale alerts|
|1.  TAL-01: Talent pool management — POST/GET/PUT /talent/pools (name, description, selection criteria); HR Admin UI to create named pools (e.g. 'Future Leaders')|||
|2.  TAL-02: Add employees to pools manually with notes and rationale|||
|3.  TAL-05: Talent pipeline report — depth of succession coverage for critical positions, filterable by department|||
|4.  TAL-03: Succession plan management — HR Admin assigns potential successors with readiness levels (Ready Now / 1–2 Years / 3+ Years); org-chart style UI|||
|5.  TAL-04: Development plans for successors — link assigned courses from LRN module, stretch projects, mentoring arrangements|||
|6.  PRF-06: Performance ratings visible to HR Admin for succession and reward decisions|||
|7.  BIM-05: HR Admin analytics — department-level sentiment heatmap (current cycle score per dept, colour-coded); auto-raise 'Morale Alert' when team score falls below Amber for 2+ consecutive cycles; recommended actions displayed|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**32**|**Digital Twin Simulator & Smart Meeting Scheduler Config**|**Reqs:** BIM-06, BIM-07, BIM-08, BIM-09, BIM-10, NFR-21|✔ Digital Twin simulator (3 scenarios) + meeting scheduler config & calendar API wired|
|1.  BIM-06: What-If Simulator panel in manager MSS — select scenario type (Remote Work Approval, Promotion Impact, New Hire Addition)|||
|2.  BIM-07: Remote Work Approval simulation — calculate projected in-office attendance, flag days below minimum coverage|||
|3.  BIM-08: Promotion Impact simulation — retrieve succession readiness, skill profile, reporting chain; output readiness rating, training gap, org-chart preview|||
|4.  BIM-09: New Hire Addition simulation — project incremental monthly payroll cost, estimate onboarding task load, populate equipment/desk resource checklist|||
|5.  NFR-21: All simulation results written to session-scoped sub-collection, purged after 24h; no operational collection writes during simulation|||
|6.  BIM-10: HR Admin configures which workflow steps trigger Smart Meeting Scheduler (Exit Interview, Probation Review, Disciplinary Hearing) — required participant roles, default duration, scheduling window; configure calendar API provider (Google Calendar / Microsoft Outlook) in ADM-05; write calendar_client.py|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**33**|**Smart Meeting Scheduler — Slot Proposal & Calendar Events**|**Reqs:** BIM-11, BIM-12, NFR-22|✔ Time slot proposals generated + calendar events created on confirmation|
|1.  BIM-11: When configured workflow step reached — query all required participants' calendar availability via API, apply earliest-available-first logic within business hours, identify up to 3 non-overlapping time slots, present to HR Admin for confirmation|||
|2.  NFR-22: If calendar API unavailable — notify HR Admin, log error to audit trail, show manual scheduling fallback form; failure must NOT block parent HR workflow|||
|3.  BIM-12: On slot confirmation — create calendar event for all participants via calendar API, embed video conferencing link (Google Meet / Teams), record confirmed meeting in Firestore, send confirmation emails; handle no-availability case with manual scheduling notification|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**34**|**Offboarding Forms, Exit Calculation, GDPR & MFA**|**Reqs:** ONB-06, ONB-07, ATT-09, LRN-05, ADM-06, ADM-07, ADM-08, ADM-09, NFR-16|✔ Exit forms + GDPR export/erasure + MFA enforced for admin roles|
|1.  ONB-06: Exit interview digital forms — HR Admin configures custom fields (rating, text, multiple choice); exiting employee completes from ESS; responses stored per employee|||
|2.  ONB-07: Final settlement calculation — integrate unused leave encashment based on leave balance and salary config; display settlement breakdown to HR Admin and employee|||
|3.  ATT-09: Shift swap request initiation — employee requests swap, manager receives notification for approval|||
|4.  LRN-05 (complete): Full personalised learning path recommendations per employee based on skill gaps and career track|||
|5.  ADM-06 (enhanced): Full encrypted data export — ZIP with AES-256 encryption, download link expires in 24h|||
|6.  ADM-07: Permanent GDPR deletion — System Admin deletes employee personal data on request; all deletions logged with timestamp, admin ID, legal basis|||
|7.  NFR-16: GDPR right-to-erasure process documented in admin UI with confirmation step|||
|8.  ADM-08: MFA enforced for System Admin and HR Admin — integrate Firebase MFA (TOTP or SMS), build enrollment flow; users without MFA prompted on next login|||
|9.  ADM-09: API key management page — store third-party credentials encrypted at rest, keys masked in UI, rotation functionality|||

  

|   |   |   |   |
|---|---|---|---|
|**DAY**<br><br>**35**|**Tax Engine, Integrations, Reports, Scalability & V7 Production Release**|**Reqs:** PAY-09, PAY-10, PAY-11, ATT-10, LVE-12, REP-06, REP-07, REC-08, REC-09, REC-10, REC-11, HR-12, ESS-04, ESS-05, ESS-06, NFR-01, NFR-02, NFR-09, NFR-14, NFR-17|✔ v6.0.0 + v7.0.0 tagged — Production-ready HRMS|
|1.  PAY-09: Tax calculation engine — HR Admin configures country/region-specific tax tables (brackets, rates, exemptions); payroll run applies tax tables; tax breakdown on payslip|||
|2.  PAY-10: Accounting software export — configurable CSV for QuickBooks / Xero|||
|3.  PAY-11: Bank transfer file generation — NACHA (US) or SEPA (EU) format, configured by System Admin|||
|4.  ATT-10: Biometric readiness — implement webhook endpoint POST /attendance/biometric-punch; validate and process same as web punch; document hardware integration requirements|||
|5.  LVE-12: Calendar integration for leave — approved leaves auto-create events in Google Calendar / Outlook for employee and manager|||
|6.  REP-06: Custom report builder — select data source, choose fields, add filters, save as named report|||
|7.  REP-07: Scheduled report delivery — email any report to specified recipients on recurring schedule (daily/weekly/monthly via APScheduler)|||
|8.  REC-08: Automated interview scheduling — calendar integration matching manager and candidate availability|||
|9.  REC-09: Offer letter PDF generation with e-signature workflow|||
|10.  REC-10: Talent pool for candidates — save rejected/withdrawn candidates with notes for future openings|||
|11.  REC-11: Recruitment analytics — time-to-hire per role, application source effectiveness, cost-per-hire report|||
|12.  HR-12, ESS-04/05/06: Employee profile change request workflow, manager promotion/transfer initiation, flexible work arrangement requests|||
|13.  NFR-09: Scalability test — seed 5,000 employees, 500 concurrent users load test; add Firestore composite indexes for slow queries; verify dashboard < 3s and API < 500ms|||
|14.  NFR-14: Data sovereignty verification — confirm no mandatory PII transmission externally; NFR-17: Write SOC 2 documentation (Access Control, Change Management, System Monitoring)|||
|15.  Full system integration test (all 7 versions, all 4 roles), OWASP Top 10 security check, fix all critical findings|||
|16.  Docker clean deploy from scratch; write DEPLOYMENT.md; write CHANGELOG V6 + V7; tag v6.0.0 then v7.0.0; create v7 demo seed (50 employees); final handoff documentation|||

  

**Notes & Reminders**

  

**V1 (Sprint 1, Days 1–10) is fully complete and tagged as v1.0.0. All remaining work runs Days 11–40.**

  

Day 15 acts as a buffer/testing day for Week 1 — do not add new features here.

Day 20 acts as a buffer/testing day for Week 2 — do not add new features here.

Day 25 acts as a buffer/testing day for Week 3 — verify AI/ML API access on this day.

Day 30 acts as a buffer/testing day for Week 4 — begin OAuth registration for Week 5.

Day 35 is the final production release day — all critical and high-severity bugs must be fixed before tagging v7.0.0.

  

**Key external dependencies:**

• AI/ML API (OpenAI or equivalent) — must be set up and tested before Day 26.

• Team Mate API sandbox credentials — request immediately to prevent a Week 3 blocker.

• Google Calendar / Microsoft Outlook OAuth app — begin registration on Day 30 to be ready for Week 5.

  

**Bhuvana N  ·  Global Zenith Tech  ·  MGM College Udupi  ·  2025–2026  ·  Confidential — Internal Use Only**