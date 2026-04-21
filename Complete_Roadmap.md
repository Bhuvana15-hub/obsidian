## Complete HRMS Project Roadmap (14 Weeks, 7 Sprints)

Based on your **SRS v2.1**, the full system is delivered incrementally over **7 two-week sprints** (14 weeks total).  
Below is the complete roadmap from V1 (MVP) through V7 (full feature set, including AI and advanced modules).

> **MVP** = V1 (Week 2)  
> **Full system** = V7 (Week 14)

---

### Sprint 1 (Weeks 1–2) – **V1: Core HR + Leave + Self-Service**  
*Goal: Replace spreadsheets and manual leave tracking.*

| Module | Deliverables |
|--------|---------------|
| Core HR | Employee CRUD, audit log, employee directory, profile view |
| Leave | Configure leave types, request/approve, auto-balance deduction, email notifications |
| Self-Service | ESS dashboard (balance, pending requests), MSS dashboard (direct reports, approvals) |
| Analytics | HR dashboard: headcount, active/inactive, pending leaves |
| Admin | RBAC user management, audit log viewer |

**Exit Criteria**  
- ✅ HR can create/edit employees with audit trail  
- ✅ Employee applies for leave → balance updates after approval  
- ✅ Manager approves/rejects from dashboard  
- ✅ System runs on-premise with Docker  

---

### Sprint 2 (Weeks 3–4) – **V2: Attendance + Payroll (Basic) + Data Integrity**  
*Goal: Eliminate timesheets and manual payroll errors.*

| Module | Deliverables |
|--------|---------------|
| Attendance | Shift definitions, web punch in/out, auto-calc hours/overtime, manager real-time view |
| Payroll | Payroll periods, salary history, run payroll → PDF payslip, bank CSV export |
| Core HR | Duplicate detection, field validation, department/position management |
| Leave | Manual balance adjustment, team calendar view |
| Admin | Global org settings (timezone, logo, currency) |

**Exit Criteria**  
- ✅ Employee punches in/out → hours calculated  
- ✅ HR runs payroll → payslip + CSV generated  
- ✅ System prevents duplicate employee records  

---

### Sprint 3 (Weeks 5–6) – **V3: Recruitment + Onboarding/Offboarding**  
*Goal: Automate hiring and employee lifecycle transitions.*

| Module | Deliverables |
|--------|---------------|
| Recruitment | Job postings, public careers page, applicant pipeline, email updates |
| Onboarding | Task templates, auto-task assignment on hire, progress dashboard |
| Offboarding | Task templates on exit, exit interview form (basic) |
| Admin | Module enable/disable (modular architecture) |

**Exit Criteria**  
- ✅ Candidate applies via careers page  
- ✅ HR moves applicant → email sent  
- ✅ New hire → onboarding tasks auto-created  
- ✅ Offboarding tasks triggered on deactivation  

> **Note:** AI resume screening (V5) is deferred.

---

### Sprint 4 (Weeks 7–8) – **V4: Performance Integration + Enhanced Reporting**  
*Goal: Provide real‑time HR visibility and goal tracking.*

| Module | Deliverables |
|--------|---------------|
| Performance | Team Mate API integration, daily sync of goals/feedback, ESS/MSS goal views |
| Analytics | Pre‑built reports (employee roster, leave summary, payroll cost) → PDF/CSV export |
| Attendance | Real‑time dashboard with late/missed punch alerts |
| Admin | Integration configuration UI (email, Team Mate API) |

**Exit Criteria**  
- ✅ Employee sees goals from Team Mate in ESS  
- ✅ Manager sees team goals  
- ✅ HR downloads any report as PDF/CSV  
- ✅ Attendance alerts show on manager dashboard  

---

### Sprint 5 (Weeks 9–10) – **V5: AI Features + Benefits + Learning (Basic)**  
*Goal: Introduce predictive insights and skill development.*

| Module | Deliverables |
|--------|---------------|
| Analytics | AI attrition risk score per employee, workforce planning alerts |
| Recruitment | AI resume screening (match score, ranking) – *requires external AI API* |
| Learning | Course catalog, self‑enrollment, completion tracking, **AI skill‑gap analysis** |
| Benefits | Benefit plans, employee enrollment, auto payroll deduction links |
| Pulse Check (BIM‑01 to BIM‑04) | Anonymous weekly surveys, team sentiment scores, manager trend line (privacy‑preserving) |
| Admin | Full data export (encrypted archive) |

