## Wireframes & Mockups: HRMS Screen Layouts by User Role

### 1. Login Page (Public)

**URL:** `/login`

**Layout Components:**
- Company logo + name (from ADM-02)
- Email / password fields
- “Forgot password?” link
- “Login” button
- Footer with copyright

**Role detection:** After login, user is redirected to their respective dashboard based on Firebase custom claims (employee → ESS, manager → MSS, HR Admin → HR dashboard, System Admin → Admin panel).

---

## 2. Employee Self-Service (ESS) Portal

**Role:** Employee  
**Access:** V1 onwards  
**Layout:** Top navbar + main content area (no sidebar for simplicity)

### 2.1 ESS Dashboard (ESS-01, LVE-02, PRF-02)

**URL:** `/dashboard`

```
+--------------------------------------------------+
|  HRMS        [My Profile] [Logout]    John Doe  |
+--------------------------------------------------+
|                                                  |
|  Welcome back, John!                    [Apply Leave]  |
|                                                  |
|  +-------------------+  +--------------------+  |
|  | Leave Balances    |  | Pending Requests   |  |
|  | Annual: 12 days   |  | Leave (Mar 10-12)  |  |
|  | Sick: 8 days      |  |   Status: Pending  |  |
|  | Casual: 5 days    |  +--------------------+  |
|  +-------------------+                          |
|                                                  |
|  +-------------------+  +--------------------+  |
|  | Latest Payslip    |  | Upcoming Events    |  |
|  | [Download PDF]    |  | Town Hall - Mar 15 |  |
|  | (Month: Feb 2026) |  | Team Lunch - Mar 18|  |
|  +-------------------+  +--------------------+  |
|                                                  |
|  +---------------------------------------------+ |
|  | My Goals (via Team Mate)                   | |
|  | • Complete Q1 OKR review – due Mar 30      | |
|  | • Improve customer satisfaction to 95%     | |
|  | [View all goals]                           | |
|  +---------------------------------------------+ |
+--------------------------------------------------+
```

**Key elements:**
- Quick action buttons: Apply Leave, View Payslips, Request Profile Update (V7)
- Leave balances update in real time
- Pending requests show approval status and link to detail
- Goals section appears in V4 (PRF-02)

### 2.2 Apply Leave Form (LVE-03, LVE-04)

**URL:** `/leave/apply`

```
+--------------------------------------------------+
|  Apply Leave                                     |
+--------------------------------------------------+
|  Leave Type: [Annual ▼]                         |
|  Start Date: [2026-03-10]                       |
|  End Date:   [2026-03-12]                       |
|  Half-day:   [ ] AM  [ ] PM  (V3)               |
|  Reason:     [____________________]             |
|                                                  |
|  Working days requested: 3 (auto-calculated)    |
|                                                  |
|  [Submit] [Cancel]                              |
+--------------------------------------------------+
```

- Working days exclude weekends + public holidays (configurable)
- After submit, email confirmation sent (LVE-07)

### 2.3 My Profile (Read-only, HR-06)

**URL:** `/profile`

- Shows all fields from HR-02 (name, DOB, address, emergency contact, etc.)
- For V7: “Request Update” button next to editable fields (phone, address, emergency contact) – triggers approval workflow (ESS-04)

### 2.4 My Payslips (PAY-05)

**URL:** `/payslips`

- List of past payroll periods: Month/Year, Gross Pay, Net Pay, [Download PDF]
- Pagination and search by date

---

## 3. Manager Self-Service (MSS) Portal

**Role:** Manager  
**Access:** V1 onwards  
**Layout:** Top navbar + left sidebar with team summary

### 3.1 Manager Dashboard (ESS-02, ESS-03, LVE-05, ATT-06, BIM-04)

**URL:** `/manager/dashboard`

