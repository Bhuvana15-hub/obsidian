**SOFTWARE REQUIREMENTS SPECIFICATION**

**Human Resource Management System (HRMS)**

Version 2.0

March 2026

**Classification: Internal Use Only**

# Table of Contents

# 1\. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) defines the complete functional and non-functional requirements for the Human Resource Management System (HRMS), Version 2.0. The document is intended for the development team, project stakeholders, and quality assurance personnel to ensure a shared, unambiguous understanding of what the system will deliver.

This version of the SRS has been updated to directly address the organizational problem context: many organizations today manage employee data through scattered spreadsheets, disconnected files, and manual email-based workflows. This leads to duplicate records, frequent data-entry errors, and serious security risks around sensitive information. The HRMS is designed as a targeted solution to these problems — a simple, affordable, customizable, and AI-assisted system that organizations can install and run entirely on their own private servers, giving them full ownership and control over their sensitive employee data.

## 1.2 Scope

The HRMS is a web-based application deployed on an organization's local (on-premise) server. It automates and streamlines core HR processes, eliminating the need for manual spreadsheets and disconnected tools. The system covers the following functional areas:

*   Employee database management with data-integrity controls to prevent duplicate and erroneous records
*   Leave and absence management with automated balance calculation
*   Time and attendance tracking with shift management
*   Payroll processing and payslip generation to reduce manual errors and compliance risk
*   Recruitment and AI-assisted applicant tracking (ATS)
*   Onboarding and offboarding workflow automation
*   Performance management (integration with external API)
*   Benefits administration
*   Learning and development
*   Talent management and succession planning
*   AI-powered HR analytics and reporting for real-time decision support
*   Employee, Manager, and HR self-service portals (role-based access)
*   System administration, customization, and security

The system is developed incrementally in two-week sprints. Each sprint delivers a working, tested version. Requirements are mapped to release versions V1 through V7. The system is designed to be modular and configurable so organizations can enable only the features they require, avoiding the bloat and unnecessary cost of rigid off-the-shelf solutions.

## 1.3 Problem Context

This section documents the organizational problems that this system is built to solve, providing traceability between requirements and real-world needs.

| # | Problem | Impact | HRMS Solution |
| --- | --- | --- | --- |
| P-01 | Employee data stored across spreadsheets, emails, and disconnected files | Duplicate records, data errors, version conflicts | Centralized employee database with validation and audit trail |
| P-02 | Manual leave approval, attendance tracking, and recruitment workflows | Wasted staff time, slow hiring, process bottlenecks | Automated workflows with role-based approvals and notifications |
| P-03 | HR managers lack access to real-time data and predictive insights | Inability to detect turnover risk or skill shortages early | Real-time dashboards and AI-based predictive analytics |
| P-04 | Employees have no self-service portal for basic HR tasks | HR staff overwhelmed with routine employee requests | Employee Self-Service (ESS) and Manager Self-Service (MSS) portals |
| P-05 | Manual payroll increases risk of errors and legal non-compliance | Financial penalties, employee dissatisfaction | Automated payroll with configurable rules and payslip generation |
| P-06 | Commercial HR software is rigid, bundled, expensive, and cloud-only | Paying for unused features; no data sovereignty | Modular, locally-deployable HRMS with pay-only-for-what-you-use design |
| P-07 | Sensitive employee data stored on third-party cloud servers | Loss of data ownership, privacy and compliance risk | On-premise deployment with encrypted local data storage |

## 1.4 Definitions and Acronyms

| Term | Definition |
| --- | --- |
| HRMS | Human Resource Management System |
| ATS | Applicant Tracking System |
| ESS | Employee Self-Service |
| MSS | Manager Self-Service |
| MVP | Minimum Viable Product (first release, V1) |
| API | Application Programming Interface |
| Firestore | Firebase NoSQL cloud database |
| JWT | JSON Web Token used for session authentication |
| RBAC | Role-Based Access Control |
| AI/ML | Artificial Intelligence / Machine Learning features used for analytics and resume screening |
| On-Premise | Deployed on organization-owned local servers, not on public cloud infrastructure |
| Data Sovereignty | The principle that sensitive organizational data remains under the organization's direct control |
| GDPR | General Data Protection Regulation |
| TLS | Transport Layer Security — encryption protocol |
| OKR | Objectives and Key Results — goal-setting framework |
| KPI | Key Performance Indicator |

## 1.5 References

*   Firebase Documentation — https://firebase.google.com/docs
*   FastAPI Documentation — https://fastapi.tiangolo.com
*   Bootstrap 5 Documentation — https://getbootstrap.com/docs
*   GDPR Official Text — https://gdpr.eu
*   OWASP Security Guidelines — https://owasp.org

## 1.6 Document Overview

Section 2 provides the overall system description and product context. Section 3 lists all functional requirements grouped by module, each tagged with release version, priority, and change type vs. Version 1.0. Section 4 specifies non-functional requirements. Section 5 outlines assumptions, constraints, and dependencies. Section 6 contains the revision history.

# 2\. Overall Description

## 2.1 Product Perspective

The HRMS is a new, standalone system designed to replace fragmented manual HR processes within an organization. It is built for on-premise deployment — meaning it runs entirely on the organization's own server infrastructure, not on third-party public cloud platforms. This gives organizations full ownership of, and control over, their sensitive employee data, directly addressing the data sovereignty concerns raised by cloud-only commercial alternatives.

