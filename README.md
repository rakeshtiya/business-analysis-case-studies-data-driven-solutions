# 📊 Business Analyst Portfolio — Real-World Case Studies

> **Transforming complex business problems into data-driven, actionable solutions**

[![BA Skills](https://img.shields.io/badge/Skills-Requirements%20Gathering%20%7C%20Financial%20Analysis%20%7C%20Process%20Mapping-blue)]()
[![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20MoSCoW%20%7C%20ROI%20Analysis-green)]()
[![Domain](https://img.shields.io/badge/Domains-Healthcare%20%7C%20Retail%20%7C%20IT%20Systems-orange)]()

---

## 👋 About This Portfolio

This repository showcases my work as a **Business Analyst Intern** at London Success Academy, where I tackled three progressively complex, industry-relevant case studies. Each project demonstrates my ability to:

- **Diagnose root causes** — not just symptoms
- **Quantify business impact** — with ROI, payback periods, and financial modelling
- **Recommend actionable solutions** — backed by stakeholder analysis and risk mitigation
- **Communicate clearly** — to both technical and non-technical audiences

---

## 🎯 The Three Case Studies

| Week | Industry | Challenge | Key Outcome |
|------|----------|-----------|-------------|
| [Week 1](#week-1-legacy-crm-modernization) | IT / Enterprise Systems | Legacy CRM causing complaints process failure | Recommended modern CRM procurement with 8-12 week deployment |
| [Week 2](#week-2-retail-checkout-optimization) | Retail Operations | 8-minute queue times crushing customer satisfaction | Hybrid kiosk + app strategy with **115% ROI** |
| [Week 3](#week-3-hospital-appointment-scheduling) | Healthcare | £12.8M annual loss from scheduling inefficiencies | Self-scheduling app delivering **£9.7M annual savings** |

---

## 📁 Week 1: Legacy CRM Modernization

### 🔴 The Problem
A mid-sized IT organization was trapped with an **outdated Delphi-based CRM** that was:
- Failing to capture complaints across channels (30% complaint loss)
- Creating 3-5x slower resolution times than competitors
- Causing regulatory compliance risks (no audit trails)
- Impossible to maintain (Delphi developers retiring, 10x contractor premiums)

Previous attempts to convert to C# had **failed** due to undocumented legacy logic and scope creep.

### 🔍 My Analysis Approach

**1. Root Cause Identification**
I mapped the six stages of complaint management and identified where each was breaking:

| Stage | Current Failure | Business Impact |
|-------|-----------------|-----------------|
| Incoming | No omnichannel capture | Majority of complaints never logged |
| Assignment | No auto-prioritization | High-priority issues sit unresponded |
| Investigation | No ERP linkage | Delayed root cause analysis |
| CAPA | Spreadsheet-based | Audit failures |
| Resolution | No customer portal | Satisfaction drops |
| Closure | No analytics | Zero improvement cycle |

**2. Options Evaluation**
I evaluated three strategic paths:

| Option | Approach | Risk Level | Time to Value |
|--------|----------|------------|---------------|
| V1 | Convert Delphi → C# | 🔴 High | 18-24 months |
| V2 | Procure Modern CRM | 🟢 Low | 8-12 weeks |
| V3 | Custom Build | 🟡 Medium | 24+ months |

**3. Key Insight**
> "Technical translation is not functional improvement. Converting Delphi line-by-line produces C# that still can't do omnichannel or AI routing."

### ✅ Recommendation: Modern CRM Procurement (V2)

**Why V2 wins:**
- ⏱️ **Fastest time to value** — Core capabilities live in 8-12 weeks
- 💰 **50-70% lower TCO** — vs. custom build or conversion
- 🛡️ **Lowest delivery risk** — Proven implementation playbooks
- 🔮 **Future-proof** — Vendor handles upgrades, AI capabilities built-in

### 📂 Deliverables
- [Full Analysis Report](./Week1-CRM-Modernization/deliverables/)
- [Options Comparison Matrix](./Week1-CRM-Modernization/analysis/)

---

## 📁 Week 2: Retail Checkout Optimization

### 🔴 The Problem
A major UK retail chain (similar to Tesco/Walmart) faced:
- **8-minute average queue times** at peak hours
- **70% customer satisfaction** (target: 85%+)
- Staff burnout and operational inefficiency
- Customers abandoning purchases due to wait times

### 🔍 My Analysis Approach

**1. Quantified the Pain**
- Qualitative: Customer complaints, staff pressure surveys
- Quantitative: Wait times, throughput rates, satisfaction scores

**2. Options Evaluated**

| Option | Investment | Wait Time Impact | Staff Savings | ROI |
|--------|------------|------------------|---------------|-----|
| A: Upgrade Tills | £1.5M | 8 min → 6 min | 0% | 67% |
| B: Self-Service Kiosks | £5M | 8 min → 4 min | 15% | 70% |
| C: Mobile Scan & Go App | £2M | 8 min → 2-3 min | 5% | **115%** |

**3. Risk Mitigation Analysis**
For each option, I identified risks and proposed mitigations:

| Option | Key Risk | Severity | Mitigation |
|--------|----------|----------|------------|
| Kiosks | 5% theft increase | Medium | AI cameras, weight verification |
| Mobile App | Tech literacy barriers | High | In-store tutorials, loyalty incentives |

### 📊 Financial Model (My Calculations)

```
Assumptions:
- 100 stores in chain
- £1M revenue per store annually
- £100K staff cost per store

Option C ROI Calculation:
- Cost: £2M (chain-wide development)
- Annual Gain: £2M extra sales + £0.5M staff savings - £0.2M maintenance
- Net Annual Benefit: £2.3M
- ROI: (£2.3M ÷ £2M) × 100 = 115%
- Payback: £2M ÷ £2.3M = 0.9 years (≈11 months)
```

### ✅ Recommendation: Hybrid Strategy

**Phase 1 (Months 1-3):** Pilot kiosks in 5 stores
**Phase 2 (Months 4-12):** Rollout to 50 stores
**Phase 3 (Year 2+):** Launch mobile app for tech-savvy customers

**KPIs Defined:**
- Queue times: 8 min → <5 min (40% reduction)
- Satisfaction: 70% → 85%
- ROI achieved within 3 years

### 📂 Deliverables
- [Full Business Case](./Week2-Retail-Checkout/deliverables/)
- [Stakeholder Analysis Matrix](./Week2-Retail-Checkout/analysis/)
- [ROI Calculations Spreadsheet](./Week2-Retail-Checkout/analysis/)

---

## 📁 Week 3: Hospital Appointment Scheduling

### 🔴 The Problem
A metropolitan hospital was hemorrhaging money due to scheduling inefficiencies:

| Metric | Current State | Impact |
|--------|---------------|--------|
| Average wait for specialist | **21 days** | Patient dissatisfaction |
| No-show rate | **12%** | £6M revenue loss annually |
| Doctor utilization | **68%** (target: 85%) | £6.8M in idle capacity |
| **Total Annual Loss** | — | **£12.8 Million** |

### 🔍 My Analysis Approach

**1. Baseline Quantification**
I calculated the exact financial impact of current inefficiencies:

```
No-show Loss: 500,000 appointments × 12% × £100 = £6,000,000
Idle Capacity: 500,000 × 17% gap × £80 = £6,800,000
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Avoidable Loss: £12,800,000 per year
```

**2. Options Comparison**

| Metric | Option A (Software Upgrade) | Option B (AI Platform) | Option C (Self-Scheduling App) |
|--------|----------------------------|------------------------|-------------------------------|
| Implementation Cost | £300K | £1.5M | £800K |
| Wait Time | 21 → 18 days | 21 → 12 days | 21 → **10 days** |
| No-show Rate | 12% → 10% | 12% → 8% | 12% → **6%** |
| Doctor Utilization | 68% → 75% | 68% → 83% | 68% → **85%** |
| Net Annual Benefit | £3.75M | £7.8M | **£9.7M** |
| ROI | 1250% | 520% | **1212%** |
| Payback | ~1 month | ~2.3 months | **~1 month** |

**3. Requirements Engineering**
I defined functional and non-functional requirements using MoSCoW prioritization:

| Must Have | Should Have | Could Have | Won't Have (Now) |
|-----------|-------------|------------|------------------|
| Real-time booking | AI predictions | Chatbot | VR check-in |
| SMS/Email reminders | Analytics dashboard | Multi-language | Wearables integration |
| Calendar sync | Waitlist management | Feedback surveys | — |

**4. Leading Indicator Identification**
> **Doctor Utilization Rate** is the leading indicator of long-term success because it directly impacts revenue, reflects scheduling efficiency, and drives capacity optimization.

### ✅ Recommendation: Option C — Patient Self-Scheduling App

**Why Option C wins:**
- ✅ Best patient experience (21 → 10 day wait)
- ✅ Eliminates capacity waste (hits 85% target)
- ✅ Lowest no-shows (6%)
- ✅ Strong ROI with reasonable investment
- ✅ Aligns with digital healthcare trend

**Optional Hybrid Path:**
Start with Option A as quick win → Transition to Option C within 18 months

### 📂 Deliverables
- [Full Financial Analysis](./Week3-Healthcare-Scheduling/deliverables/)
- [Requirements Document](./Week3-Healthcare-Scheduling/analysis/)
- [Excel Financial Model](./Week3-Healthcare-Scheduling/analysis/)
- [MoSCoW Prioritization Table](./Week3-Healthcare-Scheduling/analysis/)

---

## 🛠️ BA Techniques Demonstrated

Throughout these projects, I applied core Business Analysis competencies:

### Requirements Gathering
- **Stakeholder Interviews** — Deep qualitative insights from doctors, managers, staff
- **Process Shadowing** — Observing actual workflows to find hidden inefficiencies
- **Surveys** — Quantifying user sentiment and adoption readiness
- **Document Analysis** — Reviewing existing system documentation

### Analysis Methods
- **Process Mapping** — AS-IS vs TO-BE state visualization
- **Gap Analysis** — Identifying performance shortfalls
- **Root Cause Analysis** — Finding the "why" behind symptoms
- **Cost-Benefit Analysis** — Quantifying financial impact

### Prioritization & Planning
- **MoSCoW** — Must/Should/Could/Won't prioritization
- **Stakeholder Mapping** — Interest vs Influence matrix
- **Roadmap Development** — Phased implementation planning
- **KPI Definition** — Measurable success criteria

### Communication
- **Executive Summaries** — Decision-ready recommendations
- **Visual Presentations** — Charts, matrices, diagrams
- **Technical Documentation** — Detailed requirements specifications

---

## 📈 Key Metrics Across All Projects

| Project | Problem Cost | Solution Benefit | ROI | Payback |
|---------|--------------|------------------|-----|---------|
| CRM Modernization | Unquantified (compliance risk) | 70% faster complaint resolution | — | 8-12 weeks |
| Retail Checkout | Lost sales + low satisfaction | £2.3M annual benefit | 115% | 11 months |
| Hospital Scheduling | £12.8M annual loss | £9.7M annual savings | 1212% | 1 month |

---

## 📫 Connect With Me

I'm actively seeking **Business Analyst roles** where I can apply structured thinking to complex problems.

- 📧 Email: rakesh.tiya@gmail.com
- 💼 LinkedIn: https://www.linkedin.com/in/rakesh-mohankumar-367915161
- 📍 Location: Exeter, United Kingdom

---

## 📝 Note on Methodology

All case studies were completed as part of the London Success Academy Business Analyst Internship program. While the scenarios are simulated, the analysis methods, financial models, and recommendations reflect real-world BA practices used in enterprise environments.

---

*"The goal of a Business Analyst is not to find the perfect solution—it's to find the right solution for the business, given its constraints, risks, and aspirations."*
