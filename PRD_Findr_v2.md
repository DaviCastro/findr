# PRD - Findr: Real-Time Discovery for Affordable Student Dining

**Version:** 2.0
**Date:** February 9, 2026
**Authors:** Rama, Davidson, Srinath
**Program:** Masters in Digital Product Management | Barcelona Technology School
**Status:** Draft for Validation

---

## 1. Executive Summary

### 1.1 Product Vision

**Findr** is a web-first platform (PWA) exclusively for university students that connects, in real-time, flash deals from local establishments with students seeking affordable food and experiences. The platform simultaneously addresses two critical problems: students' financial difficulty in accessing quality meals and food waste by commercial establishments near campuses.

### 1.2 The Core Problem

Students and small food businesses on Indian campuses face a shared challenge: **a real-time information gap at critical decision moments.**

| Stakeholder | Pain Points |
|-------------|-------------|
| **Students** | Need fast, affordable meals; Lack real-time visibility of walk-in options; Skip meals or overpay on delivery apps |
| **Business Owners** | Prepare food based on guesswork; Struggle with surplus and thin margins; Lack real-time channels to reach nearby students |

### 1.3 Value Proposition

| Stakeholder | Value Delivered |
|-------------|-----------------|
| **Students** | Significant financial savings, discovery of new establishments, reduced friction in meal decisions, access to verified exclusive deals |
| **Establishments** | Increased customer flow, reduced food waste, zero sales commissions, precise targeting of student audience |
| **Society** | Reduced food waste, promotion of local circular economy |

### 1.4 MVP Scope

The MVP will launch as a pilot in a specific university campus area, targeting 100-500 active users, focusing on:
- Real-time discovery and redemption of flash deals
- Flexible student status verification
- Dedicated portal for establishments
- Advertising-based monetization

---

## 2. Problem Statement

### 2.1 Context

University students face significant budget constraints that directly impact their food choices. Simultaneously, establishments near university campuses frequently waste food due to demand unpredictability, especially during off-peak hours or at the end of the day.

### 2.2 Primary Problem Statements