The system integrates with the following external services where necessary:

*   Firebase Authentication and Firestore — primary identity and data platform (can be replaced with self-hosted alternatives in future releases)
*   Firebase Storage — for document and file management
*   Team Mate API — for performance management data (goals, feedback cycles)
*   Email Service (SMTP or SendGrid) — for automated notifications
*   Biometric Devices (Phase 2 / V7) — for attendance punch-in/out
*   Accounting Software (Phase 2 / V7) — for payroll data export

The system is containerized using Docker, allowing it to be deployed on any server meeting minimum hardware requirements, regardless of operating system. All inter-service communication uses HTTPS/TLS encryption.

## 2.2 Product Functions Summary

The table below summarizes the major functional areas of the HRMS and the core problem each area addresses:

| Module | Core Function | Problem Addressed | AI/Automation |
| --- | --- | --- | --- |
| Core HR | Centralized employee records with validation | Duplicate records, scattered data | Duplicate detection on record creation |
| Leave | Apply, approve, and track leave with auto-balance | Manual leave tracking and errors | Auto-calculation, workflow automation |
| Attendance | Punch in/out, shift management, overtime | Manual time sheets and errors | Anomaly alerts, overtime auto-calc |
| Payroll | Salary calculation, payslip generation, export | Payroll errors and compliance risk | Automated calculation with rule engine |
| Recruitment | Job postings, applications, candidate pipeline | Slow hiring cycles | AI-assisted resume screening and ranking |
| Onboarding | Task checklists for new hires and exits | Manual onboarding coordination | Auto-generated tasks on hire/exit |
| Performance | Goals and feedback via Team Mate API | No visibility into employee performance | Scheduled data sync |
| Benefits | Benefit plans and employee enrollment | Manual benefits tracking | Auto payroll deduction links |
| Learning | Courses, enrollment, skill tracking | Skill gap visibility | AI skill-gap analysis and recommendations |
| Talent | Succession planning and talent pools | No proactive succession planning | Readiness scoring |
| Analytics | Real-time dashboards and reports | Lack of real-time HR visibility | AI-based attrition and hiring predictions |
| Self-Service | ESS and MSS portals | Employees relying on HR for basic tasks | Role-based dashboards with quick actions |
| Administration | Users, roles, settings, customization | Rigid, non-customizable systems | Configurable modules and settings |
| Behavioral Intelligence | Pulse Check surveys, Digital Twin simulations, Smart Meeting scheduling | Reactive attrition detection; no proactive morale signals or decision simulation tools | Sentiment trend analysis; rule-based simulation engine; calendar-integrated meeting scheduler |

## 2.3 User Characteristics

| Role | Description | Access Level | Tech Proficiency |
| --- | --- | --- | --- |
| Employee | Uses system for personal HR tasks: leave, payslips, profile updates, course enrollment | Own records only (ESS) | Basic computer literacy |
| Manager | Approves requests, monitors team attendance and leave, initiates HR actions for direct reports | Team-level data (MSS) | Comfortable with web apps |
| HR Admin | Manages all HR functions: payroll, recruitment, records, reports, onboarding | Organization-wide data | Experienced HR professional |
| System Admin | Configures system settings, manages users/roles, monitors audit logs, manages integrations | Full system access | IT/Technical background |
| Candidate | Applies for posted jobs; may optionally create account to track application status | Public careers page only | General public |

## 2.4 Design Principles

The following principles guide all design and development decisions, directly derived from the problem statement:

*   Simplicity: Only include features that serve real organizational needs. Avoid feature bloat.
*   Affordability: Modular architecture means organizations can choose which modules to activate.
*   Customizability: All key configurations (leave types, payroll rules, roles, workflows) are adjustable through the admin interface.
*   Data Ownership: The system is deployable on the organization's own infrastructure with no mandatory dependency on third-party cloud storage for sensitive data.
*   AI-Assisted Automation: Key processes (resume screening, attrition prediction, skill gap analysis) leverage AI/ML to reduce manual workload and surface insights proactively.
*   Role-Based Access: Every user sees only what their role requires — employees, managers, HR admins, and system admins each have distinct, configurable access levels.
*   Security First: All data is encrypted in transit and at rest. Authentication uses JWT tokens validated on every API call.

## 2.5 Constraints

*   The system must be deployable on a local server within the organization's internal network.
*   Development is performed by a single developer; therefore, complexity must be carefully managed per sprint.
*   The initial target database size is up to 500 employees for MVP; architecture must support scaling to 5,000+ for V7.
*   All communication must be encrypted (HTTPS/TLS 1.2+).
*   The system must remain functional without internet access for core operations (attendance, leave, payroll).

# 3\. Functional Requirements

Requirements are grouped by module. Each requirement carries:

*   ID: Unique identifier
*   Release: V1=Week 2, V2=Week 4, V3=Week 6, V4=Week 8, V5=Week 10, V6=Week 12, V7=Week 14
*   Priority: High / Medium / Low
*   Status: Unchanged / Updated / New (relative to SRS v1.0)

## 3.1 Core HR & Employee Database