```
+------------------------------------------------------------+
| HRMS    [Team] [Reports] [Logout]    Manager Name         |
+------------------------------------------------------------+
| +----------------------+  +-----------------------------+ |
| | Direct Reports (5)   |  | Pending Approvals (2)       | |
| | • Alice Johnson      |  | • Leave: John Doe (Mar 10)  | |
| | • Bob Smith          |  |   [Approve] [Reject]        | |
| | • Carol Lee          |  | • Profile update: Alice     | |
| | • David Brown        |  |   [Review]                  | |
| | • Emma Wilson        |  +-----------------------------+ |
| | [View all]           |                                  |
| +----------------------+  +-----------------------------+ |
|                          | Team Attendance Today         | |
| +----------------------+  | Present: 4 / 5               | |
| | Team Leave Calendar  |  | Late: 1 (Bob - 15 min)       | |
| | [Mar 2026]           |  | [View full attendance]       | |
| | 10-12 John (Annual)  |  +-----------------------------+ |
| | 15 Carol (Sick)      |                                  |
| +----------------------+  +-----------------------------+ |
|                          | Pulse Check (V5, BIM-04)      | |
|                          | Team Sentiment: 😊 4.2/5     | |
|                          | Trend: ▲ +0.3 from last week | |
|                          | Participation: 80%            | |
|                          +-----------------------------+ |
+------------------------------------------------------------+
```

**Key actions:**
- Approve/reject directly from dashboard (ESS-03)
- Click on report name → view detailed attendance or leave history
- Pulse Check panel appears only when module is enabled (V5)

### 3.2 Team Attendance (ATT-06, ATT-07)

**URL:** `/manager/attendance`

- Table of direct reports with today’s punch status, weekly hours, late arrivals
- Filter by date range, export to CSV

### 3.3 What-If Simulator (Digital Twin, V6, BIM-06 to BIM-09)

**URL:** `/manager/simulator`

```
+--------------------------------------------------+
| What-If Simulator                                |
+--------------------------------------------------+
| Scenario: [Remote Work Approval ▼]              |
|                                                  |
| Parameters:                                     |
|   Number of employees: [2]                      |
|   Proposed period: [Apr 1 - Apr 7]              |
|                                                  |
| [Run Simulation]                                |
|                                                  |
| Results:                                        |
|   Projected in-office coverage: 3 out of 5 days |
|   Days below threshold (min 3): Apr 3, Apr 4    |
|   Recommendation: Adjust shift or decline       |
+--------------------------------------------------+
```

- Read‑only output; no changes saved to live data (NFR-21)

---

## 4. HR Admin Portal

**Role:** HR Admin  
**Access:** All HR modules  
**Layout:** Top navbar + sidebar with module links

### 4.1 HR Dashboard (REP-01, ATT-07, REP-04, REP-05)

**URL:** `/hr/dashboard`

```
+------------------------------------------------------------------+
| HRMS   [Employees] [Leave] [Payroll] [Reports] [Admin]  HR Admin|
+------------------------------------------------------------------+
| +------------------+ +--------------------+ +------------------+ |
| | Headcount: 245   | | Pending Leaves: 12 | | Open Positions: 8| |
| | Active: 238      | | Pending Approvals:5| | (Recruitment)    | |
| | Inactive: 7      | +--------------------+ +------------------+ |
| +------------------+                                             |
| +----------------------------------+ +--------------------------+|
| | Attendance Alerts (Today)        | | Attrition Risk (AI, V5)  ||
| | • Late arrivals: 3 employees     | | High risk employees: 5   ||
| | • Missed punch: 2 employees      | | • John Doe (78%)         ||
| | [View details]                   | | • Alice Smith (65%)      ||
| +----------------------------------+ | [View all] [Take action] | |
|                                      +--------------------------+|
| +----------------------------------+                             |
| | Department Sentiment Heatmap (V5, BIM-05)                      |
| | Sales: 🟢 4.5   Engineering: 🟡 3.2  Support: 🔴 2.8 (Alert!) |
| | [Morale Alert] → Recommend 1:1 check-ins                       |
| +----------------------------------+                             |
+------------------------------------------------------------------+
```

