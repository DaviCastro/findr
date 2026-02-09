# Checkpoint 3: Solution Space

**Team:** Rama, Davidson, Srinath
**Program:** Masters in Digital Product Management | Barcelona Technology School
**Date:** February 2026

---

## Step 1: Solution Brainstorming & Ideation

Using our **Opportunity Areas** from Checkpoint 2, we brainstormed solutions that bridge the gap between student hunger and vendor surplus.

### Ideation Focus
> "How do we make 'invisible' walk-in deals visible in real-time?"

### The Four Gaps We're Solving

| Gap | From Checkpoint 2 | Solution Direction |
|-----|-------------------|-------------------|
| **Discovery Gap** | Students lack real-time info on nearby options | Live-Deal Feed |
| **Notification Gap** | No timely alerts for deals/discounts | Push notifications + urgency timers |
| **Trust Gap** | Students want hygiene/quality transparency | Student-Verified system |
| **Surplus Gap** | Vendors lack tools to monetize unsold food | "Waste-Not" Button |

### Concepts Generated

1. **A live map of campus "Flash Sales"** - Real-time, location-based deal discovery
2. **"Waste-Not" Button** - One-tap surplus deal posting for vendors (similar to Too Good To Go, but for Indian campuses)
3. **Walk-Distance Filter** - UI that prioritizes "Minutes to Walk" over "Delivery Time"
4. **Student-Verified Tags** - Peers post photos of actual food to earn points and build trust
5. **Vendor Analytics Dashboard** - Simple tool to see revenue recovered from would-be waste
6. **AI-driven demand forecasting** - Help vendors predict how many items to prep (Future/V2)
7. **Subscription model for "Surplus Bags"** - Daily surplus pickup (Future/V2)

---

## Step 2: Top 5 Solution Proposals (Prioritized)

From the brainstorming, these are our high-impact solutions for MVP:

### Priority Matrix: Impact vs Effort

```
                         IMPACT
                    High │ Live-Deal  │ Student-   │
                         │ Feed       │ Verified   │
                         │ Waste-Not  │            │
                    ─────┼────────────┼────────────┤
                    Med  │ Walk-Dist  │ Analytics  │
                         │ Filter     │ Dashboard  │
                    ─────┼────────────┼────────────┤
                    Low  │            │ AI Forecast│
                         │            │ Subscription
                         └────────────┴────────────┘
                              Low         High
                                   EFFORT
```

### Solution 1: The "Live-Deal Feed" (P0 - MVP Core)

**What:** A real-time, location-based feed where vendors like Rajesh can push notifications.

**Example:** *"10 Biryanis left - 50% off for the next 30 mins"*

**How it solves the gap:**
- **Discovery Gap** → Students see all nearby deals instantly
- **Notification Gap** → Push alerts when new deals appear

**Key Features:**
- Map view with colored pins (green = flash deal, orange = surplus)
- List view with countdown timers
- Distance in "minutes to walk" not kilometers
- Real-time updates via WebSocket

**Connection to Checkpoint 2:**
- Addresses Sofia's pain: *"I wish I could see all deals in one place"*
- Solves the "Information Lag" causing her to miss discounts

---

### Solution 2: The "Waste-Not" Button (P0 - MVP Core)

**What:** A dedicated section and one-tap feature for end-of-day perishable items at deep discounts.

**How it solves the gap:**
- **Surplus Gap** → Vendors can instantly monetize excess inventory
- Specifically targets the "Closing" frustration in Rajesh's journey map

**Key Features:**
- One-tap deal creation with pre-filled templates
- Pre-set discount tiers: 40%, 50%, 60%
- "Ending Soon" badge with countdown
- Instant push notification to nearby students
- Anti-waste messaging for social impact

**Connection to Checkpoint 2:**
- Addresses Rajesh's pain: *"My kitchen is throwing away money every night"*
- Solves the "End of Day" moment where emotion curve hits lowest

---

### Solution 3: Digital "Chalkboard" & Walk-Distance Filter (P0 - MVP Core)

**What:** A UI that prioritizes food based on **"Minutes to Walk"** rather than "Delivery Time."

**How it solves the gap:**
- Solves Sofia's "Short Break" constraint
- 52% of surveyed students are willing to walk 10 minutes