This module addresses Problem P-01 (scattered, duplicate data) by providing a single, validated, audited source of truth for all employee records.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| HR-01 | The system shall allow HR Admin to create, read, update, and deactivate employee records. | V1 | High | Unchanged |
| HR-02 | Employee records shall include: first name, last name, date of birth, gender, marital status, nationality, phone, personal email, work email, address, city, state, postal code, country, emergency contact (name and phone), department, position, manager, hire date, employment status, employee type, and profile picture URL. | V1 | High | Unchanged |
| HR-03 | HR Admin shall be able to upload and manage employee documents (contracts, ID proofs, certificates) with version control. | V1 | High | Unchanged |
| HR-04 | The system shall provide a searchable employee directory accessible to HR Admins and Managers. | V1 | High | Unchanged |
| HR-05 | All changes to employee records shall be logged in an immutable audit trail capturing who made the change, what changed, when it occurred, and the originating IP address. | V1 | High | Unchanged |
| HR-06 | Employees shall be able to view their own profile in read-only mode for most fields. | V1 | High | Unchanged |
| HR-07 | HR Admin shall be able to manage departments and positions (create, edit, deactivate). | V2 | Medium | Unchanged |
| HR-08 | The system shall detect and flag potential duplicate employee records on creation (matching by name + date of birth or national ID), prompting the admin to confirm before saving. | V2 | High | New |
| HR-09 | The system shall enforce data validation rules on all employee fields (e.g., valid email format, date format, required fields) and display clear inline error messages. | V2 | High | New |
| HR-10 | The system shall support storing employee qualifications and previous employment history. | V5 | Medium | Unchanged |
| HR-11 | The system shall send automated alerts to HR and the employee when document expiry dates are approaching (e.g., visa, work permit, passport) — configurable lead time. | V5 | Medium | Updated |
| HR-12 | Employees shall be able to request updates to selected profile fields (phone, address, emergency contact) subject to HR or manager approval via configurable workflow. | V7 | Low | Updated |

## 3.2 Leave Management

This module eliminates manual leave tracking spreadsheets and email-based approvals, directly addressing P-02 and P-04.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| LVE-01 | HR Admin shall be able to configure leave types with: name, annual entitlement (days), carry-forward limit, accrual method, and whether approval is required. | V1 | High | Updated |
| LVE-02 | Employees shall be able to view their real-time leave balances for all leave types from their ESS dashboard. | V1 | High | Updated |
| LVE-03 | Employees shall be able to submit leave requests specifying: leave type, start date, end date, and reason. | V1 | High | Unchanged |
| LVE-04 | The system shall automatically calculate the number of working days requested, excluding weekends and public holidays (configurable by admin). | V1 | High | Updated |
| LVE-05 | Managers and HR Admins shall be able to view all pending requests and approve or reject them with mandatory comments. | V1 | High | Unchanged |
| LVE-06 | Upon approval, the system shall atomically deduct leave days from the employee's balance using a Firestore transaction to prevent data inconsistency. | V1 | High | Updated |
| LVE-07 | Email notifications shall be sent to the employee upon submission confirmation, and upon approval or rejection. | V1 | High | Unchanged |
| LVE-08 | HR Admin shall be able to manually adjust (add or deduct) employee leave balances with a mandatory reason logged in the audit trail. | V2 | Medium | Updated |
| LVE-09 | The system shall provide a calendar view of approved leaves: team view for managers and company-wide view for HR Admins. | V2 | Medium | Unchanged |
| LVE-10 | Leave requests shall support half-day options (AM or PM). | V3 | Medium | Unchanged |
| LVE-11 | Leave accrual rules (e.g., monthly accrual for part-time employees) shall be configurable by HR Admin. | V5 | Low | Unchanged |
| LVE-12 | Integration with external calendars (Google Calendar, Microsoft Outlook) for leave visibility. | V7 | Low | Unchanged |

## 3.3 Time & Attendance

Replaces manual time sheets, addresses P-02. Provides real-time attendance data to managers, addressing P-03.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| ATT-01 | HR Admin shall be able to define work shifts with: name, start time, end time, grace period, and overtime rate multiplier. | V2 | High | Unchanged |
| ATT-02 | Employees shall be able to punch in and out via the web interface; mobile browser support is required. | V2 | High | Unchanged |
| ATT-03 | The system shall record punch timestamps and automatically calculate total hours worked, late arrivals, early departures, and overtime hours. | V2 | High | Updated |
| ATT-04 | Employees shall be able to view their full attendance history, filterable by date range (daily, weekly, monthly views). | V2 | Medium | Updated |
| ATT-05 | HR Admin shall be able to view, filter, and manually add or edit attendance records for any employee, with all manual changes logged in the audit trail. | V2 | High | Updated |
| ATT-06 | Managers shall be able to view real-time and historical attendance for their direct reports. | V2 | High | Updated |
| ATT-07 | A real-time attendance dashboard shall display current punch status, late arrivals, and missed punch alerts for managers and HR Admins. | V4 | High | Updated |
| ATT-08 | The system shall support GPS location tagging when employees punch in/out via mobile browser. | V5 | Low | Updated |
| ATT-09 | Shift scheduling with employee-initiated shift swap requests, subject to manager approval. | V6 | Medium | Unchanged |
| ATT-10 | Integration with biometric devices (fingerprint, face recognition) for automated punch in/out. | V7 | Low | Unchanged |

## 3.4 Payroll

