MAHATMA GANDHI MEMORIAL COLLEGE · UDUPI

PG Department of Computer Science · 2025–2026

**Human Resource Management System**

Sprint 1 — Day-by-Day Task Plan · Weeks 1 & 2 · V1

Submitted by

**Bhuvana N · Reg No: P05MG24S038009**

Carried out at Global Zenith Tech, Mandavi Prince Palace, Udupi-576102

Sprint covers:

- 22 functional requirements across 6 modules
- 10 working days (Monday to Friday, Weeks 1 and 2)
- 8 working hours per day, including 1-hour lunch break
- Deliverable: V1 tagged release, live deployable system, V1 demo-ready by Day 10

# Sprint 1 — 10-Day Overview

Each day is detailed in Section 2. The table below shows what is tackled each day and what is expected to be working by the end of that day.

|     |     |     |     |     |
| --- | --- | --- | --- | --- |
| **Day** | **Date** | **Theme** | **Requirements** | **Deliverable** |
| **1** | Mon Wk1 | **Scaffold & Infra** | Docker, Firebase, FastAPI, JWT | Running Docker stack + API + Firebase connected |
| **2** | Tue Wk1 | **Auth & RBAC** | ADM-01 (partial), Bootstrap 5 | Login flow, role-aware nav, 4 roles defined |
| **3** | Wed Wk1 | **Employee CRUD** | HR-01, HR-02 | Create/read/update/deactivate + employee list UI |
| **4** | Thu Wk1 | **Docs, Directory, Audit** | HR-03, HR-04, HR-05, HR-06 | Doc upload, directory, audit trail, self-view |
| **5** | Fri Wk1 | **Admin & Hardening** | ADM-01, ADM-03 | User/role management, audit log UI, Firestore rules |
| **6** | Mon Wk2 | **Leave Config** | LVE-01, LVE-02 | Leave types config, balance display in ESS |
| **7** | Tue Wk2 | **Leave Request Flow** | LVE-03, LVE-04, LVE-05 | Submit request, working-day calc, approve/reject UI |
| **8** | Wed Wk2 | **Atomic Deduct & Email** | LVE-06, LVE-07 | Firestore transaction deduction, email notifications |
| **9** | Thu Wk2 | **ESS/MSS & Analytics** | ESS-01, ESS-02, ESS-03, REP-01 | All three dashboards + HR metrics + inline approval |
| **10** | Fri Wk2 | **Testing & V1 Demo** | All 22 — integration & security test | V1 tagged, demo seed data, README deploy guide |

# Section 2 — Day-by-Day Detailed Plan

Each task row shows the time slot, task name, detailed implementation notes, and priority. Lunch and buffer slots are included to keep the plan realistic for a solo developer.