### 4.2 Employee Directory & Management (HR-01, HR-04, HR-08)

**URL:** `/hr/employees`

- Searchable table: Name, Department, Position, Status, Actions (Edit, Deactivate)
- “Add Employee” button opens modal with all fields (HR-02)
- On save, duplicate detection (HR-08) shows warning if potential duplicate found
- Document upload (HR-03) – tab on employee detail page

### 4.3 Leave Configuration (LVE-01, LVE-08)

**URL:** `/hr/leave-settings`

- List of leave types with edit/delete
- Add new leave type form
- Public holidays calendar (configurable)
- Manual balance adjustment: select employee, leave type, add/deduct days, reason (LVE-08)

### 4.4 Payroll Processing (PAY-01 to PAY-06)

**URL:** `/hr/payroll`

```
+--------------------------------------------------+
| Payroll Periods                                  |
| [Create New Period]                              |
|                                                  |
| Period: March 2026 (Draft)          [Run Payroll]|
| Payment Date: 2026-04-05                        |
|                                                  |
| Employee Salary List (preview)                  |
| Name         Basic   Deductions   Net Pay       |
| John Doe     5000    300          4700          |
| ...                                              |
|                                                  |
| [Generate Payslips] [Export Bank CSV]           |
+--------------------------------------------------+
```

- Atomic transactions ensure consistency (PAY-08)
- After run, payslips available to employees (PAY-05)

### 4.5 Recruitment Dashboard (REC-01 to REC-07)

**URL:** `/hr/recruitment`

- Job postings list: create new, edit, close, view applicants
- For each job: applicant table with AI match score (V5), pipeline status dropdown
- Candidate detail view: resume preview, AI extracted skills, ranking, send email

### 4.6 Onboarding / Offboarding (ONB-01 to ONB-04)

**URL:** `/hr/onboarding`

- Task templates library (create/edit)
- Active onboardings: list of new hires with progress % bar
- Assign tasks to roles (IT, HR, Finance)
- Offboarding: similar view for exiting employees

### 4.7 Reports (REP-02, REP-03, REP-06, REP-07)

**URL:** `/hr/reports`

- Pre‑built reports: Employee Roster, Leave Summary, Attendance Summary, Payroll Cost
- Custom report builder (V7): drag‑and‑drop fields, save as template
- Schedule delivery: choose report, recipients, frequency (daily/weekly/monthly)

### 4.8 Pulse Check Configuration (BIM-01)

**URL:** `/hr/pulse-config`

- Create survey: questions (scale/yes-no/free text), cadence (weekly/bi-weekly)
- Set minimum team size for anonymity (default 5)
- View aggregated results: department heatmap, word cloud (free text responses)

---

## 5. System Admin Portal

**Role:** System Admin  
**Access:** Full system configuration, security, integrations  
**Layout:** Technical-focused sidebar

### 5.1 System Dashboard

**URL:** `/admin`

- System health: Firestore status, API response times, background job status (e.g., Team Mate sync)
- Audit log summary: recent changes, failed logins

### 5.2 User & Role Management (ADM-01, ADM-08)

**URL:** `/admin/users`

- List of all system users (email, role, last login)
- Add user, assign role (Employee/Manager/HR/System Admin)
- Enforce MFA for admin roles (V7) – configuration toggle

### 5.3 Module Enable/Disable (ADM-04)

**URL:** `/admin/modules`

- Checkbox list of all modules: Core HR, Leave, Attendance, Payroll, Recruitment, Onboarding, Performance, Benefits, Learning, Talent, Analytics, Pulse Check, Digital Twin, Meeting Scheduler
- When disabled, menu items and API endpoints are hidden/blocked

### 5.4 Integration Settings (ADM-05)

**URL:** `/admin/integrations`