Automated payroll processing directly addresses P-05 (manual errors, compliance risk). The payroll engine is rule-based and configurable to meet organization-specific needs.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| PAY-01 | HR Admin shall be able to define payroll periods with: name, start date, end date, payment date, and status (draft, processing, closed). | V2 | High | Unchanged |
| PAY-02 | Basic salary, allowances, and recurring deductions shall be stored per employee and versioned (salary history retained). | V2 | High | Updated |
| PAY-03 | HR Admin shall be able to run payroll for a selected period, with the system automatically calculating: gross pay, all configured deductions, and net pay. | V2 | High | Unchanged |
| PAY-04 | The system shall generate branded PDF payslips with a full breakdown: basic salary, allowances, deductions, and net pay. | V2 | High | Unchanged |
| PAY-05 | Employees shall be able to view and download all their historical payslips from the ESS portal. | V2 | High | Unchanged |
| PAY-06 | HR Admin shall be able to export a payroll summary as CSV formatted for bank bulk transfer uploads. | V2 | High | Unchanged |
| PAY-07 | The system shall support manually entered one-time bonuses and reimbursements per payroll period. | V3 | Medium | Unchanged |
| PAY-08 | Payroll calculations shall use Firestore atomic transactions to prevent partial or inconsistent payroll runs. | V3 | High | New |
| PAY-09 | Tax calculations shall be based on configurable rules defined by HR Admin (country/region-specific tax tables). | V7 | Medium | Unchanged |
| PAY-10 | Integration with accounting software (QuickBooks, Xero) via configurable export formats. | V7 | Low | Unchanged |
| PAY-11 | Direct bank transfer file generation in standard formats (NACHA, SEPA) as configured by System Admin. | V7 | Low | Unchanged |

## 3.5 Recruitment (ATS)

Automates the recruitment pipeline to reduce slow hiring cycles (P-02). AI-assisted screening reduces manual candidate review time.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| REC-01 | HR Admin shall be able to create job postings with: title, description, department, location, employment type, required skills, and closing date. | V3 | High | Unchanged |
| REC-02 | Published job postings shall be automatically listed on a public-facing careers page requiring no login. | V3 | High | Unchanged |
| REC-03 | Candidates shall be able to apply online by submitting: name, email, phone, resume (file upload), and optional cover letter. | V3 | High | Unchanged |
| REC-04 | HR Admin shall be able to view all applicants for a posting and manually update their pipeline status: New, Screened, Interviewed, Offered, Hired, or Rejected. | V3 | High | Unchanged |
| REC-05 | Email notifications shall be sent to HR on new application submission, and to candidates on any status change. | V3 | High | Unchanged |
| REC-06 | The system shall use AI-assisted resume analysis to extract key skills, experience, and qualifications and generate a match score against the job posting requirements. | V5 | High | Updated |
| REC-07 | The system shall rank candidates for a posting by AI match score and display a shortlist to HR Admin, with the ability to override rankings. | V5 | High | New |
| REC-08 | Automated interview scheduling with calendar integration (manager and candidate availability matching). | V5 | Medium | Unchanged |
| REC-09 | Offer letter generation as a formatted PDF with e-signature workflow integration. | V5 | Medium | Unchanged |
| REC-10 | Talent pool management — save rejected or withdrawn candidates for future openings with notes. | V6 | Low | Unchanged |
| REC-11 | Recruitment analytics: time-to-hire per role, application source effectiveness, and cost-per-hire. | V6 | Medium | Unchanged |

## 3.6 Onboarding & Offboarding

Replaces manual onboarding coordination (emails, verbal instructions) with automated, trackable task checklists, addressing P-02.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| ONB-01 | HR Admin shall be able to create and manage reusable onboarding task templates (e.g., 'Set up laptop', 'Collect ID documents', 'System access request'). | V3 | High | Unchanged |
| ONB-02 | When an employee record is set to Active status, tasks shall be automatically generated from the applicable template and assigned to designated roles (e.g., IT, HR, Finance). | V3 | High | Unchanged |
| ONB-03 | Employees and assigned personnel shall be able to view their pending onboarding tasks and mark them as complete from their dashboard. | V3 | High | Unchanged |
| ONB-04 | HR Admin shall be able to monitor onboarding completion progress per employee with a visual progress dashboard. | V3 | High | Updated |
| ONB-05 | Offboarding task templates shall be supported for exiting employees (e.g., 'Return equipment', 'Revoke system access', 'Exit interview'). | V3 | High | Unchanged |
| ONB-06 | Exit interview digital forms shall be configurable and completable online by the exiting employee. | V6 | Medium | Updated |
| ONB-07 | Final settlement calculation shall include unused leave encashment based on current payroll and leave balance data. | V6 | Medium | Unchanged |
| ONB-08 | Automated integrations with IT systems for account creation and email setup on hire (configurable webhooks). | V7 | Low | Unchanged |

## 3.7 Performance Management (Team Mate Integration)

Surfaces performance data within the HRMS, giving managers and HR Admins real-time visibility into employee goals and feedback cycles, addressing P-03.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| PRF-01 | The system shall integrate with the Team Mate API to fetch employee goals, feedback cycles, and appraisal data. | V4 | High | Unchanged |
| PRF-02 | Employees shall be able to view their current goals, feedback received, and appraisal status in their ESS dashboard. | V4 | High | Unchanged |
| PRF-03 | Managers shall be able to view goals and feedback for all direct reports from their MSS dashboard. | V4 | High | Unchanged |
| PRF-04 | Performance data shall be synced daily via a scheduled background job; the last sync time and any sync errors shall be visible to System Admin. | V4 | Medium | Updated |
| PRF-05 | Support for OKRs, KPIs, 360-degree feedback, and appraisal cycles is provided via the Team Mate integration. | V4 | Medium | Unchanged |
| PRF-06 | Performance ratings shall be visible to HR Admin for use in promotion, reward, and succession planning decisions (manual process). | V6 | Medium | Updated |