**For Students (Sofia's Perspective):**
> "As a budget-constrained university student, I have difficulty finding affordable, nearby walk-in food quickly during short breaks between lectures. Delivery fees are high and walk-in deals are invisible, leaving me frustrated, anxious, and helpless."

**For Business Owners (Rajesh's Perspective):**
> "As an independent cafe/QSR owner near campuses, I struggle to sell perishable food and attract walk-ins during off-peak hours and end-of-day. I have no real-time channel to reach nearby students, leaving me squeezed, uncertain, and frustrated."

### 2.3 The Four Gaps Identified

| Gap | Description | Impact |
|-----|-------------|--------|
| **1. Discovery Gap** | Students lack real-time info on nearby options | Students miss affordable meals |
| **2. Notification Gap** | No timely alerts for deals or discounts | Deals expire before students know |
| **3. Trust Gap** | Students want hygiene/quality transparency | Hesitation to try new places |
| **4. Surplus Gap** | Vendors lack tools to monetize unsold food | Food waste + lost revenue |

### 2.4 Why Now?

1. **Growing economic pressure**: Inflation and high cost of living disproportionately impact students
2. **Environmental awareness**: Gen Z shows increasing concern with sustainability and waste
3. **Technology maturity**: PWAs allow app-like experience without installation friction
4. **Market gap**: Existing solutions focus on delivery with high commissions, not on walk-in redemption with mutual benefit

### 2.5 Problem Evidence

| Indicator | Finding |
|-----------|---------|
| Students who skip or delay meals | 52.6% |
| Students who miss deals | 47.0% |
| Students who prefer discounts | 93.0% |
| Students willing to walk 10 mins | 52.0% |
| Students who abandon apps due to fees | 68.0% |
| Delivery platform commissions | 25-35% |
| India annual food waste | ₹50,000-₹92,000 crore |

---

## 3. Target Users and Personas

### 3.1 User Segmentation

```
┌─────────────────────────────────────────────────────────────────┐
│                    FINDR ECOSYSTEM                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────┐              ┌─────────────────┐         │
│   │    STUDENTS     │◄────────────►│  ESTABLISHMENTS │         │
│   │    (Demand)     │    Deals     │    (Supply)     │         │
│   └─────────────────┘              └─────────────────┘         │
│          │                                │                     │
│          ▼                                ▼                     │
│   ┌─────────────────┐              ┌─────────────────┐         │
│   │  - Undergrad    │              │  - Restaurants  │         │
│   │  - Postgrad     │              │  - Cafeterias   │         │
│   │  - Exchange     │              │  - Bakeries     │         │
│   └─────────────────┘              │  - Food trucks  │         │
│                                    │  - QSRs         │         │
│                                    └─────────────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Primary Persona: Sofia (Student)

| Attribute | Details |
|-----------|---------|
| **Name** | Sofia |
| **Age** | 21 years |
| **Role** | University Student |
| **Quote** | *"I just want to know what's cheap and nearby right now."* |

**Biography:**
Sofia is a 21-year-old student balancing a hectic class schedule with a strict monthly budget. She values affordability and transparency, often willing to walk 10 minutes to avoid high delivery fees. Her primary goal is to find healthy, low-cost meals quickly between lectures without "Deal FOMO." However, she is constantly frustrated by an "Information Lag" that causes her to miss local discounts, frequently leading her to skip meals entirely.

**Values:**
- Affordability
- Convenience
- Health/Quality
- Time-Efficiency
- Transparency

**Goals:**
- Eat affordably
- Eat quickly between lectures

**Frustrations:**
- Delivery fees too high
- Missed deals
- Limited healthy options

**Behaviors:**
- Walks around campus
- Skips meals
- Abandons delivery app carts

**Empathy Map:**

| Thinks | Feels |
|--------|-------|
| "Is it worth walking 10 minutes?" | Frustrated |
| "I wish I could see all deals in one place." | Anxious |
| | Helpless |

| Says | Does |
|------|------|
| "Delivery fees are too high." | Walks around |
| "I missed the 50% discount." | Checks apps |
| | Skips meals |

### 3.3 Secondary Persona: Rajesh (Business Owner)

| Attribute | Details |
|-----------|---------|
| **Name** | Rajesh Gupta |
| **Age** | 48 years |
| **Role** | Restaurant Owner, QSR |
| **Quote** | *"My tables are full for two hours a day, but my kitchen is throwing away money every night."* |

**Biography:**
Rajesh is a 48-year-old independent restaurant owner located just outside a major university hub. With over 15 years in the food industry, he values operational efficiency and sustainable growth. His primary goal is to maximize his kitchen's output during off-peak hours and protect his shrinking profit margins. However, he is deeply frustrated by the "Aggregator Squeeze"—high commissions that eat his profits—and the lack of a direct, real-time channel to notify nearby students about daily surplus, forcing him to witness significant food waste every night.

**Values:**
- Financial sustainability
- Waste reduction
- Community connection

**Goals:**
- Increase mid-afternoon footfall
- Clear perishable inventory

**Frustrations:**
- 30% delivery commissions
- "Guesswork" meal preparation

**Behaviors:**
- Manages staff manually
- Posts occasional WhatsApp status deals
- Monitors high-cost delivery dashboards

**Empathy Map:**

| Thinks | Feels |
|--------|-------|
| "Why did I cook so much today?" | Squeezed |
| "Are students seeing my offers?" | Frustrated |
| | Hopeful |

| Says | Does |
|------|------|
| "Zomato is a necessary evil." | Manual inventory |
| "We give leftovers to staff." | Checks aggregator dashboards |

### 3.4 Dual Friction Journey Map

| Time | Sofia (Student) | Rajesh (Owner) | Friction Point |
|------|-----------------|----------------|----------------|
| **11:30 AM** | Looking for quick lunch | Prepping based on guesswork | Demand mismatch |
| **1:00 PM** | Skips meal due to price | Busy with lunch rush | Lost walk-in |
| **3:30 PM** | Hungry again, no info | Low footfall, food surplus | No real-time promotion |
| **5:00 PM** | Learns about deal too late | Discounts leftovers too late | Deal FOMO + waste |

### 3.5 Jobs To Be Done (JTBD)

**Students:**

| Type | Job |
|------|-----|
| Functional | Find affordable food options near campus quickly |
| Functional | Be notified about relevant deals before they expire |
| Emotional | Feel like I'm making smart choices with my money |
| Social | Share discoveries with friends and eat together |

**Establishments:**

| Type | Job |
|------|-----|
| Functional | Clear production surplus profitably |
| Functional | Attract customers during off-peak hours |
| Functional | Communicate deals directly to target audience without expensive intermediaries |
| Emotional | Reduce guilt and cost of waste |

---

## 4. Success Metrics / KPIs

### 4.1 North Star Metric

**Deals Successfully Claimed per Week**

> This single metric captures the core value delivered by the platform: students saving money AND establishments reducing waste through concrete transactions. Every successful claim represents value for both sides.

### 4.2 Metrics Framework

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

### 4.3 Detailed KPIs

#### Acquisition Metrics

| Metric | Definition | MVP Target (3 months) |
|--------|------------|----------------------|
| Students registered | Total verified accounts | 300-500 |
| Active establishments | Posted at least 1 deal in the month | 20-30 |
| Verification rate | % of signups that complete verification | > 70% |
| CAC (Acquisition Cost) | Average cost to acquire a user | < ₹50 |
| Time to First Deal Posted | Vendor activation speed | < 48 hours |

#### Engagement Metrics

| Metric | Definition | MVP Target |
|--------|------------|------------|
| DAU/MAU | Daily active users / Monthly active users | > 30% |
| Deals viewed/session | Average deals seen per access | > 5 |
| Claim rate | % of views that become claims | > 15% |
| Time to Claim | Average time between seeing deal and claiming | < 2 hours |
| Verification submissions | Student-verified photos posted | > 50/week |

#### Retention Metrics

| Metric | Definition | MVP Target |
|--------|------------|------------|
| D7 Retention | % users who return after 7 days | > 40% |
| D30 Retention | % users who return after 30 days | > 25% |
| Claim frequency | Claims per user per month | > 3 |
| Establishment churn | % that stop posting deals/month | < 15% |
| Repeat Usage Rate | Users with 2+ claims in 7 days | > 30% |

#### Business Metrics

| Metric | Definition | MVP Target |
|--------|------------|------------|
| Revenue Recovered (₹) | Vendor revenue from surplus deals | Track growth |
| Ad revenue | Advertising revenue | Validate model |
| Ad fill rate | % of impressions monetized | > 60% |
| Student NPS | Net Promoter Score | > 40 |
| Establishment NPS | Net Promoter Score | > 50 |

#### Social Impact Metrics

| Metric | Definition | Measurement |
|--------|------------|-------------|
| Meals saved from waste | Estimate based on surplus deals | Self-declaration + estimate |
| Total student savings | Sum of discounts claimed | Automatic calculation |
| Food not wasted (kg) | Estimate based on surplus deals | Estimation model |

---

## 5. Functional Requirements (Core Features)

### 5.1 Solution Overview - Addressing the Four Gaps

| Gap | Solution | Priority |
|-----|----------|----------|
| **Discovery Gap** | Live-Deal Feed with map and list | P0 (MVP) |
| **Notification Gap** | Push notifications + urgency timers | P0 (MVP) |
| **Trust Gap** | Student-Verified Tag system | P0 (MVP) |
| **Surplus Gap** | "Waste-Not" Button for end-of-day deals | P0 (MVP) |

### 5.2 Functional Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    FUNCTIONAL ARCHITECTURE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    WEB PLATFORM (PWA)                     │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │                                                          │  │
│  │   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │  │
│  │   │  DISCOVERY  │    │    CLAIM    │    │   PROFILE   │ │  │
│  │   │             │    │             │    │             │ │  │
│  │   │ - Live Map  │    │ - Coupon    │    │ - Signup    │ │  │
│  │   │ - Deal List │    │ - QR Code   │    │ - History   │ │  │
│  │   │ - Filters   │    │ - Timer     │    │ - Savings   │ │  │
│  │   │ - Walk-Dist │    │ - Validate  │    │ - Settings  │ │  │
│  │   └─────────────┘    └─────────────┘    └─────────────┘ │  │
│  │                                                          │  │
│  │   ┌─────────────┐    ┌─────────────┐                    │  │
│  │   │   VERIFY    │    │   SOCIAL    │                    │  │
│  │   │             │    │             │                    │  │
│  │   │ - Photo     │    │ - Share     │                    │  │
│  │   │ - Tag       │    │ - Invite    │                    │  │
│  │   │ - Points    │    │             │                    │  │
│  │   └─────────────┘    └─────────────┘                    │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              ESTABLISHMENT PORTAL                         │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │                                                          │  │
│  │   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │  │
│  │   │   DEALS     │    │  VALIDATE   │    │  ANALYTICS  │ │  │
│  │   │             │    │             │    │             │ │  │
│  │   │ - Create    │    │ - Scanner   │    │ - Claims    │ │  │
│  │   │ - Manage    │    │ - Manual    │    │ - Revenue   │ │  │
│  │   │ - Waste-Not │    │ - History   │    │ - Recovered │ │  │
│  │   │ - Templates │    │             │    │             │ │  │
│  │   └─────────────┘    └─────────────┘    └─────────────┘ │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 Module: Deal Discovery (Students)

#### F1: Live-Deal Feed (Map View)

| Aspect | Description |
|--------|-------------|
| **Description** | Real-time, location-based feed where vendors can push notifications |
| **User Need** | Visualize quickly what's available nearby |
| **Expected Behavior** | Map centered on current location with colored pins by deal type/urgency |
| **Business Rules** | Configurable max radius (default: 2km from campus); Expired deals don't appear; Sort by proximity and time remaining |
| **Example** | "10 Biryanis left - 50% off for the next 30 mins" |

#### F2: Live-Deal Feed (List View)

| Aspect | Description |
|--------|-------------|
| **Description** | Vertical list of deals with summarized information |
| **User Need** | Browse deals quickly and comparatively |
| **Expected Behavior** | Cards with: establishment name, deal type, discount, time remaining, distance |
| **Business Rules** | Default sort by relevance (proximity + urgency + popularity) |

#### F3: Walk-Distance Filter (Digital "Chalkboard")

| Aspect | Description |
|--------|-------------|
| **Description** | UI that prioritizes food based on "Minutes to Walk" rather than "Delivery Time" |
| **User Need** | Sofia's "Short Break" constraint - find food within walking distance |
| **Filters Available** | Walk time (5 min, 10 min, 15 min); Establishment type; Discount range; Deal type (Flash/Surplus); Open now |
| **Differentiator** | Solves the unique walk-in discovery problem that delivery apps ignore |

#### F4: Deal Details

| Aspect | Description |
|--------|-------------|
| **Description** | Full screen with all deal information |
| **Information Displayed** | Establishment (name, photo, address, student-verified rating); Deal (description, original price, discounted price, % savings); Restrictions (valid hours, available quantity, conditions); Time remaining (countdown); Map with directions |

### 5.4 Module: Deal Claiming (Students)

#### F5: Deal Reservation/Claim

| Aspect | Description |
|--------|-------------|
| **Description** | Action to secure a deal for in-person redemption |
| **Flow** | Student clicks "Claim" -> System verifies availability -> Generates coupon with unique code + QR Code -> Starts validity timer |
| **Business Rules** | Limit of active deals per student (e.g., 2 simultaneous); Coupon expires if unused (e.g., 2 hours or deal end); Quantity decremented atomically |

#### F6: Digital Coupon

| Aspect | Description |
|--------|-------------|
| **Description** | Digital proof for presentation at establishment |
| **Elements** | Scannable QR Code; Alphanumeric code (backup); Deal name; Validity; Usage instructions |
| **States** | Active (awaiting use); Used; Expired; Cancelled |

### 5.5 Module: Trust & Verification (NEW - Addresses Trust Gap)

#### F7: Student-Verified Tag System

| Aspect | Description |
|--------|-------------|
| **Description** | Peer verification where students post photos of actual food to earn points |
| **User Need** | Trust Gap - students want hygiene/quality transparency before trying new places |
| **Flow** | Student claims deal -> Visits establishment -> Takes photo of food -> Posts with tag -> Earns verification points |
| **Benefits** | Builds trust for new establishments; Creates organic content; Drives engagement; Solves Trust Gap |
| **Gamification** | Points for photos; Badges for frequent verifiers; "Trusted Reviewer" status |

### 5.6 Module: Deal Management (Establishments)

#### F8: Deal Creation

| Aspect | Description |
|--------|-------------|
| **Description** | Interface for establishment to publish new deal |
| **Required Fields** | Deal title; Description; Original price; Promotional price or % discount; Available quantity; Start date/time; End date/time |
| **Optional Fields** | Product photo; Category; Special conditions; Tags |
| **Deal Types** | Flash Deal (limited by time AND quantity); Surplus/Anti-waste (products near expiration) |

#### F9: "Waste-Not" Button (Surplus Flash Sales)

| Aspect | Description |
|--------|-------------|
| **Description** | Dedicated section for end-of-day perishable items at deep discounts |
| **User Need** | Rajesh's "Closing" frustration - food surplus at end of day |
| **Flow** | Vendor sees surplus at 4pm -> Hits "Waste-Not" button -> Quick deal creation (pre-filled template) -> Instant push to nearby students |
| **Special Features** | One-tap deal creation; Pre-set discount tiers (40%, 50%, 60%); "Ending Soon" badge; Anti-waste messaging |

#### F10: Active Deal Management

| Aspect | Description |
|--------|-------------|
| **Description** | Dashboard to track and manage deals |
| **Functionalities** | View active, paused, ended deals; Edit deal (before start); Pause/resume deal; End early; Duplicate previous deal |

#### F11: Claim Validation

| Aspect | Description |
|--------|-------------|
| **Description** | Mechanism to confirm student's coupon usage |
| **Methods** | QR Code scanner (device camera); Manual code entry |
| **Feedback** | Visual and audio confirmation of success; Alert for invalid/already used coupon |

### 5.7 Module: Vendor Analytics Dashboard

#### F12: Revenue Recovery Dashboard (MVP)

| Aspect | Description |
|--------|-------------|
| **Description** | Simple tool for Rajesh to see value recovered from would-be waste |
| **MVP Metrics** | ₹ Revenue Recovered (clear money figure); Deals Posted vs Claimed (conversion); Total Claims This Week |
| **V2 Metrics** | Peak Demand Heatmap; Student search patterns |

### 5.8 Module: Authentication and Profile

#### F13: Student Registration

| Aspect | Description |
|--------|-------------|
| **Description** | Account creation flow with student verification |
| **Data Collected** | Name; Email (preferably institutional); Password; Institution; Campus |
| **Verification** | Flexible - to be detailed (options: institutional email, document upload, future integration) |

#### F14: Establishment Registration

| Aspect | Description |
|--------|-------------|
| **Description** | New commercial partner onboarding |
| **Data Collected** | Business name; Trade name; Tax ID; Full address; Category; Contact person |
| **Verification** | Manual validation by team in MVP |

#### F15: Student Profile

| Aspect | Description |
|--------|-------------|
| **Description** | Student's personal area |
| **Functionalities** | View claim history; See accumulated savings; Manage notification preferences; Favorite establishments; View verification points |

### 5.9 Module: Social (MVP Basic)

#### F16: Deal Sharing

| Aspect | Description |
|--------|-------------|
| **Description** | Allow students to share deals externally |
| **Mechanism** | Share button generates unique link; Integration with device native share (WhatsApp, Instagram, etc.) |
| **MVP Scope** | External sharing only; No internal social features |

### 5.10 Module: Monetization

#### F17: Ad Display

| Aspect | Description |
|--------|-------------|
| **Description** | Advertising spaces on platform |
| **MVP Formats** | Banner in deal listing; Establishment highlight (promoted) |
| **Rules** | Ads clearly identified; Non-intrusive to experience; Contextually relevant |

#### F18: Promoted Deals

| Aspect | Description |
|--------|-------------|
| **Description** | Establishments can pay to highlight deals |
| **Benefits** | Privileged position in listing; Highlight badge; Greater visibility on map |

---

## 6. User Stories

### 6.1 Epic: Deal Discovery

```
US001 - Discover nearby deals
As a student
I want to see available deals near my location
So that I can quickly find affordable food options

Acceptance Criteria:
- Deals displayed on map and list
- Sort by proximity as default
- Only active deals within radius are shown
- Real-time update when new deals appear
```

```
US002 - Filter deals by walk distance
As a student
I want to filter deals by "minutes to walk"
So that I find food I can get during my short break

Acceptance Criteria:
- Walk-time filter options (5, 10, 15 min)
- Results update immediately
- Walking time displayed on each deal card
- Directions available with one tap
```

```
US003 - View complete deal details
As a student
I want to see all information about a deal before claiming
So that I make an informed decision

Acceptance Criteria:
- Shows original and promotional price
- Displays savings in currency and percentage
- Shows time remaining in countdown
- Includes map with location
- Lists all conditions and restrictions
- Shows student-verified photos if available
```

### 6.2 Epic: Deal Claiming

```
US004 - Claim a deal
As a student
I want to reserve a deal to use at the establishment
So that I secure the discount before it ends

Acceptance Criteria:
- Claim generates coupon with unique QR Code
- Available quantity decremented immediately
- Coupon accessible in "My Claims"
- Validity timer displayed clearly
```

```
US005 - Present coupon at establishment
As a student
I want to present my digital coupon easily
So that the attendant validates my discount quickly

Acceptance Criteria:
- QR Code in adequate size for scanner
- Alphanumeric code visible as alternative
- Works offline after initial load
- Screen doesn't dim while coupon is open
```

### 6.3 Epic: Trust & Verification

```
US006 - Verify a deal with photo
As a student
I want to post a photo of the food I received
So that I help other students trust the establishment

Acceptance Criteria:
- Photo upload option after claiming
- Points awarded for verification
- Photo appears on deal/establishment page
- "Student Verified" badge displayed
```

```
US007 - View verified photos before claiming
As a student
I want to see photos from other students
So that I know what to expect before visiting

Acceptance Criteria:
- Verified photos displayed on deal details
- Number of verifications shown
- Recent photos prioritized
- Hygiene/quality indicators visible
```

### 6.4 Epic: Surplus Management (Establishments)

```
US008 - Quick-post surplus deal
As an establishment owner
I want to quickly post a surplus deal at end of day
So that I recover value from food that would be wasted

Acceptance Criteria:
- "Waste-Not" button prominently visible
- Pre-filled templates available
- One-tap discount selection (40%, 50%, 60%)
- Instant push notification to nearby students
- Special "Anti-Waste" badge on deal
```

```
US009 - Create flash deal
As an establishment owner
I want to create a time and quantity limited deal
So that I attract students during specific hours

Acceptance Criteria:
- Required fields validated
- Preview before publishing
- Deal goes active at scheduled time
- Confirmation notification sent
```

```
US010 - Validate student coupon
As an establishment owner
I want to scan the presented QR Code
So that I confirm the discount quickly and securely

Acceptance Criteria:
- Scanner opens with one tap
- Validation in less than 3 seconds
- Clear success or error feedback
- Coupon cannot be used again
```

### 6.5 Epic: Analytics (Establishments)

```
US011 - View recovered revenue
As an establishment owner
I want to see how much money I recovered from surplus
So that I understand the value Findr provides

Acceptance Criteria:
- Clear ₹ figure for revenue recovered
- Comparison with previous period
- Breakdown by deal type (Flash vs Surplus)
- Exportable data
```

### 6.6 Epic: Authentication & Profile

```
US012 - Register as student
As a visitor
I want to create an account verifying I'm a student
So that I have access to exclusive deals

Acceptance Criteria:
- Complete flow in less than 3 minutes
- Flexible verification accepts multiple methods
- Clear feedback on verification status
- Immediate access after successful verification
```

```
US013 - View my accumulated savings
As a student
I want to see how much I've saved using Findr
So that I perceive the platform's value

Acceptance Criteria:
- Total accumulated since registration
- Monthly breakdown
- Number of claims made
- Attractive and shareable visualization
```

---

## 7. Non-Functional Requirements

### 7.1 Performance

| Requirement | Specification | Justification |
|-------------|---------------|---------------|
| **Initial load time** | < 3 seconds on 3G | Mobile users on varied networks |
| **Time to Interactive** | < 5 seconds | PWA must be responsive quickly |
| **Deal update** | < 2 seconds to reflect changes | Real-time nature of deals |
| **Claim latency** | < 1 second for confirmation | Critical operation, avoid double-click |

### 7.2 Scalability

| Requirement | Specification | Justification |
|-------------|---------------|---------------|
| **Simultaneous MVP users** | Support 500 users | Pilot target |
| **Projected growth** | Architecture for 10x without major refactoring | Prepare for expansion |
| **Simultaneous active deals** | Support 200 deals | Estimate for 30 establishments |

### 7.3 Availability

| Requirement | Specification | Justification |
|-------------|---------------|---------------|
| **Uptime** | 99% during business hours | Deals are time-sensitive |
| **Graceful degradation** | Critical functionalities offline | PWA must work without connection for coupons |
| **Recovery** | RTO < 2 hours | Business cannot be stopped |

### 7.4 Security

| Requirement | Specification | Justification |
|-------------|---------------|---------------|
| **Authentication** | JWT with refresh tokens | Industry standard |
| **Sensitive data** | Encryption in transit (TLS 1.3) | Personal data protection |
| **Fraud prevention** | Rate limiting on claims | Avoid system abuse |
| **Compliance** | Indian data protection regulations | Legal requirement |

### 7.5 Usability

| Requirement | Specification | Justification |
|-------------|---------------|---------------|
| **Accessibility** | WCAG 2.1 level AA | Inclusion |
| **Responsiveness** | Mobile-first, functional on desktop | Audience uses mainly phones |
| **Onboarding** | Completable in < 3 minutes | Reduce initial friction |
| **Language** | English (Indian market) | Initial market |

### 7.6 Compatibility

| Requirement | Specification | Justification |
|-------------|---------------|---------------|
| **Browsers** | Chrome, Safari, Firefox (last 2 versions) | Market coverage |
| **Operating systems** | iOS 14+, Android 10+ | Student devices |
| **PWA features** | Install prompt, offline mode, push notifications | App-like experience |

---

## 8. High-Level Architecture (Conceptual)

### 8.1 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         FINDR ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   CLIENTS                                                               │
│   ┌─────────────────────────────────────────────────────────────────┐  │
│   │                                                                 │  │
│   │   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │  │
│   │   │  PWA        │    │  PWA        │    │  Web Admin  │        │  │
│   │   │  Student    │    │  Establish. │    │  (Internal) │        │  │
│   │   └──────┬──────┘    └──────┬──────┘    └──────┬──────┘        │  │
│   │          │                  │                  │                │  │
│   └──────────┼──────────────────┼──────────────────┼────────────────┘  │
│              │                  │                  │                    │
│              └──────────────────┼──────────────────┘                    │
│                                 │                                       │
│   API GATEWAY                   │                                       │
│   ┌─────────────────────────────▼───────────────────────────────────┐  │
│   │                      REST API / GraphQL                         │  │
│   │                   (Authentication, Rate Limiting)               │  │
│   └─────────────────────────────┬───────────────────────────────────┘  │
│                                 │                                       │
│   SERVICES                      │                                       │
│   ┌─────────────────────────────▼───────────────────────────────────┐  │
│   │                                                                 │  │
│   │   ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐   │  │
│   │   │  Auth     │  │  Deals    │  │  Claims   │  │  Geo      │   │  │
│   │   │  Service  │  │  Service  │  │  Service  │  │  Service  │   │  │
│   │   └───────────┘  └───────────┘  └───────────┘  └───────────┘   │  │
│   │                                                                 │  │
│   │   ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐   │  │
│   │   │  Notify   │  │  Ads      │  │  Verify   │  │  Analytics│   │  │
│   │   │  Service  │  │  Service  │  │  Service  │  │  Service  │   │  │
│   │   └───────────┘  └───────────┘  └───────────┘  └───────────┘   │  │
│   │                                                                 │  │
│   └─────────────────────────────────────────────────────────────────┘  │
│                                 │                                       │
│   DATA                          │                                       │
│   ┌─────────────────────────────▼───────────────────────────────────┐  │
│   │                                                                 │  │
│   │   ┌───────────┐  ┌───────────┐  ┌───────────┐                  │  │
│   │   │  Database │  │  Cache    │  │  Storage  │                  │  │
│   │   │  (SQL)    │  │  (Redis)  │  │  (S3/CDN) │                  │  │
│   │   └───────────┘  └───────────┘  └───────────┘                  │  │
│   │                                                                 │  │
│   └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Main Components

| Component | Responsibility | Suggested Technologies |
|-----------|----------------|------------------------|
| **PWA Student** | Main interface for discovery and claiming | React/Vue + PWA |
| **PWA Establishment** | Deal management portal | React/Vue + PWA |
| **API Gateway** | Routing, auth, rate limiting | Kong/AWS API Gateway |
| **Auth Service** | Authentication, student verification | JWT, OAuth |
| **Deals Service** | Deal CRUD, business rules | Node.js/Python |
| **Claims Service** | Coupon management, validation | Node.js/Python |
| **Geo Service** | Proximity calculations, map | PostGIS, Mapbox |
| **Verify Service** | Student photo verification system | Node.js + S3 |
| **Notify Service** | Push notifications, emails | Firebase, SendGrid |
| **Database** | Main persistence | PostgreSQL |
| **Cache** | Active deals, sessions | Redis |
| **Storage** | Images, assets | S3 + CloudFront |

---

## 9. Assumptions and Constraints

### 9.1 Assumptions

| ID | Assumption | Impact if False |
|----|------------|-----------------|
| A1 | Students have smartphones with internet access | Web-first model unfeasible |
| A2 | Establishments are interested in reducing waste | Low partner supply |
| A3 | Flexible student verification is acceptable for establishments | Need for stricter verification |
| A4 | Advertising model generates sufficient revenue | Need for alternative model |
| A5 | Students are willing to redeem in person | Need to pivot to delivery |
| A6 | Pilot campus has sufficient establishment density | Choose alternative campus |
| A7 | Team can onboard 20-30 establishments manually | Launch delay |
| A8 | Walk-in deals are currently "invisible" (validated by 47% missing deals) | Core problem validated |

### 9.2 Constraints

#### Business Constraints

| Constraint | Description | Implication |
|------------|-------------|-------------|
| Zero commission | We don't charge % on transactions | Monetization exclusively via ads |
| In-person redemption | No delivery/takeaway via platform | Focus on local experience |
| Student verification | Only verified students can claim | Need verification mechanism |
| Geographic scope | Specific university city | Limited initial market |

#### Technical Constraints

| Constraint | Description | Implication |
|------------|-------------|-------------|
| Web-first | PWA as main platform | No native development in MVP |
| Limited budget | Early-stage startup resources | Pragmatic technology choices |
| Small team | Small development team | Focus on essential features |

### 9.3 External Dependencies

| Dependency | Type | Risk | Mitigation |
|------------|------|------|------------|
| Map APIs | Third-party service | Cost, availability | Fallback to list without map |
| Payment Gateway (future) | Third-party service | Complex integration | Ad-based initial model |
| Email Service | Third-party service | Deliverability | Multiple providers |
| Push Notifications | Firebase/Apple | Policy changes | Email fallback |

---

## 10. Out of Scope (for MVP)

### 10.1 Explicitly Excluded Features

| Feature | Exclusion Reason | When to Consider |
|---------|------------------|------------------|
| **Delivery/Takeaway** | Focus on in-person experience; logistics complexity | V2, if interest validated |
| **In-app Payment** | Regulatory and technical complexity; ad-based model | V2, after validating monetization |
| **Advanced Gamification** | Not essential to validate problem-solution | V2, for retention |
| **Rating System** | Adds complexity; alternatives exist (Google) | V2, if demand proven |
| **Chat/Messages** | Not essential; adds moderation | V3, if necessary |
| **Loyalty Program** | Implementation and management complexity | V2, for retention |
| **Multi-language** | Focus on Indian market initially | International expansion |
| **Native App** | PWA meets MVP needs | If PWA shows limitations |
| **POS Integration** | Integration complexity | V2, to scale establishments |
| **Table Reservation** | Outside deal/discount scope | Complementary product |
| **In-app Friend Groups** | External sharing sufficient in MVP | V2, for social features |
| **Friend Activity Feed** | Advanced social feature | V3 |
| **ML Recommendations** | Insufficient data in MVP | V2, based on collected data |
| **AI Demand Forecasting** | Complex, insufficient data | V2+, requires historical data |
| **Subscription Model** | Need to validate core first | V2, as revenue stream |

### 10.2 Scope Decisions

| Area | In Scope (MVP) | Out of Scope (MVP) |
|------|----------------|-------------------|
| **Verification** | Institutional email or manual upload | University system integration |
| **Social** | Share via external link + Student-Verified photos | Internal social network |
| **Notifications** | Basic push (new deal from favorite) | Intelligent behavior-based notifications |
| **Analytics** | Basic metrics for establishment (Revenue Recovered) | Advanced dashboard with insights |
| **Support** | Email and FAQ | Live chat |

---

## 11. Risks and Mitigations

### 11.1 Risk Matrix

```
                    IMPACT
                    High │    R3    │   R1,R2  │
                         │          │          │
                   Med   │    R5    │   R4,R6  │
                         │          │          │
                   Low   │    R8    │    R7    │
                         ├──────────┼──────────┤
                              Low       High
                           PROBABILITY
```

### 11.2 Risk Details

| ID | Risk | Prob. | Impact | Mitigation |
|----|------|-------|--------|------------|
| **R1** | **Low establishment adoption** - Can't onboard enough partners | High | High | Early-adopter program with benefits; manual assisted onboarding; start with establishments team knows |
| **R2** | **Low student adoption** - Students don't see value or prefer alternatives | High | High | Prior validation with research; launch with attractive deals; word-of-mouth marketing via ambassadors |
| **R3** | **Claim fraud** - Coupons shared with non-students | Medium | High | Verification at claim time; optional photo; period claim limit |
| **R4** | **Ad model doesn't generate enough revenue** - Advertisers don't buy | High | Medium | Prepare alternative models (freemium for establishments); keep costs low |
| **R5** | **Student verification problems** - Flexible method not reliable | Medium | Medium | Multiple verification methods; manual review of suspicious cases; quick iteration |
| **R6** | **Low quality deals** - Establishments post poor deals | High | Medium | Clear guidelines; initial review; feedback mechanism |
| **R7** | **Competition** - Established players copy model | High | Low | Execution speed; focus on student niche; community relationship |
| **R8** | **Technical problems at launch** - Critical bugs, downtime | Medium | Medium | Extensive testing; soft launch; active monitoring; rollback plan |

### 11.3 Contingency Plan

| Scenario | Trigger | Action |
|----------|---------|--------|
| < 10 establishments after 1 month | 20 target not reached | Pivot commercial approach; offer extra incentives; focus on specific segment |
| < 50 students after 2 weeks | 100 target not reached | Intensify marketing; review value proposition; in-person events |
| Fraud rate > 5% | Invalid coupons | Implement additional verification; suspend suspicious accounts |
| Zero ad revenue after 2 months | No advertisers | Pivot to freemium model; seek grants/investment |

---

## 12. Suggested Roadmap

### 12.1 Phase Vision

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         FINDR ROADMAP                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   PHASE 0          PHASE 1           PHASE 2           PHASE 3         │
│   Preparation      MVP               Growth            Scale            │
│                                                                         │
│   ┌─────────┐    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│   │         │    │             │  │             │  │             │     │
│   │ Research│───>│ Core        │─>│ Optimization│─>│ Multi-      │     │
│   │ Setup   │    │ Features    │  │ Expansion   │  │ Campus      │     │
│   │         │    │ Pilot       │  │             │  │             │     │
│   └─────────┘    └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                                         │
│   Target: 0      Target: 100-500   Target: 2000+    Target: 10k+       │
│   users          users             users            users              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 12.2 Phase 0: Preparation

| Activity |
|----------|
| Final user validation; pilot campus definition; early adopter recruitment (establishments) |
| Technical setup; design system; initial onboarding of 5-10 establishments; marketing materials prep |

**Deliverables:**
- 10 committed establishments
- 50 pre-registered students (waitlist)
- Development environment configured
- Initial design approved

### 12.3 Phase 1: MVP

| Sprint | Focus |
|--------|-------|
| Sprint 1 | Authentication; student signup with basic verification; profile |
| Sprint 2 | Discovery: map, list, deal details, walk-distance filter |
| Sprint 3 | Claiming: coupon, QR code, timer; establishment validation |
| Sprint 4 | Establishment portal: create/manage deals; Waste-Not button |
| Sprint 5 | Student-Verified system; polish; basic ads; soft launch |

**MVP Deliverables:**
- Functional PWA for students
- Functional portal for establishments
- 20-30 active establishments
- 100-500 registered students
- Basic ads system implemented
- Student verification system active

### 12.4 Phase 2: Growth

| Period | Focus | Features |
|--------|-------|----------|
| Month 1 | Feedback-based optimization | UX improvements; bug fixes; performance |
| Month 2 | Retention | Intelligent notifications; favorites; enhanced history |
| Month 3 | Expansion | Second campus; more establishments; enhanced social features |

**Phase 2 Deliverables:**
- 2000+ active users
- 50+ establishments
- Validated retention metrics
- Ads model generating revenue

### 12.5 Phase 3: Scale (Ongoing)

| Quarter | Focus |
|---------|-------|
| Q1 | Multi-campus expansion in city |
| Q2 | Gamification; loyalty program |
| Q3 | New cities; institutional partnerships |
| Q4 | Advanced features; possible in-app payment |

### 12.6 Main Milestones

| Milestone | Success Criteria |
|-----------|------------------|
| M0: Ready to Build | Team formed, design approved, infra ready |
| M1: Alpha | Complete flow functional in staging |
| M2: Soft Launch | 50 real users testing |
| M3: Public Launch | 100+ users, 20+ establishments |
| M4: Product-Market Fit Signals | D30 retention > 25%, NPS > 40 |

---

## 13. Dashboard Design Concept

### 13.1 For Team/Investors: "Campus Food Health"

**The "Pulse" Map:**
- Real-time dots showing where deals are active across campus
- Color coding: Green (Flash Deal), Orange (Surplus/Waste-Not)
- Size indicates remaining quantity

**Waste Diverted Graph:**
- Trend line showing food saved from trash over time
- Monthly comparison
- Total kg/₹ impact metrics

**Key Stats Panel:**
- Deals Claimed This Week (North Star)
- Active Students
- Active Establishments
- Total Student Savings (₹)

### 13.2 For Vendors (Rajesh): Simple & Actionable

**Revenue Recovered (Hero Metric):**
- Large, clear ₹ figure
- "Money you would have lost to waste"
- Week-over-week comparison

**Deals Performance:**
- Deals Posted vs Claimed (simple conversion)
- Best performing deal this week
- Suggested optimal posting time (V2)

**Quick Actions:**
- "Post Waste-Not Deal" button (prominent)
- "Duplicate Last Deal" shortcut
- "View Active Deals" link

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Flash Deal** | Deal with time AND quantity limit, creating urgency |
| **Surplus/Waste-Not** | Deal for products near expiration or excess inventory |
| **Claim** | Action to reserve a deal for in-person use |
| **Coupon** | Digital proof (QR Code) to validate claim |
| **PWA** | Progressive Web App - web application with native app characteristics |
| **Campus-radius** | Geographic area around campus where deals are displayed |
| **Student-Verified** | Photo/tag posted by student confirming deal quality |
| **Walk-Distance** | Time to walk to establishment (not delivery time) |

---

## Appendix B: Competitive Landscape

| Competitor | Strength | Weakness vs Findr |
|------------|----------|-------------------|
| **Zomato/Swiggy** | Market dominance, delivery | Optimized for delivery not walk-in; 25-35% commissions; no real-time campus deals |
| **Magicpin** | Deal discovery | City-wide not hyperlocal; not real-time; not student-focused |
| **Too Good To Go** | Surplus model | Not present in India; not campus-focused |
| **WhatsApp Status** | Free, familiar | No discovery; no search; reaches only existing contacts |

**Findr's Gap:** No platform solves real-time, hyperlocal, walk-in discovery for students.

---

## Appendix C: References

- Business model inspired by: Too Good To Go, Karma, Flashfood
- Differentiation: exclusive student focus, zero commissions, in-person redemption, trust verification
- Retention benchmarks for deal apps: D1 40-50%, D7 20-30%, D30 10-15%

---

## Version Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 09/02/2026 | Product Management | Initial PRD version |
| 2.0 | 09/02/2026 | Team (Rama, Davidson, Srinath) | Updated with Checkpoint 2 personas, journey maps, gaps; Added Trust Gap solution; Unified North Star; Added Walk-Distance filter; Added Waste-Not button; Added Dashboard concept |

---

**Next Steps:**
1. Stakeholder review
2. Final MVP feature prioritization
3. Handoff to Design and Architecture teams
4. Development start (Phase 0)