**Exit Criteria**  
- ✅ HR sees attrition risk scores and alerts  
- ✅ AI ranks candidates by resume match  
- ✅ Employee takes course → skill gap flagged  
- ✅ Pulse Check aggregates anonymously (no individual data stored)  

---

### Sprint 6 (Weeks 11–12) – **V6: Talent Management + Digital Twin + Smart Meeting Scheduler**  
*Goal: Proactive succession planning and decision support.*

| Module | Deliverables |
|--------|---------------|
| Talent | Talent pools, succession plans for key positions, readiness levels, development plans |
| Digital Twin (BIM‑06 to BIM‑09) | What‑if simulator: Remote work impact, promotion impact, new hire cost (session‑scoped, no live writes) |
| Smart Meeting Scheduler (BIM‑10 to BIM‑12) | Auto calendar availability, slot proposals, event creation (Google/Outlook) |
| Recruitment | Talent pool management, recruitment analytics (time‑to‑hire, source effectiveness) |
| Onboarding | Enhanced offboarding: final settlement calculation |
| Performance | Performance ratings visible to HR for promotion decisions |

**Exit Criteria**  
- ✅ HR creates succession plans with readiness scores  
- ✅ Manager simulates promotion → sees successor readiness + training gaps  
- ✅ Workflow step (e.g., exit interview) auto‑suggests meeting slots → creates calendar event  
- ✅ System gracefully handles calendar API failures (NFR‑22)  

---

### Sprint 7 (Weeks 13–14) – **V7: Advanced Integrations + Compliance + Polish**  
*Goal: Enterprise readiness, compliance, and full customization.*

| Module | Deliverables |
|--------|---------------|
| Attendance | Biometric device integration (fingerprint/face) |
| Payroll | Tax tables, accounting software export (QuickBooks/Xero), direct bank file (NACHA/SEPA) |
| Learning | External training platform integration (LinkedIn Learning, Coursera) |
| ESS/MSS | Profile update requests (with approval), promotion/transfer requests, flexible work arrangements |
| Admin | GDPR right to erasure (permanent delete), MFA for admin accounts, API key management |
| Reports | Custom report builder, scheduled email delivery |
| Leave | External calendar sync (Google/Outlook) |

**Exit Criteria**  
- ✅ Biometric punch works (if hardware available)  
- ✅ Payroll tax calculation configurable  
- ✅ Admin can permanently delete employee data with audit log  
- ✅ MFA enforced for all admin accounts  

---

## Summary Timeline (14 Weeks)

| Sprint | Weeks | Release | Core Theme |
|--------|-------|---------|-------------|
| 1 | 1–2 | V1 | Core HR + Leave + Self‑Service (MVP) |
| 2 | 3–4 | V2 | Attendance + Payroll + Data Integrity |
| 3 | 5–6 | V3 | Recruitment + Onboarding/Offboarding |
| 4 | 7–8 | V4 | Performance Integration + Reporting |
| 5 | 9–10 | V5 | AI Features + Benefits + Learning + Pulse Check |
| 6 | 11–12 | V6 | Talent Management + Digital Twin + Meeting Scheduler |
| 7 | 13–14 | V7 | Advanced Integrations + Compliance + Polish |

---

## Key Dependencies & Assumptions

| Dependency | Needed By Sprint |
|------------|------------------|
| Firebase Auth + Firestore | Sprint 1 |
| SMTP/email service | Sprint 1 |
| Team Mate API | Sprint 4 |
| AI/ML API (OpenAI or similar) | Sprint 5 |
| Google/Outlook Calendar API | Sprint 6 |
| Biometric SDK | Sprint 7 (optional) |
| Accounting software API | Sprint 7 (optional) |

**Assumptions**  
- Single developer → each sprint’s scope is realistic (no over‑commitment)  
- Organization provides local server with Docker support  
- All third‑party APIs are accessible and documented  

---

## Risk Mitigation (Full Project)

| Risk | Mitigation |
|------|-------------|
| AI API cost/availability | Use configurable provider; fallback to rule‑based scoring |
| Team Mate API changes | Versioned integration; manual override for critical data |
| Calendar API downtime | Smart Scheduler falls back to manual scheduling (NFR‑22) |
| Biometric hardware variance | Abstract device layer; support mock mode for testing |
| GDPR compliance complexity | Implement export/delete only in V7 after validation |

