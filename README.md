# 🛡️ GigShield — AI-Powered Parametric Income Insurance for India's Gig Workers

> **Guidewire DEVTrails 2026 · University Hackathon · Phase 1 Submission**
> **Team: RiskResolvers**

---

## 📌 Table of Contents

1. [Problem Statement & Persona](#1-problem-statement--persona)
2. [Persona-Based Scenarios & Workflow](#2-persona-based-scenarios--workflow)
3. [Weekly Premium Model & Parametric Triggers](#3-weekly-premium-model--parametric-triggers)
4. [AI/ML Integration Plan](#4-aiml-integration-plan)
5. [Adversarial Defense & Anti-Spoofing Strategy](#5-adversarial-defense--anti-spoofing-strategy)
6. [Tech Stack & Development Plan](#6-tech-stack--development-plan)
7. [Platform Choice Justification](#7-platform-choice-justification)
8. [Phase 1 Video](#8-phase-1-video)

---

## 1. Problem Statement & Persona

### The Problem

India's 15 million+ platform-based delivery workers (Zomato, Swiggy, Zepto, Amazon Flex, Blinkit, Dunzo) are the invisible backbone of the digital economy. External disruptions — extreme weather, AQI spikes, floods, curfews, and local strikes — can wipe out **20–30% of their monthly income** in a single week. These workers have no safety net.

When a cyclone shuts Chennai for two days, a Zomato rider loses ₹1,200–₹1,800. There is no claim to file. No insurance responds. No one pays.

**GigShield exists to fix that.**

### Our Chosen Persona

> **Food delivery partners on Zomato and Swiggy operating in Tier-1 Indian cities (Chennai, Mumbai, Hyderabad, Bengaluru, Delhi NCR)**

**Why food delivery workers?**

- Most exposed to outdoor weather — every delivery is weather-dependent
- Highest density of gig workers on a single platform — scalable pool
- Earn on a per-delivery basis — income directly tied to hours worked outdoors
- Weekly earnings cycle matches our weekly premium model perfectly
- Well-documented delivery data makes AI risk modeling feasible

**Excluded coverage (as per golden rules):**

- ❌ Health / medical insurance
- ❌ Vehicle repair or damage
- ❌ Accident or personal liability
- ✅ ONLY: Lost income from verified external parametric disruptions

---

## 2. Persona-Based Scenarios & Workflow

### Scenario A — Genuine Claim: The Chennai Flood Week

**Ravi**, a Zomato delivery partner in Adyar, Chennai, wakes up on a Tuesday to knee-deep water on his street. IMD declares a red alert. Rainfall crosses 65mm in 3 hours.

**What happens in GigShield:**
1. Weather monitoring detects rainfall exceeding the 50mm/3hr parametric trigger for Ravi's registered pincode zone.
2. The system cross-validates: IMD API + OpenWeather both confirm. Multi-source consensus achieved.
3. Ravi's app shows: "Disruption detected in your zone — heavy rain. Payout processing."
4. No action required from Ravi. ₹800 (pro-rated daily rate) is queued for UPI transfer.
5. Transfer completes in under 20 minutes.

### Scenario B — Normal Day: No Trigger

**Priya**, a Swiggy partner in Banjara Hills, Hyderabad, has a normal Tuesday. Light drizzle (12mm — below threshold). AQI at 145 — below threshold. No trigger fires. Her premium of ₹59 was deducted Monday 6AM via UPI autopay.

### Scenario C — AQI Disruption: Delhi Winter

**Arjun**, an Amazon Flex partner in Dwarka, Delhi. AQI in his zone hits 380 — severe. CPCB API reports AQI > 300 sustained for 4 hours. GigShield triggers AQI parametric payout. ₹600 transferred to his UPI.

### Application Workflow

---

## 3. Weekly Premium Model & Parametric Triggers

### Why Weekly?

Gig workers are paid weekly by platforms. Weekly deductions of ₹29–₹99 match cash flow and mirror how workers think about their earnings. **Deduction happens every Monday 6:00 AM via UPI autopay.**

### Premium Tiers

| Plan | Weekly Premium | Max Weekly Payout | Triggers Covered |
|------|---------------|-------------------|-----------------|
| Basic Shield | ₹29 | ₹1,500 | Heavy rain > 30mm |
| Standard Shield | ₹59 | ₹3,000 | Rain + AQI + Heat + Flood |
| Premium Shield | ₹99 | ₹6,000 | All triggers + GPS Fraud Shield + Priority |

### Parametric Triggers

| Trigger | Threshold | Data Source |
|---------|-----------|-------------|
| Heavy Rain | > 30mm in 3 hours | IMD + OpenWeather |
| Flood Zone | Road water level > 0.5m | State disaster APIs / mock |
| Extreme Heat | Sustained > 44°C | OpenWeather |
| AQI / Pollution | AQI > 200 for 4+ hours | CPCB API |
| Curfew / Strike | Official govt. notification | Mock government alert feed |
| Platform Outage | Delivery app down > 2 hours | Mock platform status API |

**Payout is pro-rated:** Full day trigger = 100% daily rate. Half day = 50%. Maximum 7 days/week.

### How AI Adjusts Premium

- Zone risk score — historical disruption frequency in worker's pincode
- Claim history — clean record = up to 15% discount
- Season — monsoon months attract 10–20% uplift for rain triggers
- Platform activity hours — validates active delivery status

---

## 4. AI/ML Integration Plan

### Module 1 — Dynamic Premium Calculator
**Model:** XGBoost Regression

**Features:** Zone historical disruption frequency (24 months), current season, worker claim history, platform-reported active hours, zone flood risk proxy.

**Output:** Personalised weekly premium ₹29–₹99.

### Module 2 — Disruption Verification Engine
**Approach:** Multi-source consensus model — minimum 2 of 3 independent APIs must confirm before payout initiates.

1. IMD / OpenWeather API (primary weather)
2. CPCB (AQI)
3. Crowdsourced signal — if 60%+ of workers in a pincode go offline simultaneously, it confirms real disruption

### Module 3 — Fraud Detection
**Model:** Isolation Forest + Rule-Based Anomaly Flagging

Detects: GPS spoofing, coordinated fraud rings, claim pattern anomalies, device fingerprint mismatches. *(Expanded in Section 5)*

### Module 4 — Predictive Risk Alerts
**Model:** Time-series forecasting (Prophet)

Uses 5-day weather forecasts to pre-notify workers of likely disruption events and proactively offer plan upgrades before a cyclone week.

---

## 5. Adversarial Defense & Anti-Spoofing Strategy

> **This section was added in response to the DEVTrails Market Crash Scenario (March 20, 2026) — a simulated attack where a 500-member syndicate used GPS spoofing via Telegram-coordinated groups to drain a competitor platform's liquidity pool.**

### 5.1 The Differentiation — Real Worker vs. GPS Spoofer

A genuine gig worker caught in a disruption behaves very differently from a bad actor spoofing a weather zone from home. Our AI defense exploits this behavioral difference across five signals:

**Signal 1 — Device Motion Sensor Consistency**
A spoofed GPS location is static or moves unrealistically. A genuine delivery partner shows organic movement (stops at red lights, variable speeds). We analyse accelerometer + gyroscope data to detect "dead GPS" — a location claiming to be in a flood zone but showing zero device motion for 45+ minutes.

**Signal 2 — Platform Activity Cross-Reference**
If a worker is "stranded in a flood zone," their Zomato/Swiggy status should be OFFLINE. A bad actor at home may still be online accepting orders — an immediate contradiction that auto-flags the claim.

**Signal 3 — Network Tower Triangulation (Cell Tower ID)**
GPS can be faked by an app. The mobile network's cell tower ID cannot be spoofed at the application layer. If GPS says "Velachery, Chennai" but the SIM pings a tower in "Ambattur, Chennai" (14km away), that discrepancy is a hard flag.

**Signal 4 — Zone-Level Peer Density Analysis**
In a genuine disruption, claims spike organically across an entire zone. In a coordinated fraud ring, claims spike sharply from a specific subset — 500 users all triggering within 8 minutes while the broader zone shows normal activity. Our Isolation Forest detects this "spike cluster" as a fraud ring signature.

**Signal 5 — Historical Behavioral Baseline**
Every worker builds a behavioral fingerprint: typical delivery hours, usual zones, average daily trips. A worker who has never delivered in South Chennai suddenly claiming a Velachery flood payout triggers an anomaly score. New accounts (< 14 days old) get mandatory 48-hour manual review on first claim.

---

### 5.2 The Data — Beyond Basic GPS

| Data Point | Source | What It Detects |
|------------|--------|----------------|
| GPS coordinates | Device | Primary location claim |
| Accelerometer + gyroscope | Device sensors | Real physical movement vs. static spoofing |
| Cell tower zone ID | Network (anonymised) | Cross-validates GPS with network location |
| Platform online/offline status | Mock delivery platform API | Contradicts "stranded" claim if still accepting orders |
| Claim timestamp vs. trigger time | Internal | Detects pre-scheduled bot submissions |
| Simultaneous claims in zone | GigShield aggregate | Detects coordinated fraud ring spike |
| Worker's zone history (90 days) | GigShield profile | Detects out-of-pattern zone claims |
| Account age + claim history | GigShield database | Flags new accounts with immediate high claims |
| Device fingerprint hash | App layer | Detects one device submitting multiple worker IDs |
| Platform trip count on claim day | Mock platform API | Real disruption = zero trips; spoofer = trips continuing |

---

### 5.3 The UX Balance — Flagged Claims Without Penalizing Honest Workers

A genuine worker in a severe flood may have GPS signal loss, no cell service, and a dead battery — making their data look "anomalous" due to the very disruption we are insuring. Our system must not punish this.

**Three-Tier Response Framework:**

**Tier 1 — Auto-Approved (Green)**
Worker passes 4 of 5 signals. Payout initiates within 20 minutes. No action required.

**Tier 2 — Soft Hold (Amber) — Benefit of Doubt Protocol**
Worker passes 2–3 of 5 signals. Likely genuine worker with network degradation.

- Payout is NOT denied — held for 4 hours.
- Worker receives WhatsApp: *"We detected your zone is affected. Your claim is being verified. If you were working in [zone], reply YES."*
- One tap confirmation + delayed sensor data (syncs when connectivity returns) resolves the hold.
- If no response in 4 hours and weather data still confirms disruption, payout auto-releases.

**Why 4 hours?** In a genuine flood, connectivity returns within 2–3 hours. A fraud bot is unlikely to have a 4-hour delayed human response mechanism set up.

**Tier 3 — Fraud Hold (Red) — Investigation**
Worker fails 4 of 5 signals (e.g., GPS in flood zone + cell tower 14km away + platform still active + account < 10 days old + device matches 3 flagged accounts).

- Claim held pending manual review (24 hours).
- Worker notified: *"Your claim requires additional verification. Our team will reach out within 24 hours."*
- If genuine after review: payout released + ₹50 goodwill credit.
- If fraudulent: account suspended, claim denied, reported to platform partner.

**Key Design Principle:** We never tell a worker they are suspected of fraud. We communicate only that "additional verification is needed." This protects honest workers from false accusation while pausing fraudulent payouts.

---

## 6. Tech Stack & Development Plan

### Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js + Tailwind CSS |
| Backend | Node.js + Express.js |
| Database | PostgreSQL + Redis |
| AI / ML | Python FastAPI — XGBoost, Isolation Forest, Prophet |
| Weather APIs | OpenWeatherMap + IMD mock + CPCB AQI |
| Payments | Razorpay test mode / UPI sandbox |
| GPS & Sensors | Browser Geolocation API + Device Motion API |
| Hosting | Vercel (frontend) + Railway (backend) |
| Version Control | GitHub |

### 6-Week Development Plan

| Phase | Weeks | Deliverables |
|-------|-------|-------------|
| Phase 1 — Foundation | Week 1–2 | README, persona research, system design, Figma UI, GitHub setup |
| Phase 2 — Core Build | Week 3–4 | Registration, dashboard, premium calculator, parametric triggers, claims flow |
| Phase 3 — Scale & Defend | Week 5–6 | Fraud detection, UPI mock payout, analytics dashboard, anti-spoofing module, 5-min demo |

---

## 7. Platform Choice Justification

**We chose Web (responsive) over native mobile for Phase 1 because:**

1. **Demo-ability** — Judges can view on any device without installing an APK
2. **Development speed** — React allows faster iteration across all screen sizes
3. **Sensor access** — Browser APIs access GPS and accelerometer without native SDK
4. **API integration** — REST APIs integrate cleanly with our Node.js backend

In production, a React Native migration would follow for lower-level device sensor access needed by the anti-spoofing module.

---

## 8. Phase 1 Video

> 📹 **[2-Minute Strategy Video — Link to be added]**

The video covers: chosen persona, parametric trigger model, weekly premium logic, system architecture, and adversarial defense strategy summary.

---

## 👥 Team — RiskResolvers

| Name | Role |
|------|------|
| Thirsyanth | Full Stack Development |
| [Visanth] | AI / ML Module |
| [Gowtham] | UI/UX Design |
| [Ram] | Research & Documentation |

---

## 📁 Repository Structure
---

> *GigShield — Because India's delivery heroes deserve a safety net as smart as they are.*

**Submission Deadline: March 20, 2026 — End of Day**
**Phase 1 — Ideation & Foundation | Guidewire DEVTrails 2026**