**Key Features:**
- Filter options: 5 min, 10 min, 15 min walk
- Walking time displayed prominently on every deal card
- One-tap directions to establishment
- "Open Now" filter integration

**Connection to Checkpoint 2:**
- Sofia's journey shows "short breaks between lectures"
- No existing platform prioritizes walk-in discovery

---

### Solution 4: Student-Verified Tag System (P0 - MVP Core) ⭐ NEW

**What:** A peer verification system where students post photos of actual food to earn points and build trust.

**How it solves the gap:**
- **Trust Gap** → Students can see real photos before visiting
- Creates organic, authentic content
- Drives engagement through gamification

**Key Features:**
- Photo upload after claiming deal
- Points/badges for frequent verifiers
- "Student Verified" badge on establishments
- Recent photos displayed on deal details
- Hygiene/quality indicators from peer reviews

**Connection to Checkpoint 2:**
- Addresses Trust Gap: *"Students want hygiene/quality transparency"*
- Sofia thinks: *"Is it worth walking 10 minutes?"* - verified photos answer this

**Why this is essential:**
- The Trust Gap was identified in Checkpoint 2 but had no solution
- Creates community engagement and authentic content
- Low implementation effort, high impact on conversion

---

### Solution 5: Vendor Analytics Dashboard (P1 - MVP Lite)

**What:** A simple tool for Rajesh to see revenue recovered from items that would have been thrown away.

**How it solves the gap:**
- Helps vendors see clear ROI
- Moves Rajesh away from "Guesswork" prep over time

**MVP Features (Keep Simple for Rajesh - age 48, not tech-savvy):**
- **₹ Revenue Recovered** - Clear money figure (hero metric)
- **Deals Posted vs Claimed** - Simple conversion rate
- **Total Claims This Week** - Activity indicator

**V2 Features (Post-MVP):**
- Peak Demand Heatmap
- Optimal posting time suggestions
- Comparative analysis

**Connection to Checkpoint 2:**
- Rajesh thinks: *"Why did I cook so much today?"*
- Dashboard provides data to replace guesswork

---

## Step 3: Define Key Metrics (North Star & Supporting)

### North Star Metric (Single, Unified)

> **"Deals Successfully Claimed per Week"**

**Why this metric?**
- Captures value for **both personas** in a single action
- Every successful claim = Student saved money + Vendor recovered revenue
- Easy to measure and track
- Directly tied to core value proposition

**Note:** We considered having two North Stars (Food Waste Reduced + Student Savings), but a North Star should be **singular** to maintain focus. "Deals Claimed" encompasses both outcomes.

### Supporting Metrics Framework