## 3.8 Benefits Administration

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| BEN-01 | HR Admin shall be able to define benefit plans with: name, type, provider, description, employee contribution, company contribution, and eligibility criteria. | V5 | High | Unchanged |
| BEN-02 | Employees shall be able to view available benefit plans and enroll or make changes during configured open enrollment windows via the ESS portal. | V5 | High | Unchanged |
| BEN-03 | HR Admin shall be able to track all employee enrollments and manage dependent information. | V5 | Medium | Unchanged |
| BEN-04 | Benefit cost deductions shall be automatically linked to the payroll module. | V5 | High | Unchanged |
| BEN-05 | Open enrollment shall enforce configured deadlines with automated email reminders to employees who have not yet enrolled. | V5 | Medium | Unchanged |
| BEN-06 | Cost analysis reports shall display total company contribution vs. total employee contribution, filterable by benefit type and time period. | V5 | Medium | Unchanged |

## 3.9 Learning & Development

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| LRN-01 | HR Admin shall be able to create and publish courses with: title, description, category, estimated duration, delivery mode, instructor, skills gained, and certification flag. | V5 | High | Unchanged |
| LRN-02 | Employees shall be able to browse the course catalog and self-enroll from the ESS portal. | V5 | High | Unchanged |
| LRN-03 | The system shall track enrollment status (Enrolled, In Progress, Completed) and store downloadable completion certificates. | V5 | High | Unchanged |
| LRN-04 | The system shall perform an AI-driven skill-gap analysis comparing an employee's current skills against their job role requirements and flag gaps. | V5 | High | Updated |
| LRN-05 | The system shall generate personalized learning path recommendations for each employee based on skill gaps and career track. | V6 | Medium | Updated |
| LRN-06 | Integration with external training platforms (LinkedIn Learning, Coursera) to import course completions. | V7 | Low | Unchanged |

## 3.10 Talent Management & Succession Planning

Enables HR to proactively identify and develop high-potential employees, addressing P-03 (lack of forward-looking HR planning).

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| TAL-01 | HR Admin shall be able to create named talent pools (e.g., 'Future Leaders') with description and configurable selection criteria. | V6 | Medium | Unchanged |
| TAL-02 | Employees can be manually added to talent pools by HR Admin, with notes and rationale recorded. | V6 | Medium | Unchanged |
| TAL-03 | HR Admin shall be able to define succession plans for key positions, identifying potential successors and their readiness levels (Ready Now, 1-2 Years, 3+ Years). | V6 | Medium | Unchanged |
| TAL-04 | Development plans for identified successors shall include assigned courses, stretch projects, and mentoring arrangements. | V6 | Low | Unchanged |
| TAL-05 | Talent pipeline reports shall show the depth of succession coverage for critical positions. | V6 | Medium | Unchanged |

## 3.11 HR Analytics & Reporting

Directly addresses P-03 (lack of real-time HR visibility) and the need for proactive decision support. AI-powered predictions replace reactive management.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| REP-01 | The HR Admin dashboard shall display real-time key metrics: total headcount, active vs. inactive employees, pending leave requests, open positions, and current attendance status. | V1 | High | Updated |
| REP-02 | Pre-built reports shall include: employee roster, leave taken by department, monthly attendance summary, and payroll cost summary. | V4 | High | Unchanged |
| REP-03 | All reports shall be exportable as both PDF and CSV formats. | V4 | High | Unchanged |
| REP-04 | The system shall use AI/ML to calculate an attrition risk score per employee based on configurable signals (tenure, leave frequency, performance trends), displayed in the HR dashboard. | V5 | High | New |
| REP-05 | The system shall generate workforce planning alerts when headcount in a department falls below a configurable threshold or when projected attrition is high. | V5 | High | New |
| REP-06 | A custom report builder shall allow HR Admins to configure and save custom report views. | V7 | Medium | Updated |
| REP-07 | Scheduled report delivery shall allow configured reports to be emailed to specified recipients on a recurring schedule. | V7 | Low | Unchanged |

## 3.12 Employee & Manager Self-Service (ESS / MSS)

Directly addresses P-04 by giving employees and managers a single portal for all common HR tasks, reducing the burden on HR staff.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| ESS-01 | The Employee dashboard (ESS) shall display: current leave balances, pending leave requests, latest payslip download link, upcoming team events, and quick-action buttons for common tasks. | V1 | High | Updated |
| ESS-02 | The Manager dashboard (MSS) shall display: list of direct reports, pending approvals (leave, profile changes), team attendance snapshot, and team leave calendar. | V1 | High | Updated |
| ESS-03 | Managers shall be able to approve or reject leave requests directly from the MSS dashboard without navigating to a separate module. | V1 | High | Unchanged |
| ESS-04 | Employees shall be able to request updates to limited profile fields (phone, address, emergency contact) with the workflow routed to HR or manager for approval. | V7 | Low | Updated |
| ESS-05 | Managers shall be able to initiate promotion, transfer, and salary change requests with supporting justification, subject to HR Admin approval workflow. | V7 | Low | Unchanged |
| ESS-06 | Employees shall be able to request flexible work arrangements (remote work, shift changes) subject to manager approval. | V7 | Low | Unchanged |