## Week 1 — Project Foundation & Employee Database

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 1 — Monday, Week 1**<br><br>Project Scaffold & Infrastructure |     |     |     |
| **Covers:** Docker Compose scaffold · Firebase init (Auth+Firestore+Storage) · FastAPI base + JWT middleware |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Initialise repository & Docker Compose** | Create Git repo. Write docker-compose.yml with services: api (FastAPI), nginx (reverse proxy). Add .env.example with all config keys. Verify containers start with docker compose up. | **High** |
| 10:30–12:00 | **FastAPI application bootstrap** | Scaffold FastAPI app: main.py, routers/, models/, services/, utils/. Create /health endpoint. Confirm API reachable at localhost:8000. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Firebase project setup** | Create Firebase project. Enable Firestore, Authentication (Email/Password), and Storage. Download service account JSON. Configure Firestore security rules skeleton (deny all by default). | **High** |
| 14:30–16:00 | **Firebase Admin SDK integration** | Install firebase-admin in FastAPI. Write firebase.py initialiser using service account. Create Firestore client singleton. Test Firestore read/write from API. | **High** |
| 16:00–17:30 | **JWT middleware skeleton** | Write verify_token() FastAPI dependency. Parse Firebase JWT, extract uid and role claim. Return 401 on invalid token. Write unit test for middleware. | **High** |
| 17:30–18:00 | **Day review & commit** | Push all code. Update task tracker. Note any blockers. | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 2 — Tuesday, Week 1**<br><br>Auth, RBAC & Frontend Base |     |     |     |
| **Covers:** FastAPI base + JWT middleware · Bootstrap 5 base templates · ADM-01 (partial) |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Role-Based Access Control (RBAC) — ADM-01 partial** | Define four roles in Firestore: Employee, Manager, HR Admin, System Admin. Write require_role() FastAPI dependency. Apply to a test endpoint. Create seed script to create first System Admin user. | **High** |
| 10:30–12:00 | **Firebase Auth — login & token flow** | Implement POST /auth/login endpoint: accepts email+password, calls Firebase REST API, returns Firebase ID token. Implement POST /auth/logout (client-side token drop). Test with Postman. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Bootstrap 5 base HTML templates** | Create base.html with Bootstrap 5 CDN, navbar (role-aware links), sidebar, flash message container, and footer. Create login.html with email/password form. Wire up Jinja2 templating in FastAPI. | **High** |
| 14:30–16:00 | **Frontend auth flow & session handling** | Write login JS: call /auth/login, store JWT in httpOnly cookie (or sessionStorage with XSS consideration). Add auth interceptor that attaches token to every API fetch. Redirect to role dashboard on success. | **High** |
| 16:00–17:30 | **Role-aware navigation & dashboard shells** | Create three empty dashboard templates: employee_dashboard.html, manager_dashboard.html, hr_dashboard.html. Navbar shows links relevant to the logged-in role only. Test login with each role. | **Medium** |
| 17:30–18:00 | **Day review & commit** | —   | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 3 — Wednesday, Week 1**<br><br>Employee Database — Core CRUD |     |     |     |
| **Covers:** HR-01 · HR-02 |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Firestore employee schema & Pydantic models — HR-02** | Design employees/ Firestore collection. Define EmployeeCreate, EmployeeUpdate, EmployeeResponse Pydantic models with all SRS-specified fields: personal info, contact, employment, emergency contact, profile picture URL. Add field validators (email format, date format, required checks). | **High** |
| 10:30–12:00 | **Create & Read employee endpoints — HR-01 (part 1)** | POST /employees — create new employee record in Firestore, auto-generate employee ID. GET /employees/{id} — fetch single record. GET /employees — list all (paginated, max 50 per page). Apply HR Admin role guard. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Update & Deactivate employee endpoints — HR-01 (part 2)** | PUT /employees/{id} — update allowed fields. POST /employees/{id}/deactivate — set status to Inactive (soft delete, never hard delete). Record deactivation reason. Test full CRUD cycle with Postman. | **High** |
| 14:30–16:00 | **HR Admin — Employee list & profile UI** | Build employee_list.html: table with name, department, status, hire date. Search bar (client-side filter). Add employee button → form modal. Build employee_profile.html: all fields displayed in sections (Personal, Contact, Employment). | **High** |
| 16:00–17:30 | **Create/Edit employee form UI & validation** | Build employee_form.html with all HR-02 fields. Client-side validation (required fields, email regex, date picker). On submit: POST to API, show success/error toast. Test creating 3 dummy employees. | **High** |
| 17:30–18:00 | **Day review & commit** | —   | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 4 — Thursday, Week 1**<br><br>Documents, Directory, Audit Trail & Employee Self-View |     |     |     |
| **Covers:** HR-03 · HR-04 · HR-05 · HR-06 |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Document upload & version control — HR-03** | POST /employees/{id}/documents — accept file upload (PDF, JPG, PNG, max 10MB), store in Firebase Storage at employees/{id}/docs/{filename}\_{version}. Save metadata in Firestore: fileName, fileURL, uploadedBy, uploadedAt, version, docType. GET /employees/{id}/documents — list all documents with download URLs. | **High** |
| 10:30–12:00 | **Searchable employee directory — HR-04** | GET /employees/directory — returns name, department, position, work email, phone for all active employees. Add query param ?search= for server-side name/department filter. Build directory.html: card grid with search input. Accessible to both HR Admin and Managers. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Immutable audit trail — HR-05** | Create audit_logs/ Firestore collection. Write log_audit(uid, action, target_id, before, after, ip) utility function. Hook into all employee CRUD endpoints to auto-log changes. Each log entry: who, what changed (field diff), when (ISO timestamp), IP address. Audit logs are append-only (no update/delete endpoints). | **High** |
| 14:30–15:30 | **Employee self-view (read-only profile) — HR-06** | GET /employees/me — returns own record (from JWT uid). Build my_profile.html: read-only view of all own fields. Fields that are editable have a lock icon and tooltip 'Request change via HR'. Test with Employee role token. | **High** |
| 15:30–17:00 | **Document management UI & audit log viewer** | Add 'Documents' tab to employee profile page: list uploaded docs, upload new doc button, version history. Build audit_log.html for HR Admin: table of all events, filterable by employee name and date range. | **High** |
| 17:00–18:00 | **Integration test: full employee lifecycle + day review** | Test: create employee → view profile → upload doc → edit field → verify audit log entry → deactivate employee. Fix any issues found. Commit all. | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 5 — Friday, Week 1**<br><br>System Admin, RBAC Completion & Week 1 Buffer |     |     |     |
| **Covers:** ADM-01 · ADM-03 |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Full RBAC user management — ADM-01** | POST /admin/users — create user (email, role). PUT /admin/users/{id}/role — change role. DELETE /admin/users/{id} — deactivate user account. Build admin_users.html: table of all users, role dropdown, deactivate button. Only System Admin can access. | **High** |
| 10:30–12:00 | **Audit log UI — ADM-03** | Build admin_audit.html: searchable, filterable audit log table (filter by user, action type, date range, IP). Paginated (20 rows per page). Download as CSV button (GET /admin/audit-logs/export). Test that all previous Day 3–4 actions appear correctly. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Week 1 bug fix & integration sweep** | Run through all Week 1 features as each role. Fix any broken redirects, missing guards, or UI glitches. Ensure Docker Compose brings up the full stack cleanly from a fresh clone. | **Buffer** |
| 14:30–16:00 | **Firestore security rules — harden for all Week 1 collections** | Write Firestore rules: employees (HR Admin read/write, Manager read own dept, Employee read own doc only), audit_logs (HR Admin and System Admin read only, no client writes), documents (HR Admin write, employee read own). Deploy and test rules with Firebase Emulator. | **High** |
| 16:00–17:30 | **Week 1 API documentation & Postman collection** | FastAPI auto-generates /docs (Swagger). Review and add descriptions to all endpoints. Export Postman collection for all Week 1 routes with example payloads. Save to /docs folder in repo. | **Medium** |
| 17:30–18:00 | **Week 1 retrospective & Week 2 planning** | Review completed tasks. Note incomplete items. Re-estimate Week 2 tasks if any Week 1 items slipped. Update tracker. Tag git commit as v1-week1-end. | **Buffer** |