```
┌─────────────────────────────────────────────────────────────────┐
│                    METRICS HIERARCHY                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                   ┌─────────────────────┐                       │
│                   │    NORTH STAR       │                       │
│                   │  Deals Claimed /    │                       │
│                   │      Week           │                       │
│                   └──────────┬──────────┘                       │
│                              │                                  │
│           ┌──────────────────┼──────────────────┐              │
│           ▼                  ▼                  ▼              │
│   ┌───────────────┐ ┌───────────────┐ ┌───────────────┐        │
│   │  ACQUISITION  │ │  ENGAGEMENT   │ │   RETENTION   │        │
│   └───────────────┘ └───────────────┘ └───────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Detailed Supporting Metrics

#### Acquisition Metrics (Are we growing?)

| Metric | Definition | Target | Why It Matters |
|--------|------------|--------|----------------|
| **Students Registered** | Total verified accounts | 300-500 | Market penetration |
| **Establishments Active** | Posted 1+ deal this month | 20-30 | Supply side health |
| **Time to First Deal Posted** | Vendor activation speed | < 48 hours | Vendor onboarding success |
| **Verification Rate** | % signups completing verification | > 70% | Funnel efficiency |

#### Engagement Metrics (Are they using it?)

| Metric | Definition | Target | Why It Matters |
|--------|------------|--------|----------------|
| **Claim Rate** | % of deal views → claims | > 15% | Conversion efficiency |
| **Time to Claim** | How fast deals get claimed | < 2 hours | Urgency working |
| **DAU/MAU** | Daily/Monthly active ratio | > 30% | Stickiness |
| **Verification Submissions** | Student photos posted/week | > 50 | Trust system health |

#### Retention Metrics (Are they coming back?)

| Metric | Definition | Target | Why It Matters |
|--------|------------|--------|----------------|
| **D7 Retention** | % returning after 7 days | > 40% | Early habit formation |
| **D30 Retention** | % returning after 30 days | > 25% | Long-term value |
| **Repeat Claim Rate** | Users with 2+ claims in 7 days | > 30% | Core user behavior |
| **Vendor Posting Frequency** | Vendors posting 3+ deals/week | > 60% | Supply consistency |

#### Business & Impact Metrics (Are we creating value?)

| Metric | Definition | Target | Why It Matters |
|--------|------------|--------|----------------|
| **Student Savings (₹)** | Total discounts claimed | Track growth | Value to students |
| **Revenue Recovered (₹)** | Vendor revenue from surplus | Track growth | Value to vendors |
| **Food Waste Diverted (kg)** | Estimated food saved | Track growth | Social impact |
| **NPS - Students** | Net Promoter Score | > 40 | Satisfaction |
| **NPS - Vendors** | Net Promoter Score | > 50 | Satisfaction |

#### Note on "Incremental Footfall"

Originally we considered tracking "customers who came because of the app vs regular walk-ins" for Rajesh. However, this is **difficult to measure accurately** in practice.

**Solution:** Use the claim verification code as a proxy. Every validated claim = incremental footfall driven by Findr.

---

## Step 4: Dashboard Design Concept

Our dashboard provides a clear story of campus food health for different stakeholders.

### 4.1 For the Team/Investors: "Campus Pulse Dashboard"

```
┌─────────────────────────────────────────────────────────────────┐
│                    FINDR CAMPUS PULSE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────┐  ┌─────────────────────────────┐ │
│   │      PULSE MAP          │  │     KEY STATS               │ │
│   │                         │  │                             │ │
│   │    [Live map with       │  │  🎯 Deals Claimed: 847      │ │
│   │     colored dots        │  │     ↑ 23% vs last week      │ │
│   │     showing active      │  │                             │ │
│   │     deals across        │  │  👥 Active Students: 423    │ │
│   │     campus]             │  │  🏪 Active Vendors: 28      │ │
│   │                         │  │  💰 Total Saved: ₹42,350    │ │
│   │   🟢 Flash Deal         │  │                             │ │
│   │   🟠 Surplus/Waste-Not  │  │                             │ │
│   └─────────────────────────┘  └─────────────────────────────┘ │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              WASTE DIVERTED TREND                        │  │
│   │                                                         │  │
│   │   kg                                                    │  │
│   │   150 ┤                                    ╭────        │  │
│   │   100 ┤                          ╭────────╯             │  │
│   │    50 ┤            ╭────────────╯                       │  │
│   │     0 ┼────────────┴─────────────────────────────────   │  │
│   │        Week 1    Week 2    Week 3    Week 4             │  │
│   │                                                         │  │
│   │   Total Food Saved: 487 kg this month 🌱                │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 For the Vendor (Rajesh): Simple & Actionable

**Design Principles:**
- Rajesh is 48 years old, not tech-savvy
- He needs to see **clear value in ₹**
- One prominent action button