## 3.13 System Administration & Customization

Addresses the problem that commercial HR software is rigid and non-customizable. This module gives System Admins granular control over the system's behavior, modules, and appearance.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| ADM-01 | System Admin shall be able to manage user accounts and assign roles with granular permissions using Role-Based Access Control (RBAC). | V1 | High | Unchanged |
| ADM-02 | System Admin shall be able to configure global organizational settings: company name, logo, timezone, date/number format, and primary currency. | V2 | High | Updated |
| ADM-03 | System Admin shall have access to a searchable and filterable audit log showing all data access and modification events. | V1 | High | Updated |
| ADM-04 | System Admin shall be able to enable or disable individual modules (e.g., disable Recruitment if not needed), allowing organizations to deploy only what they use. | V3 | High | New |
| ADM-05 | System Admin shall be able to configure integrations: email service (SMTP credentials), Team Mate API (key, endpoint), and any other third-party connections. | V4 | High | Updated |
| ADM-06 | System Admin shall be able to trigger and download a full data export (all employee data, audit logs) as encrypted archive for data ownership and compliance purposes. | V5 | High | New |
| ADM-07 | System Admin shall be able to permanently delete a specific employee's personal data on request, with all deletions logged (GDPR right to erasure). | V7 | Medium | New |
| ADM-08 | Multi-factor authentication (MFA) shall be enforced for System Admin and HR Admin accounts. | V7 | Medium | Unchanged |
| ADM-09 | API key management for third-party integration credentials, stored encrypted. | V7 | Low | Unchanged |

## 3.14 Candidate Portal

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| CAN-01 | A public careers page shall list all active job postings with no login required. | V3 | High | Unchanged |
| CAN-02 | Candidates shall be able to submit applications directly from the careers page, including resume file upload. | V3 | High | Unchanged |
| CAN-03 | Candidates may optionally register an account to log in and track the status of their application. | V5 | Low | Unchanged |
| CAN-04 | Candidates shall receive automated email updates when their application status changes. | V3 | High | Unchanged |

## 3.15 Behavioral Intelligence Module

This module elevates the HRMS from a record-keeping system into a proactive Decision-Support HRMS. It introduces three tightly scoped features designed to surface behavioral signals, enable pre-emptive manager action, and close the loop between system workflows and real-world scheduling. All features are implemented using rule-based logic and lightweight sentiment aggregation; no heavy ML inference pipeline is required. Features address Problem P-03 (lack of predictive insight) and P-04 (over-reliance on HR staff for coordination) in a privacy-preserving, implementation-realistic manner.

**Sub-module A: Pulse Check — Anonymous Emotional Climate Scanner**

A lightweight, configurable micro-survey embedded in the ESS dashboard. Employees complete 2–3 anonymised questions on a weekly or bi-weekly schedule. Responses are aggregated at the team and department level only; no individual response is ever stored or traceable. The FastAPI backend applies a weighted average score per cohort and writes trend data to a dedicated Firestore collection (‘pulse\_aggregates’). Managers see a sentiment trend line for their team; HR Admins see an anonymised heatmap across departments. A configurable threshold triggers an automated flag in the HR Analytics dashboard when a team’s score drops below the baseline for two or more consecutive cycles.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| BIM-01 | HR Admin shall be able to configure Pulse Check surveys with: question text, response type (1–5 scale, Yes/No/Maybe, or single-word free text), cadence (weekly or bi-weekly), and the minimum team size below which results are suppressed to prevent individual identification (default: 5). | V5 | High | New |
| BIM-02 | A Pulse Check prompt shall appear on the ESS dashboard at the start of each configured cycle. Employees may dismiss it once; the system shall record participation rate per department without attributing responses to individuals. Reminder notifications shall be sent at the midpoint of the cycle to non-respondents. | V5 | High | New |
| BIM-03 | The system shall calculate a team sentiment score each cycle by computing a weighted average of numeric responses (scale questions) and a positive/negative/neutral ratio for categorical responses. Free-text single-word entries shall be rendered as a word cloud visible only to HR Admins (not managers) and shall never be stored linked to employee identity. | V5 | High | New |
| BIM-04 | The Manager MSS dashboard shall display a Pulse Check panel showing: the team’s sentiment score for the current and previous two cycles as a trend line chart, a colour-coded status indicator (Green / Amber / Red based on configurable thresholds), and a participation rate percentage. The panel shall display no individual-level data. | V5 | High | New |
| BIM-05 | The HR Admin Analytics dashboard shall display a department-level sentiment heatmap showing the current cycle score per department, colour-coded by threshold band. When a team’s score falls below the configured Amber threshold for two or more consecutive cycles, the system shall automatically raise a ‘Morale Alert’ visible to HR Admins. The alert shall recommend, but not enforce, follow-up actions (e.g., one-to-one check-in, workload review). No individual response data shall be disclosed at any point. | V6 | High | New |

**Sub-module B: Digital Twin — What-If Simulation for Managers**