## Week 2 — Leave Management, Dashboards & V1 Release

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 6 — Monday, Week 2**<br><br>Leave Configuration & Balance Display |     |     |     |
| **Covers:** LVE-01 · LVE-02 |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Leave types configuration — LVE-01** | Design leave_types/ Firestore collection: id, name, annualEntitlement (days), carryForwardLimit, accrualMethod (upfront/monthly), requiresApproval (bool), isActive. POST /leave-types, GET /leave-types, PUT /leave-types/{id}. Seed with defaults: Annual Leave (21 days), Sick Leave (10 days), Casual Leave (7 days). | **High** |
| 10:30–12:00 | **Leave balance engine & initialisation** | Design leave_balances/ collection: employeeId, leaveTypeId, year, entitled, used, pending, remaining. Write initialise_balances(employeeId, year) function — runs on employee activation, creates one balance doc per active leave type. Expose GET /employees/{id}/leave-balances. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Real-time balance display (ESS) — LVE-02** | ESS dashboard leave balance widget: fetch /employees/me/leave-balances, display cards for each leave type showing entitled / used / remaining. Colour-code remaining (green > 5 days, amber 1–5, red 0). Auto-refresh on page load. | **High** |
| 14:30–16:00 | **Leave admin config UI** | Build leave_admin.html (HR Admin only): table of all leave types, edit form (name, entitlement, carry-forward, accrual method, approval required toggle), add new type button. Changes take effect for next year's balance initialisation. | **High** |
| 16:00–17:30 | **Holiday calendar config** | POST /admin/holidays — add public holidays (date, name). These will be used in LVE-04 working day calculation. Build admin_holidays.html: list of holidays for current year, add/remove. Pre-populate with 3 test holidays. | **Medium** |
| 17:30–18:00 | **Day review & commit** | —   | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 7 — Tuesday, Week 2**<br><br>Leave Request Submission & Approval Flow |     |     |     |
| **Covers:** LVE-03 · LVE-04 · LVE-05 |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:00 | **Leave request Firestore schema & model** | Design leave_requests/ collection: id, employeeId, leaveTypeId, startDate, endDate, workingDays, reason, status (Pending/Approved/Rejected/Cancelled), approverId, approverComment, submittedAt, decidedAt. Create LeaveRequest Pydantic models. | **High** |
| 10:00–12:00 | **Working day calculation engine — LVE-04** | Write calc_working_days(start, end, holidays) function: iterate date range, skip weekends (Sat/Sun) and dates in the holiday list. Expose POST /leave/calculate-days with {startDate, endDate} → {workingDays}. Write unit tests for: spans weekend, spans holiday, single day, invalid range. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Submit leave request endpoint — LVE-03** | POST /leave/requests — validate: leaveTypeId exists, startDate ≤ endDate, workingDays ≤ remaining balance, no overlapping approved leave. Calculate workingDays using engine. Create request doc with status=Pending. Return 400 with clear error message if any validation fails. | **High** |
| 14:30–15:30 | **Leave request submission UI (ESS)** | Build leave_apply.html: select leave type (dropdown shows remaining balance), date pickers (start/end), reason textarea, auto-display calculated working days on date change (debounced API call). Submit button disabled if balance insufficient. Show confirmation toast on success. | **High** |
| 15:30–17:30 | **Manager/HR approval & rejection — LVE-05** | GET /leave/requests?status=Pending — list for manager (own team) or HR Admin (all). PUT /leave/requests/{id}/approve — set status=Approved, record approverId, decidedAt. PUT /leave/requests/{id}/reject — require non-empty approverComment. Build pending_approvals.html (MSS): table of pending requests with employee name, leave type, dates, days, reason; Approve/Reject buttons with comment modal. | **High** |
| 17:30–18:00 | **Day review & commit** | —   | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 8 — Wednesday, Week 2**<br><br>Atomic Balance Deduction & Email Notifications |     |     |     |
| **Covers:** LVE-06 · LVE-07 |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–11:00 | **Atomic leave balance deduction — LVE-06** | Use Firestore runTransaction(): inside a single transaction, (1) re-read the balance doc, (2) verify remaining >= workingDays, (3) increment used, decrement remaining, (4) update request status to Approved. If any step fails, entire transaction rolls back. Expose this logic inside the approve endpoint. Write test: simulate concurrent approval of two overlapping requests — only one must succeed. | **High** |
| 11:00–12:00 | **Cancellation & re-credit flow** | PUT /leave/requests/{id}/cancel — Employee can cancel Pending requests (no balance impact). HR Admin can cancel Approved requests: reverse balance deduction in a Firestore transaction. Update status=Cancelled. | **Medium** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:30 | **Email notification service — LVE-07** | Write email_service.py using SendGrid API (or SMTP via smtplib fallback). Create HTML email templates: (a) submission_confirmation.html — sent to employee on submit, (b) request_decision.html — sent to employee on approve/reject with approver comment included. Call asynchronously (BackgroundTasks in FastAPI) to avoid blocking the API response. | **High** |
| 14:30–15:30 | **Wire email notifications to leave events** | On POST /leave/requests → send submission_confirmation email. On PUT /leave/requests/{id}/approve → send decision email (Approved). On PUT /leave/requests/{id}/reject → send decision email (Rejected). Log email send result to audit trail. Test end-to-end with a real/test email address. | **High** |
| 15:30–17:00 | **Leave request history UI (ESS)** | Build my_leaves.html: table of all own leave requests with status badges (colour-coded), dates, days, approver comment. Cancel button shown for Pending requests. Filter by status dropdown. Link from ESS dashboard. | **High** |
| 17:00–18:00 | **Leave module integration test & commit** | Full flow test: apply leave → manager approves → verify balance deducted → check email received → cancel another request → verify balance restored. Fix any issues. | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 9 — Thursday, Week 2**<br><br>ESS / MSS Dashboards & HR Analytics |     |     |     |
| **Covers:** ESS-01 · ESS-02 · ESS-03 · REP-01 |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Employee Self-Service (ESS) dashboard — ESS-01** | Build employee_dashboard.html as the landing page after Employee login. Widgets: (1) Leave balance cards for all leave types, (2) My pending leave requests with status, (3) Latest payslip download link (placeholder for Sprint 2), (4) Quick-action buttons: Apply Leave, View Profile, View Documents. Fetch all data in parallel using Promise.all(). | **High** |
| 10:30–12:00 | **Manager Self-Service (MSS) dashboard — ESS-02** | Build manager_dashboard.html. Widgets: (1) Direct reports list with name, department, attendance status (placeholder), (2) Pending approvals count with link to approval queue, (3) Team attendance snapshot table (names + today's punch status — placeholder), (4) Team leave calendar (current week view showing who is on leave). All data fetched from /employees?managerId=me and /leave/requests?managerId=me&status=Pending. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:00 | **Inline leave approval from MSS — ESS-03** | Pending approvals widget on MSS dashboard has Approve / Reject buttons per row (not a link to a separate page). Clicking Approve shows a small inline comment input + confirm button. Calls PUT /leave/requests/{id}/approve directly. Updates widget on success without full page reload. | **High** |
| 14:00–16:00 | **HR Admin dashboard & real-time metrics — REP-01** | Build hr_dashboard.html. Metric tiles: (1) Total headcount (active employees), (2) Active vs. Inactive count, (3) Pending leave requests count, (4) Open positions count (placeholder for Sprint 3), (5) Today's attendance: punched in / total (placeholder for Sprint 2). Each tile fetches from a dedicated GET /analytics/summary endpoint that aggregates Firestore counts. Auto-refresh every 60 seconds. | **High** |
| 16:00–17:30 | **Dashboard polish: responsive layout & loading states** | Ensure all three dashboards are fully responsive (Bootstrap grid). Add skeleton loading placeholders shown while API data loads. Add empty state messages (e.g. 'No pending approvals'). Test on mobile viewport (375px width). | **Medium** |
| 17:30–18:00 | **Day review & commit** | —   | **Buffer** |

|     |     |     |     |
| --- | --- | --- | --- |
| **Day 10 — Friday, Week 2**<br><br>Integration Testing, Hardening & V1 Demo |     |     |     |
| **Covers:** V1 acceptance testing · Docker deployment verification |     |     |     |
| **Time** | **Task** | **Detail** | **Priority** |
| 09:00–10:30 | **Full end-to-end integration test (all roles)** | Test as System Admin: create users for all four roles, check audit log. Test as HR Admin: create employee, upload document, configure leave types, view HR dashboard metrics. Test as Manager: view team, view pending approvals, approve a leave request from dashboard. Test as Employee: view own profile, apply leave, check balance deduction, view decision email (or notification), view leave history. | **High** |
| 10:30–12:00 | **Security & access control audit** | Attempt to access HR Admin routes with Employee token → must return 403. Attempt to access another employee's profile as Employee → must return 403. Attempt to modify audit logs via API → must return 403 or 404. Verify all Firestore security rules are enforced. Run OWASP basic checklist: no exposed secrets in frontend, all inputs sanitised, HTTPS enforced in nginx config. | **High** |
| 12:00–13:00 | Lunch break | —   | **—** |
| 13:00–14:00 | **Docker clean-deploy test** | Delete all local containers and volumes. Run docker compose up from scratch on a clean clone. Verify: API starts, Firebase connects, all pages load, login works for all roles, leave flow works end-to-end. Document the exact deploy steps in README.md. | **High** |
| 14:00–15:30 | **Bug fixes from morning testing** | Fix any issues found during integration test and security audit. Prioritise: broken core flows first, UI issues second, cosmetic last. Re-test each fix immediately. | **Buffer** |
| 15:30–16:30 | **V1 demo preparation** | Create demo seed script (seed_v1.py): inserts 10 sample employees, 2 managers, 1 HR Admin, leave balances, 3 leave requests in various states. Prepare 5-minute demo walkthrough script covering each role. Record a screen-capture video if required. | **Medium** |
| 16:30–17:30 | **V1 release: tag, changelog & handoff notes** | Write CHANGELOG.md entry for V1. Tag git commit as v1.0.0. List all 22 requirements completed with their test status (Pass/Partial/Skip). Document known limitations: attendance and payroll placeholders, no email server in local dev (use Mailtrap), performance not optimised. Hand off V1 build for review. | **High** |
| 17:30–18:00 | **Sprint 1 retrospective & Sprint 2 kickoff prep** | Note what took longer than expected, what was faster. Adjust Sprint 2 estimates accordingly. Create Sprint 2 Jira/Trello board or task list. Commit everything. | **Buffer** |

— End of Document —

SRS v2.0 · March 2026 · Classification: Internal Use Only