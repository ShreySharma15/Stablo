# Stablo — proposed product concept

**Design proposal, not implemented functionality.** This document preserves the
original hackathon concept, hypothetical persona, pricing assumptions and
proposed architecture. Any statement below describing monitoring, AI, coverage,
fraud decisions, OTP, notifications or payouts is a proposed future capability,
not a claim about the current repository. Monetary examples are illustrative,
not evidence of real coverage or transactions. See [current implementation](../README.md).

# Stablo
### AI-Powered Parametric Income Protection for India's Q-Commerce Delivery Workers  
**Guidewire DEVTrails 2026   University Hackathon**  
> *Persona: Zepto / Blinkit Q-Commerce Delivery Partner*

> **Stablo ensures that delivery workers never lose income due to external disruptions by automatically detecting events and instantly compensating them.**
![Registration Page](../image.png)
#
https://drive.google.com/file/d/1WRNbHd2y8qZ2EJuiZRFKQSMUxL4k2KwK/view?usp=sharing 
---

## Proposed system flow

Rider → Buys Weekly Plan  
↓  
AI Monitors Zone (Weather / AQI / Events)  
↓  
Trigger Detected  
↓  
Fraud Check (AI Score)  
↓  
Auto Claim Approval  
↓  
Instant UPI Payout  

---

## 1. Problem Statement

India's Q-commerce delivery partners riders working for platforms like Zepto and Blinkit   operate in a highly volatile income environment. Their earnings depend entirely on daily availability and order flow.

However, external disruptions such as heavy rainfall, extreme temperatures, poor air quality, or local shutdowns can instantly halt operations, resulting in zero income for that period.

Unlike salaried workers, they have no fixed income, no protection mechanism, and no fallback system. This creates financial instability for millions of gig workers.

**Stablo** solves this using a parametric, AI-driven system that automatically detects disruptions and compensates workers instantly without any manual claims.

---

## 2. User Persona - Ramesh Subramaniam

| Attribute | Detail |
|-----------|--------|
| Age | 27 |
| City | Chennai   Ambattur Zone |
| Platform | Zepto |
| Daily Earnings | ₹780 avg |
| Weekly Income | ₹4,200 |
| Monthly Income | ₹16,800 |
| Device | Low-end Android |
| Payments | UPI (GPay / PhonePe) |

### Hypothetical scenario

- Expected Income: ₹540  
- Actual Income: ₹0  

**Stablo Response:**
- Detects rainfall  
- Confirms inactivity  
- Runs fraud checks  
- Approves claim  
- Transfers ₹350 instantly  

---

## 3. ⚙️ Application Workflow

### Onboarding

- OTP login  
- Select platform & zone  
- Enter income  
- Add UPI  
- AI suggests premium  
- Activate plan  

---

### Lifecycle

- 7-day coverage  
- Continuous monitoring  
- Automatic payouts  
- WhatsApp alerts  

---

### Platform (PWA)

- No installation  
- Low data usage  
- Works on low-end phones  

---

## 4. Weekly Premium Model

| Tier | Premium | Daily Payout | Max Weekly |
|------|--------|-------------|-----------|
| Basic | ₹29 | ₹200 | ₹600 |
| Standard | ₹49 | ₹350 | ₹1750 |
| Premium | ₹79 | ₹500 | ₹3500 |

---

## 5. Risk-Based Pricing Model

### Core Idea
Users with higher disruption risk pay higher premiums to maintain system balance.

---

### Risk Factors

- Zone Risk  
- Weather Patterns  
- Work Consistency  
- Claim History  
- Platform Dependency  

---

### Risk Score Formula

Risk Score =  
(Zone Risk * 30%) +  
(Weather Risk * 25%) +  
(Activity Risk * 15%) +  
(Claim History * 20%) +  
(Platform Dependency * 10%)

---

### Premium Formula

Final Premium = Base Premium × (1 + Risk Multiplier)

---

### Example

| Risk Level | Premium |
|-----------|--------|
| Low | ₹30 |
| Medium | ₹50 |
| High | ₹80 |

---

### AI Role

- XGBoost model  
- Dynamic pricing  
- Continuous learning  

---

## 6. Parametric Triggers

| Trigger | Condition | Payout |
|--------|----------|--------|
| Rain | >35mm | Full |
| Heat | >42°C | 50% |
| AQI | >400 | Full |
| Bandh | Shutdown | Full |
| Downtime | No orders | Full |

---

## 7. Fraud Detection System

### Core Principle
No manual claims   everything is system-triggered.

---

### Multi-Layer Detection

1. Location Verification (GPS check)  
2. Activity Tracking (user activity)  
3. Platform Validation (order availability)  
4. External Data (weather, AQI APIs)  
5. Behavioral Analysis (pattern detection)  
6. Claim Limits (weekly caps)  
7. AI Detection (Isolation Forest)  

---

### Fraud Score

| Score | Action |
|------|-------|
| 0–30 | Safe |
| 30–70 | Monitor |
| 70+ | Reject |

---

### Decision Logic

If Trigger = TRUE  
AND Location = Valid  
AND Activity = Valid  
AND Fraud Score < Threshold  
→ Approve  
Else → Reject  

---

## 8. AI / ML

- XGBoost → Pricing  
- Isolation Forest → Fraud detection  
- Risk prediction  

---

## 9. Proposed tech stack (not the implemented stack)

Frontend:
- React  
- Tailwind  
- PWA  

Backend:
- FastAPI  
- PostgreSQL  
- Redis  

APIs:
- Weather  
- AQI  
- Razorpay  

---

## 10. Business Model

- Weekly premium pool  
- AI pricing  
- Reserve fund  
- Not all users claim  

---

## 11. Trust Factors

- No paperwork  
- Instant payouts  
- Transparent system  
- WhatsApp-based  

---

## 12. Edge Cases

- Multi-platform users → Estimated income  
- New users → Baseline  
- False triggers → Verified  
- High-risk users → Adjusted pricing  

---

## 13. Scope

- No health insurance  
- No accidents  
- No vehicle damage  

---

## Conclusion

Stablo is an AI-powered financial safety system that ensures gig workers maintain income stability despite external disruptions.

---

*Stablo   Built for the millions who keep cities running, rain or shine.*
