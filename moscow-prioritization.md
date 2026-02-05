# MoSCoW Prioritization — Hospital Scheduling Solution

## Overview

MoSCoW is a prioritization technique that categorizes requirements into:
- **M**ust Have — Critical for launch, non-negotiable
- **S**hould Have — Important but not critical for Day 1
- **C**ould Have — Nice to have, if time/budget permits
- **W**on't Have (this time) — Out of scope for current phase

---

## Requirements Prioritization Matrix

### MUST HAVE ✅
*Without these, the solution fails to deliver core value*

| ID | Requirement | Rationale |
|----|-------------|-----------|
| M1 | Real-time appointment availability | Core booking functionality |
| M2 | Patient booking/cancellation workflow | Essential user journey |
| M3 | Automated SMS/email reminders | Primary no-show reduction mechanism |
| M4 | Doctor calendar integration | Prevents double-booking |
| M5 | Secure patient authentication | GDPR compliance, data protection |
| M6 | Basic appointment search & filter | Usability requirement |
| M7 | Admin dashboard for staff | Operational management |

### SHOULD HAVE 🟡
*Significant value-add, target for release but can defer if needed*

| ID | Requirement | Rationale |
|----|-------------|-----------|
| S1 | AI-powered prediction engine | Optimizes scheduling efficiency |
| S2 | Analytics & reporting dashboard | Data-driven decision making |
| S3 | Intelligent waitlist management | Fills cancelled slots automatically |
| S4 | Patient appointment history | Better context for care |
| S5 | Staff workload balancing | Operational efficiency |
| S6 | Integration with hospital EHR | Seamless data flow |

### COULD HAVE 🔵
*Desirable enhancements, not essential for core value*

| ID | Requirement | Rationale |
|----|-------------|-----------|
| C1 | Chatbot for booking assistance | Reduces call center load |
| C2 | Multi-language support | Accessibility improvement |
| C3 | Patient feedback surveys | Continuous improvement |
| C4 | Video consultation scheduling | Future service expansion |
| C5 | Family/dependent booking | Convenience feature |
| C6 | Voice-activated booking | Accessibility enhancement |

### WON'T HAVE (This Phase) ⛔
*Explicitly out of scope to manage expectations*

| ID | Requirement | Rationale |
|----|-------------|-----------|
| W1 | VR check-in experience | Not mature technology for healthcare |
| W2 | Wearable device integration | Limited patient adoption |
| W3 | Cryptocurrency payments | Not relevant to NHS context |
| W4 | Social media booking | Security concerns, low demand |
| W5 | Third-party marketplace | Scope creep risk |

---

## Prioritization Criteria

Each requirement was evaluated against:

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Business Value | 30% | Direct impact on KPIs (no-shows, utilization) |
| Technical Feasibility | 25% | Implementation complexity |
| Regulatory Compliance | 20% | GDPR, NHS standards, data protection |
| User Impact | 15% | Patient and staff experience |
| Dependencies | 10% | Blocks other work if not done |

---

## Phase 1 Scope Summary

**In Scope (Must + Should):**
- 7 Must Have requirements
- 6 Should Have requirements
- Estimated development: 6-8 months

**Deferred to Phase 2:**
- 6 Could Have requirements
- All Won't Have items confirmed out of scope

---

## Stakeholder Sign-off

| Stakeholder | Role | Approval Status |
|-------------|------|-----------------|
| Operations Director | Business Sponsor | ☐ Pending |
| IT Director | Technical Sponsor | ☐ Pending |
| Clinical Lead | User Representative | ☐ Pending |
| Patient Representative | User Advocate | ☐ Pending |

---

*Document Version: 1.0*  
*Last Updated: Week 3 Assignment*  
*Author: Business Analyst*