A read-only rule-based simulation engine that allows managers to model the projected impact of common organisational decisions before committing them. The engine reads live data from Firestore (headcount, leave balances, payroll figures, attendance overlap, succession readiness scores) and applies configurable calculation rules to produce projected outputs. No data is written to operational collections during a simulation; all intermediate results are stored in a transient Firestore sub-collection scoped to the requesting manager’s session and automatically purged after 24 hours.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| BIM-06 | The Manager MSS dashboard shall include a ‘What-If Simulator’ panel. Managers shall be able to select a simulation scenario type from a configurable list (initially: Remote Work Approval, Promotion Impact, New Hire Addition) and set the relevant parameters (e.g., number of employees, target employee, planned start quarter). | V6 | Medium | New |
| BIM-07 | For the ‘Remote Work Approval’ scenario, the simulation engine shall read current approved remote and leave records for the team and calculate projected in-office attendance overlap for the proposed period. Output shall flag any days where in-office coverage falls below a configurable minimum headcount threshold. | V6 | Medium | New |
| BIM-08 | For the ‘Promotion Impact’ scenario, the engine shall retrieve the selected employee’s succession readiness score, current skill profile, and reporting chain. Output shall show: successor readiness rating, training gap to target role (linked to LRN module), and the proposed updated reporting structure visualised as a text-based org-chart preview. | V6 | Medium | New |
| BIM-09 | For the ‘New Hire Addition’ scenario, the engine shall project: incremental monthly payroll cost based on the entered target salary, estimated onboarding task load (number of tasks from the applicable template), and a configurable equipment or desk resource checklist pre-populated from HR Admin-defined resource templates. Simulation output is read-only and does not create any draft records. | V7 | Medium | New |

**Sub-module C: Smart Meeting Scheduler for HR Workflows**

When an HR workflow reaches a step that requires a face-to-face or virtual meeting (e.g., exit interview, disciplinary hearing, probation review), the system automatically transitions from task assignment to meeting coordination. The scheduler queries the availability calendars of all required participants via the configured calendar integration (Google Calendar or Microsoft Outlook, as set by System Admin) and proposes up to three time slots within a configurable scheduling window. Once a slot is confirmed, the system creates the calendar event, attaches the meeting link to the relevant HR workflow record, and sends confirmation emails to all participants.

| ID | Requirement | Release | Priority | Status |
| --- | --- | --- | --- | --- |
| BIM-10 | HR Admin shall be able to configure which HR workflow steps trigger the Smart Meeting Scheduler (e.g., ‘Exit Interview’, ‘Probation Review’, ‘Disciplinary Hearing’), and for each step define: the required participant roles, default meeting duration, and the scheduling window (number of business days ahead to search for availability). | V6 | High | New |
| BIM-11 | When a configured workflow step is reached, the system shall query the availability of all required participants via the calendar API and identify up to three non-overlapping time slots within the scheduling window. The system shall present these slots to the initiating HR Admin for confirmation. All slot proposal logic shall be rule-based (earliest-available-first within business hours), with no AI inference required. | V6 | High | New |
| BIM-12 | Once a time slot is confirmed, the system shall create a calendar event for all participants via the calendar API, embed a video conferencing link if configured (e.g., Google Meet, Microsoft Teams), record the confirmed meeting date and time against the relevant employee’s HR workflow record in Firestore, and send confirmation email notifications to all participants. If no mutual availability is found within the scheduling window, the system shall notify the HR Admin and allow manual scheduling. | V6 | High | New |

# 4\. Non-Functional Requirements

| ID | Category | Requirement | Target |
| --- | --- | --- | --- |
| NFR-01 | Performance | Dashboard page load time shall not exceed 3 seconds for up to 500 concurrent employees under normal load. | All |
| NFR-02 | Performance | API response time (excluding Firebase/network latency) shall be 500 ms or less for all endpoints. | All |
| NFR-03 | Security | All communication between client and server shall be encrypted using TLS 1.2 or higher (HTTPS enforced). | All |
| NFR-04 | Security | Authentication shall be handled by Firebase Auth. JWT session tokens shall be verified server-side on every API request. | All |
| NFR-05 | Security | Role-based access control shall be enforced at both the API layer (FastAPI middleware) and the Firestore security rules layer. | All |
| NFR-06 | Security | Sensitive data fields (salaries, national IDs, personal contact details) shall be encrypted at rest using Firestore native encryption. | All |
| NFR-07 | Reliability | All critical write operations (leave approval, payroll run, balance deduction) shall be executed as Firestore atomic transactions to prevent data inconsistency. | All |
| NFR-08 | Availability | System uptime target is 99.5% during defined business hours when deployed on organization's local server. | All |
| NFR-09 | Scalability | The system shall support up to 5,000 employee records with acceptable performance by V7. Architecture shall allow horizontal scaling via additional Docker containers. | V7 |
| NFR-10 | Usability | The UI shall be fully responsive and function correctly on desktop, tablet, and mobile browsers (Chrome, Firefox, Edge — latest two versions). | All |
| NFR-11 | Usability | Consistent design system using Bootstrap 5 with intuitive navigation. Maximum 3 clicks to reach any primary function. | All |
| NFR-12 | Maintainability | Code shall be modular, fully documented, and adhere to PEP 8 (Python/FastAPI) and standard JavaScript best practices. | All |
| NFR-13 | Customizability | Core configurations (leave types, payroll rules, roles, modules) shall be adjustable through the admin UI without code changes. | V2 |
| NFR-14 | Data Sovereignty | The system shall be fully operational on an organization's private local server with no mandatory transmission of sensitive employee data to external cloud services. | All |
| NFR-15 | Portability | The system shall be containerized using Docker Compose for reproducible, one-command deployment on any compatible server. | All |
| NFR-16 | Compliance | GDPR compliance: the system shall support full user data export on request and permanent deletion with audit log entry. | V7 |
| NFR-17 | Compliance | SOC 2 principles shall be followed: documented access control, change management procedures, and system monitoring. | V7 |
| NFR-18 | Data Integrity | The system shall enforce uniqueness constraints on key employee identifiers (work email, national ID) and flag potential duplicates before record creation. | V2 |
| NFR-19 | AI Ethics | AI-generated recommendations (attrition risk, skill gap, resume ranking) shall display the confidence level and data basis to HR Admins; no automated adverse action shall be taken without human review. | V5 |
| NFR-20 | Privacy | Pulse Check response data shall never be stored at the individual employee level in Firestore. Only aggregated cohort scores (minimum cohort size: 5) shall be persisted. The raw survey submission endpoint shall be designed so that no user identifier, session token, or IP address is written alongside response values; the FastAPI layer shall strip all identifying metadata before aggregating and writing to the pulse_aggregates collection. | V5 |
| NFR-21 | Data Isolation | Digital Twin simulation results shall be written exclusively to a session-scoped Firestore sub-collection and must not modify any operational collection (employees, payroll, leave, attendance). Session data shall be automatically purged by a scheduled Cloud Function after 24 hours. Firestore security rules shall enforce write-denial to operational collections from the simulation service context. | V6 |
| NFR-22 | Integration Resilience | The Smart Meeting Scheduler shall degrade gracefully if the configured calendar API is unavailable or returns an error. In such cases, the system shall notify the HR Admin of the failure, log the error to the audit trail, and present a manual scheduling fallback form. The failure of the scheduling sub-system shall not block or stall the parent HR workflow task. | V6 |

