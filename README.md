# Stabilo 🛡️
### AI-Powered Parametric Income Protection for India's Q-Commerce Delivery Workers
**Guidewire DEVTrails 2026 — University Hackathon**
> *Persona: Zepto / Blinkit Q-Commerce Delivery Partner*

> **Stabilo ensures that delivery workers never lose income due to external disruptions by automatically detecting events and instantly compensating them.**

---

## System Flow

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

India's Q-commerce delivery partners — riders who fulfil ultra-fast grocery deliveries for platforms like Zepto and Blinkit — face extreme income instability. Their earnings are directly tied to real-time operations, which are highly sensitive to external conditions.

A single disruption event such as heavy rainfall, extreme heat, poor air quality, or local shutdowns can instantly halt deliveries, leading to complete income loss for that period. Unlike salaried employees, these workers have no financial fallback or protection mechanism.

**Stabilo** is designed to solve this problem through an AI-driven parametric protection system. Instead of requiring users to file claims, the system automatically detects verified disruption events, evaluates risk and fraud signals, and instantly compensates affected workers.

---

## 2. User Persona — Ramesh Subramaniam

| Attribute | Detail |
|-----------|--------|
| Age | 27 years old |
| City & Zone | Chennai — Ambattur dark store zone |
| Platform | Zepto delivery partner (3 years) |
| Living situation | 1-room rental, wife + 4-year-old daughter |
| Daily earnings (avg) | ₹780/day \| Good day: ₹1,050 |
| Weekly take-home | ₹4,200 |
| Monthly income | ₹16,800 |
| Monthly surplus | ~₹2,100 |
| Device | Android (Redmi 9), low-data plan |
| Payments | UPI (GPay / PhonePe) |
| Language | Tamil + Hindi |

### Real-World Scenario: “The Rainy Thursday”

On a typical Thursday, Chennai experiences heavy rainfall (>50mm). Delivery operations in Ramesh’s zone are paused.

- Expected earnings: ₹540  
- Actual earnings: ₹0  

**Stabilo Response:**
- Detects rainfall using weather APIs  
- Confirms inactivity via system signals  
- Runs fraud detection checks  
- Automatically approves claim  
- Transfers ₹350 instantly to UPI  

---

## 3. Application Workflow

### 3.1 Onboarding Flow (Under 90 seconds)

1. User opens Stabilo via WhatsApp or PWA  
2. Logs in using OTP  
3. Selects delivery platform and zone  
4. Enters approximate weekly income range  
5. Provides UPI ID for payouts  
6. AI calculates personalized premium  
7. User selects a plan  
8. Payment completed → Policy activated  

---

### 3.2 Active Policy Lifecycle

- Coverage valid for 7 days  
- AI continuously monitors risk factors  
- No manual claim process  
- Automatic trigger-based payout  
- Instant notification via WhatsApp  
- Weekly renewal option  

---

### 3.3 Platform Choice — Progressive Web App (PWA)

- No app installation required  
- Optimized for low-end Android devices  
- Low data usage  
- WhatsApp-first experience  
- Seamless UPI integration  

---

## 4. Weekly Premium Model

### Coverage Tiers

| Tier | Weekly Premium | Daily Payout | Max Days Covered | Max Weekly Payout |
|------|---------------|--------------|------------------|-------------------|
| Basic | ₹29 | ₹200 | 3 | ₹600 |
| Standard | ₹49 | ₹350 | 5 | ₹1,750 |
| Premium | ₹79 | ₹500 | 7 | ₹3,500 |

---

### Dynamic Pricing Factors

Premiums are dynamically adjusted using AI based on:

- Geographic risk (zone-based)  
- Seasonal weather patterns  
- Historical disruption frequency  
- User activity and reliability  
- Claim history  

---

### Parametric Triggers

| Trigger Type | Condition | Payout Logic |
|-------------|----------|--------------|
| Rainfall | >35mm | Full payout |
| Extreme Heat | >42°C | 50% payout |
| Air Quality | AQI > 400 | Full payout |
| Local Bandh | Verified shutdown | Full payout |
| Platform Downtime | No order flow | Full payout |

---

## 5. AI / ML Integration

### 5.1 Fraud Detection System

The system prevents misuse through:

- GPS location validation  
- Delivery activity tracking  
- Zone-based claim pattern analysis  
- Enrollment timing checks  
- Claim frequency monitoring  
- External data verification (weather, AQI)  

> **Important:** No user-initiated claims are allowed — all claims are system-triggered.

Model used: Isolation Forest (Anomaly Detection)

---

### 5.2 Risk Prediction Engine

AI predicts disruption probability using:

- Weather forecasts  
- Geographic patterns  
- Historical disruption data  
- Time-based patterns  

Output: Risk Score → Used for pricing & trigger sensitivity  

---

### 5.3 Premium Optimization Engine

- Model: XGBoost  
- Adjusts premium dynamically  
- Ensures affordability + sustainability  

---

## 6. Tech Stack

Frontend:
- React.js  
- Tailwind CSS  
- Progressive Web App (PWA)  

Backend:
- FastAPI  
- PostgreSQL  
- Redis  

AI/ML:
- XGBoost  
- Isolation Forest  

Integrations:
- Weather APIs  
- AQI APIs  
- Razorpay (test mode)  

---

## 7. Development Plan

| Phase | Focus Area |
|------|-----------|
| Phase 1 | Problem understanding & design |
| Phase 2 | Core system development |
| Phase 3 | Scaling & optimization |

---

## 8. Business Viability

- Weekly subscription model  
- Controlled payout mechanism  
- AI-based pricing  
- High scalability across cities  
- Designed for long-term sustainability  

---

## 9. Funding Model

Stabilo operates on a pooled premium system:

- All users contribute weekly premiums into a shared pool  
- Only affected users receive payouts  
- AI adjusts pricing based on risk levels  
- A reserve fund is maintained for high-disruption periods  
- Reinsurance strategies can be used for extreme scenarios  

This ensures financial balance and long-term viability.

---

## 10. User Trust & Adoption

Stabilo is designed for maximum accessibility and trust:

- No paperwork or claim filing  
- Instant payouts within minutes  
- Transparent pricing and coverage  
- Works via WhatsApp (no learning curve)  
- Optimized for low-end devices  
- Fully automated and reliable  

---

## 11. Edge Case Handling

- Multi-platform users → Estimated income modeling  
- New users → Assigned conservative baseline  
- False triggers → Verified using multiple data sources  
- High-risk users → Adjusted pricing or limited coverage  

---

## 12. Scope Exclusions

- Health insurance  
- Accident coverage  
- Vehicle damage  
- Voluntary absence from work  

---

## Tagline

**“Your earnings, protected — no matter the weather.”**

---

## Conclusion

**Stabilo** is not just an insurance system — it is a financial safety layer for gig workers. By combining AI, automation, and parametric triggers, it ensures that delivery partners are never left without income during unforeseen disruptions.

---

*Stabilo — Built for the millions who keep cities running, rain or shine.*