- Email (SMTP): host, port, credentials, test button
- Team Mate API: endpoint URL, API key, sync schedule (cron expression)
- Calendar API (V6): Google OAuth or Microsoft Graph – connect account, test
- AI/ML API (V5): provider URL, API key, model selection

### 5.5 Data Export & GDPR (ADM-06, ADM-07, NFR-16)

**URL:** `/admin/data`

- “Export All Data” button → generates encrypted ZIP archive (all employee records, audit logs)
- “Delete Employee Data” – search employee, confirm permanent deletion (GDPR right to erasure), logged to audit

### 5.6 Global Settings (ADM-02)

**URL:** `/admin/settings`

- Company name, logo upload, timezone, date format (DD/MM/YYYY or MM/DD/YYYY), number format, primary currency
- Public holidays list (used in leave calculation)

### 5.7 Audit Log Viewer (ADM-03)

**URL:** `/admin/audit`

- Table with columns: Timestamp, User, Action, Target (e.g., employee ID), IP address, Details
- Filters: date range, user, action type, target type
- Export filtered results as CSV

---

## 6. Candidate Portal (Public)

**Role:** Candidate (no login required for browsing/applying)  
**Layout:** Simple, branding matches company, no authentication

### 6.1 Careers Page (REC-02, CAN-01)

**URL:** `/careers`

```
+--------------------------------------------------+
|  Company Name                     [Login (optional)]|
+--------------------------------------------------+
|  Current Openings                                |
|                                                  |
|  +--------------------------------------------+  |
|  | Senior Software Engineer                   |  |
|  | Department: Engineering, Location: Remote  |  |
|  | [View Details]                             |  |
|  +--------------------------------------------+  |
|  | Product Manager                             |  |
|  | ...                                         |  |
|  +--------------------------------------------+  |
+--------------------------------------------------+
```

- List all active job postings with basic info
- Each job has detail page: full description, requirements, [Apply Now] button

### 6.2 Application Form (REC-03, CAN-02)

**URL:** `/jobs/{id}/apply`

```
+--------------------------------------------------+
|  Apply for: Senior Software Engineer            |
+--------------------------------------------------+
|  Full Name: [____________________] *            |
|  Email:     [____________________] *            |
|  Phone:     [____________________]              |
|  Resume:    [Choose File] (PDF/DOCX) *          |
|  Cover Letter (optional): [_______________]    |
|                                                  |
|  [Submit Application]                           |
+--------------------------------------------------+
```

- After submit, candidate receives email confirmation (CAN-04)
- Optional: create account checkbox (V5, CAN-03) – allows tracking status

### 6.3 Candidate Status Tracking (Optional, V5, CAN-03)

**URL:** `/candidate/login` → `/candidate/dashboard`

- After login, candidate sees applications and current status (New, Screened, Interviewed, Offered, Hired, Rejected)
- Status changes trigger email (CAN-04)

---

## 7. Common UI Patterns

| Component | Description |
|-----------|-------------|
| **Top Navbar** | Logo, current user name, role badge, logout. Visible to all authenticated users. |
| **Sidebar** | Used for HR Admin, System Admin, Manager. Collapsible on mobile. |
| **Modals** | Used for forms: Add Employee, Approve/Reject with comment, Configure Leave Type. |
| **Data Tables** | Bootstrap Table with search, sort, pagination. Export to CSV/PDF buttons. |
| **Notifications** | Toast messages for success/error (e.g., “Leave request submitted”). |
| **Date Pickers** | Native HTML5 date picker or Bootstrap Datepicker. |
| **File Upload** | Drag‑and‑drop zone for resumes, documents (Firebase Storage). |

---

## 8. Responsive Behavior (NFR-10)

- **Desktop (≥992px)**: Full sidebar + main content
- **Tablet (768–991px)**: Sidebar collapses to icons, content stacks vertically
- **Mobile (<768px)**: Sidebar becomes off-canvas menu; tables scroll horizontally; forms use full width