```
┌─────────────────────────────────────────────────────────────────┐
│                    RAJESH'S DASHBOARD                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                                                         │  │
│   │         💰 REVENUE RECOVERED THIS WEEK                  │  │
│   │                                                         │  │
│   │                    ₹ 4,250                              │  │
│   │                                                         │  │
│   │         "Money you would have lost to waste"            │  │
│   │                  ↑ ₹850 vs last week                    │  │
│   │                                                         │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   ┌───────────────────────┐  ┌───────────────────────────┐     │
│   │  Deals Posted: 12     │  │  Deals Claimed: 9         │     │
│   │                       │  │                           │     │
│   │  Conversion: 75% ✓    │  │  Best: "Biryani 50% off"  │     │
│   └───────────────────────┘  └───────────────────────────┘     │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                                                         │  │
│   │        🔴  POST WASTE-NOT DEAL NOW                      │  │
│   │                                                         │  │
│   │            [ Big, prominent button ]                    │  │
│   │                                                         │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   Quick Actions:                                                │
│   [ Duplicate Last Deal ]  [ View Active Deals ]               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Step 5: Risk Assessment

Before presenting, we must acknowledge key risks:

### Top 3 Risks for Checkpoint 3

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Low Establishment Adoption** - Can't onboard enough vendors like Rajesh | High | High | Early-adopter program; manual assisted onboarding; start with establishments team knows personally |
| **Low Student Adoption** - Sofia doesn't see enough value vs. existing options | High | High | Launch with compelling deals (40%+ discounts); ambassador program; word-of-mouth focus |
| **Trust in New Establishments** - Students hesitant to try unknown places | Medium | High | Student-Verified system addresses this directly; prioritize verified establishments in feed |

---

## Step 6: Iteration Plan - Testing with Sofia and Rajesh

### How We Will Validate These Solutions

#### With Sofia (Students):

| What to Test | Method | Success Criteria |
|--------------|--------|------------------|
| Live-Deal Feed usability | Prototype testing with 10 students | 80% can find and claim a deal in < 2 mins |
| Walk-Distance Filter relevance | Survey + A/B test | Filter used by > 40% of users |
| Student-Verified trust impact | Interview after usage | "Photos helped me decide" in > 60% cases |
| Notification preferences | Survey | Optimal frequency identified |

#### With Rajesh (Vendors):

| What to Test | Method | Success Criteria |
|--------------|--------|------------------|
| Waste-Not Button ease of use | Observation + interview | Deal posted in < 60 seconds |
| Dashboard clarity | Usability test | Rajesh can read "Revenue Recovered" without help |
| Deal creation templates | A/B test | Template vs. blank - measure completion rate |
| ROI perception | Post-pilot interview | "I saved money" verbatim feedback |

### Iteration Timeline

```
Week 1-2: Build clickable prototype
    ↓
Week 3: Test with 5 Sofias, 3 Rajeshs
    ↓
Week 4: Iterate based on feedback
    ↓
Week 5-6: Build MVP
    ↓
Week 7: Soft launch with 50 users
    ↓
Week 8+: Measure, learn, iterate
```

---

## Step 7: Presentation Flow (20 minutes)

| Section | Time | Content |
|---------|------|---------|
| **Recap** | 2 min | Briefly show Sofia and Rajesh's friction points from Checkpoint 2; The 4 Gaps |
| **The Pivot** | 3 min | Ideation process; Impact vs Effort matrix; Why we chose these 5 solutions |
| **The Feature Set** | 6 min | Demo the 5 priority solutions with mockups/wireframes |
| **The Math** | 5 min | North Star metric; Supporting metrics framework; Dashboard designs |
| **Risks** | 2 min | Top 3 risks and mitigations |
| **Iteration** | 2 min | How we will test with Sofia and Rajesh next; Timeline |

---

## Summary: Solution Space

### What We're Building

| Solution | Gap Solved | User Impact |
|----------|------------|-------------|
| **Live-Deal Feed** | Discovery + Notification | Sofia finds deals instantly |
| **Waste-Not Button** | Surplus | Rajesh recovers revenue from waste |
| **Walk-Distance Filter** | Discovery | Sofia finds food during short breaks |
| **Student-Verified Tags** | Trust | Sofia trusts new establishments |
| **Vendor Dashboard** | Surplus | Rajesh sees clear ROI |

### One North Star

> **Deals Successfully Claimed per Week**

### Core Value Exchange

```
Sofia saves ₹₹₹  ←──────────────→  Rajesh recovers ₹₹₹
                    FINDR
             (Zero Commission)
```

---

## Appendix: Changes from Original Checkpoint 3 Draft

| Original | Updated | Reason |
|----------|---------|--------|
| Two North Star metrics | Single unified metric | North Star must be singular for focus |
| Trust Gap not addressed | Student-Verified Tags added | Gap identified in CP2 but had no solution |
| Complex Analytics Dashboard | Simplified for Rajesh | User is 48, not tech-savvy |
| "Incremental Footfall" metric | Claim verification as proxy | Original metric unmeasurable |
| No risk section | Added Top 3 Risks | Essential for credibility |
| No prioritization matrix | Added Impact vs Effort | Justifies solution selection |

---

**Team:** Rama, Davidson, Srinath
**Masters in Digital Product Management | Barcelona Technology School**