# 5\. Assumptions and Dependencies

## 5.1 Assumptions

*   The organization has a stable internal network and a dedicated server with sufficient resources for Docker-based deployment.
*   Users access the system via modern web browsers (Chrome, Firefox, or Edge — latest two major versions) with JavaScript enabled.
*   Firebase services (Authentication, Firestore, Storage) are fully operational and configured by the System Admin prior to deployment.
*   The Team Mate API is accessible and provides the documented endpoints required for performance data synchronization.
*   Email service credentials (SMTP or SendGrid) are provided and operational.
*   The developer has secure access to all required API keys and infrastructure credentials.
*   The initial deployment targets up to 500 employee records; scalability beyond this is addressed incrementally toward V7.
*   All AI/ML features use models and inference that can be called via API (no on-device GPU required for initial versions).

## 5.2 Dependencies

| Dependency | Purpose / Notes |
| --- | --- |
| Firebase Auth | User authentication and JWT issuance |
| Firestore | Primary NoSQL database for all HR data |
| Firebase Storage | File storage for documents, resumes, certificates |
| Team Mate API | Performance data sync (goals, feedback); external dependency |
| Email Service (SMTP/SendGrid) | Transactional email notifications |
| Docker & Docker Compose | Containerization for local deployment |
| Bootstrap 5 | Front-end UI component framework |
| FastAPI (Python) | Backend REST API framework |
| AI/ML API | Resume analysis, attrition scoring, skill-gap analysis (OpenAI or equivalent — configurable) |
| Biometric SDK (Phase 2) | Hardware vendor SDK required for V7 biometric integration |
| Accounting Software API (Phase 2) | Required for V7 payroll export integration |
| Calendar API (Google / Microsoft) | Required for Smart Meeting Scheduler (BIM-10 to BIM-12). Google Calendar API or Microsoft Graph Calendar API; configured by System Admin. System must operate without this integration for all non-scheduling workflows. |

# 6\. Revision History

| Version / Date | Summary of Changes |
| --- | --- |
| V1.0 — 2026-03-04 | Initial SRS with phased release requirements. (System Architect) |
| V2.0 — 2026-03-11 | Major revision aligned to updated problem statement. Added: Problem Context table (Section 1.3); Design Principles (Section 2.4); AI-powered features (REP-04, REP-05, REC-06, REC-07, LRN-04, LRN-05); Data integrity requirements (HR-08, HR-09, PAY-08, NFR-18); Data sovereignty NFR (NFR-14); Module enable/disable (ADM-04); Data export and GDPR delete (ADM-06, ADM-07); AI ethics NFR (NFR-19); Customizability NFR (NFR-13). Updated 22 existing requirements for precision and completeness. Status column added to all requirement tables. |
| V2.1 — 2026-04-21 | Decision-Support enhancement. Added new Section 3.15 — Behavioral Intelligence Module — comprising three sub-modules: (A) Pulse Check anonymous emotional climate scanner (BIM-01 to BIM-05, V5–V6, High priority); (B) Digital Twin what-if simulation engine for managers (BIM-06 to BIM-09, V6–V7, Medium priority); (C) Smart Meeting Scheduler for HR workflows (BIM-10 to BIM-12, V6, High priority). Updated Section 2.2 Product Functions Summary to include the Behavioral Intelligence module row. Added non-functional requirements NFR-20 (Pulse Check privacy — anonymous aggregation only), NFR-21 (Digital Twin data isolation — session-scoped writes, no operational collection mutations), and NFR-22 (Smart Meeting Scheduler integration resilience — graceful degradation on calendar API failure). Updated Section 5.2 Dependencies to include Calendar API. All new requirements are Status: New. |
| — End of Document — |  |

_— End of Document —_