# Findr UX/UI Design Deliverables

**Version:** 1.0
**Date:** February 9, 2026
**Authors:** Rama, Davidson, Srinath
**Program:** Masters in Digital Product Management | Barcelona Technology School
**Status:** Ready for Figma Implementation

---

## Pre-Design Confirmation

| Item | Confirmed Status |
|------|------------------|
| **Platform** | PWA (Progressive Web App) - mobile-optimized, web-first |
| **Design System** | None existing - will create recommendations |
| **Primary Users + Tasks** | 1. Sofia (Student): Find and claim affordable food deals quickly. 2. Rajesh (Vendor): Post surplus deals and recover revenue |
| **North Star Metric** | Deals Successfully Claimed per Week |

---

# PART 1: UX OUTPUTS

## 1.1 Information Architecture

### Student App (Sofia)

```
FINDR STUDENT PWA
│
├── ONBOARDING
│   ├── Splash/Welcome
│   ├── Value Proposition (3 screens)
│   ├── Sign Up
│   │   ├── Email/Phone entry
│   │   ├── Student Verification
│   │   │   ├── Institutional email
│   │   │   └── Manual document upload
│   │   └── Campus selection
│   └── Login
│
├── DISCOVERY (Main Tab)
│   ├── Map View (Default)
│   │   ├── Current location pin
│   │   ├── Deal pins (color-coded)
│   │   │   ├── Flash Deal (Green)
│   │   │   └── Waste-Not Deal (Orange)
│   │   └── Cluster view (when zoomed out)
│   │
│   ├── List View (Toggle)
│   │   ├── Deal Cards (scrollable)
│   │   └── Sort options
│   │
│   ├── Filters Panel
│   │   ├── Walk Time (5/10/15 min)
│   │   ├── Deal Type (Flash/Waste-Not)
│   │   ├── Discount Range
│   │   ├── Food Category
│   │   └── Open Now toggle
│   │
│   └── Search
│       ├── Establishment name
│       └── Food type
│
├── DEAL DETAILS (Full Screen)
│   ├── Hero Image
│   ├── Deal Info
│   │   ├── Title + Description
│   │   ├── Original Price (strikethrough)
│   │   ├── Deal Price + Savings %
│   │   ├── Countdown Timer
│   │   └── Quantity Remaining
│   │
│   ├── Establishment Info
│   │   ├── Name + Photo
│   │   ├── Walk time badge
│   │   ├── Student-Verified badge + count
│   │   └── Address
│   │
│   ├── Student Verified Photos
│   │   └── Photo gallery (peer submissions)
│   │
│   ├── Conditions
│   │   └── Terms, restrictions, validity
│   │
│   ├── Map Preview
│   │   └── Tap to open directions
│   │
│   └── Claim CTA (Sticky bottom)
│
├── MY CLAIMS (Tab)
│   ├── Active Claims
│   │   └── Coupon Cards with timer
│   ├── Used Claims
│   └── Expired Claims
│
├── COUPON (Full Screen)
│   ├── QR Code (large, scannable)
│   ├── Alphanumeric Code (backup)
│   ├── Deal Summary
│   ├── Countdown Timer
│   ├── Status Badge (Active/Used/Expired)
│   └── Post-Redemption: Verify Button
│
├── VERIFY FLOW (Post-Redemption)
│   ├── Camera Capture
│   ├── Photo Preview
│   ├── Add Caption (optional)
│   └── Submit + Points Earned
│
├── PROFILE (Tab)
│   ├── User Info
│   │   ├── Name, Email, Institution
│   │   └── Verification Status
│   │
│   ├── Savings Dashboard
│   │   ├── Total Saved (₹)
│   │   ├── This Month
│   │   └── Claims Count
│   │
│   ├── Verification Points
│   │   ├── Points Balance
│   │   └── Badges Earned
│   │
│   ├── Claim History
│   │   └── All past claims
│   │
│   ├── Favorites
│   │   └── Saved establishments
│   │
│   └── Settings
│       ├── Notifications
│       ├── Location Permissions
│       └── Logout
│
└── NOTIFICATIONS
    ├── New deals from favorites
    ├── Deal expiring soon
    └── Verification points earned
```

### Vendor Portal (Rajesh)

```
FINDR VENDOR PORTAL
│
├── ONBOARDING
│   ├── Welcome
│   ├── Sign Up
│   │   ├── Business Details
│   │   ├── Contact Info
│   │   └── Location Setup
│   ├── Verification (Manual Review)
│   └── Login
│
├── HOME DASHBOARD (Default View)
│   ├── Revenue Recovered (HERO)
│   │   ├── ₹ Amount (large)
│   │   ├── Week comparison
│   │   └── "Money saved from waste"
│   │
│   ├── Quick Stats
│   │   ├── Deals Posted
│   │   ├── Deals Claimed
│   │   └── Conversion Rate
│   │
│   └── Quick Actions
│       ├── WASTE-NOT BUTTON (Prominent)
│       ├── Create Deal
│       └── Scan Coupon
│
├── CREATE DEAL
│   ├── Deal Type Selection
│   │   ├── Flash Deal
│   │   └── Waste-Not (Surplus)
│   │
│   ├── Deal Form
│   │   ├── Title
│   │   ├── Description
│   │   ├── Photo (optional)
│   │   ├── Original Price
│   │   ├── Discount (% or ₹)
│   │   ├── Quantity
│   │   ├── Start Time
│   │   └── End Time
│   │
│   ├── Templates (Pre-filled)
│   │   ├── "Lunch Special"
│   │   ├── "End of Day Surplus"
│   │   └── "Happy Hour"
│   │
│   └── Preview + Publish
│
├── WASTE-NOT FLOW (Simplified)
│   ├── What item? (Free text)
│   ├── How many left? (Number picker)
│   ├── Discount tier (40%/50%/60%)
│   ├── Valid until? (Quick time picker)
│   └── POST NOW (Single tap publish)
│
├── MY DEALS (Tab)
│   ├── Active Deals
│   │   ├── Deal cards with live stats
│   │   └── Pause/End actions
│   ├── Ended Deals
│   └── Draft Deals
│
├── SCANNER (Tab)
│   ├── Camera View
│   ├── Scan QR Code
│   ├── Manual Code Entry (fallback)
│   └── Validation Result
│       ├── Success (visual + audio)
│       └── Error (reason displayed)
│
├── ANALYTICS (Tab)
│   ├── Revenue Recovered
│   │   ├── Weekly view
│   │   └── Monthly view
│   │
│   ├── Deal Performance
│   │   ├── Total Posted
│   │   ├── Total Claimed
│   │   └── Best Performing
│   │
│   └── Claims Timeline
│       └── When students claim most
│
└── SETTINGS
    ├── Business Profile
    ├── Operating Hours
    ├── Notification Preferences
    └── Help/Support
```

---

## 1.2 User Flows

### Flow 1: Sofia - Discover and Claim a Deal (Happy Path)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     STUDENT: DISCOVER & CLAIM DEAL                          │
│                            (Happy Path)                                      │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────┐
    │  START  │
    │(Logged  │
    │  In)    │
    └────┬────┘
         │
         ▼
    ┌─────────────────┐
    │  DISCOVERY      │
    │  (Map View)     │
    │                 │
    │  Location auto- │
    │  detected       │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐     ┌─────────────────┐
    │  See deal pins  │────►│  Apply filters  │
    │  on map         │     │  (5 min walk)   │
    └────────┬────────┘     └────────┬────────┘
             │                       │
             │◄──────────────────────┘
             │
             ▼
    ┌─────────────────┐
    │  Tap deal pin   │
    │  or card        │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  DEAL DETAILS   │
    │                 │
    │  • See price    │
    │  • See timer    │
    │  • See photos   │
    │  • See distance │
    └────────┬────────┘
             │
             ▼
    ◇ Decision: Claim?
    │
    ├─── No ───► [Back to Discovery]
    │
    └─── Yes
             │
             ▼
    ┌─────────────────┐
    │  CLAIM BUTTON   │
    │                 │
    │  Confirm modal: │
    │  "Claim this    │
    │   deal?"        │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  PROCESSING     │
    │  (1-2 seconds)  │
    │                 │
    │  • Check qty    │
    │  • Check limits │
    │  • Generate QR  │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  SUCCESS!       │
    │                 │
    │  Coupon created │
    │  Timer starts   │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  COUPON SCREEN  │
    │                 │
    │  • QR Code      │
    │  • Backup code  │
    │  • 2hr timer    │
    │  • Directions   │
    └────────┬────────┘
             │
             ▼
    [Student walks to establishment]
             │
             ▼
    ┌─────────────────┐
    │  SHOW COUPON    │
    │  TO VENDOR      │
    │                 │
    │  Vendor scans   │
    │  QR code        │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  REDEEMED!      │
    │                 │
    │  Status: Used   │
    │  Savings added  │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  VERIFY PROMPT  │
    │                 │
    │  "Help others!  │
    │   Post a photo" │
    │                 │
    │  [Later] [Now]  │
    └────────┬────────┘
             │
    ┌────────┴────────┐
    │                 │
    ▼                 ▼
[Skip]          ┌─────────────────┐
    │           │  TAKE PHOTO     │
    │           │                 │
    │           │  Camera opens   │
    │           └────────┬────────┘
    │                    │
    │                    ▼
    │           ┌─────────────────┐
    │           │  SUBMIT         │
    │           │                 │
    │           │  +10 points!    │
    │           └────────┬────────┘
    │                    │
    └────────────────────┘
             │
             ▼
    ┌─────────┐
    │   END   │
    └─────────┘
```

### Flow 2: Rajesh - Post Waste-Not Deal (Happy Path)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     VENDOR: POST WASTE-NOT DEAL                              │
│                            (Happy Path)                                      │
│                                                                              │
│   DESIGN GOAL: Maximum 3 taps to publish a deal                             │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │  VENDOR HOME    │
    │                 │
    │  It's 4:30 PM   │
    │  Rajesh has     │
    │  surplus food   │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────────────────────┐
    │  ┌───────────────────────────┐  │
    │  │                           │  │
    │  │    🍲 WASTE-NOT          │  │
    │  │    Post Surplus Deal     │  │
    │  │                           │  │
    │  │    [LARGE TAP TARGET]    │  │
    │  │                           │  │
    │  └───────────────────────────┘  │
    │                                 │
    │  Big, obvious button on home    │
    └────────────┬────────────────────┘
                 │
                 │ TAP 1
                 ▼
    ┌─────────────────────────────────┐
    │  WASTE-NOT QUICK FORM           │
    │                                 │
    │  What's left over?              │
    │  ┌─────────────────────────┐    │
    │  │ 10 Chicken Biryanis    │    │
    │  └─────────────────────────┘    │
    │                                 │
    │  How many?                      │
    │  [ - ]  10  [ + ]               │
    │                                 │
    │  Pick discount:                 │
    │  ┌──────┐┌──────┐┌──────┐       │
    │  │ 40% ││ 50% ││ 60% │       │
    │  └──────┘└──────┘└──────┘       │
    │            ▲                    │
    │            └── Selected         │
    │                                 │
    │  Valid until: [6:00 PM ▼]       │
    │  (Defaults to 2 hours)          │
    │                                 │
    └────────────┬────────────────────┘
                 │
                 │ Fill quickly (30 seconds)
                 ▼
    ┌─────────────────────────────────┐
    │  PREVIEW                        │
    │  ┌─────────────────────────┐    │
    │  │ 🍲 Chicken Biryani     │    │
    │  │ ₹180 → ₹90 (50% OFF)   │    │
    │  │ 10 left • Until 6 PM   │    │
    │  │ 🏷️ WASTE-NOT DEAL      │    │
    │  └─────────────────────────┘    │
    │                                 │
    │  ┌─────────────────────────┐    │
    │  │     POST NOW            │    │
    │  └─────────────────────────┘    │
    └────────────┬────────────────────┘
                 │
                 │ TAP 2 (or TAP 3 if counted)
                 ▼
    ┌─────────────────────────────────┐
    │  ✓ DEAL POSTED!                 │
    │                                 │
    │  "Students nearby are being     │
    │   notified now"                 │
    │                                 │
    │  ┌─────────────────────────┐    │
    │  │ View Active Deals      │    │
    │  └─────────────────────────┘    │
    │                                 │
    │  ┌─────────────────────────┐    │
    │  │ Post Another           │    │
    │  └─────────────────────────┘    │
    └────────────┬────────────────────┘
                 │
                 ▼
    ┌─────────┐
    │   END   │
    └─────────┘


TOTAL TIME: Under 1 minute
TOTAL TAPS: 3-4 maximum
```

### Flow 3: Rajesh - Validate Student Coupon (Happy Path)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     VENDOR: VALIDATE COUPON                                  │
│                            (Happy Path)                                      │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │  VENDOR HOME    │
    │  or             │
    │  BOTTOM NAV     │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  TAP SCAN       │
    │  (Tab or button)│
    └────────┬────────┘
             │
             ▼
    ┌─────────────────────────────────┐
    │  SCANNER VIEW                   │
    │                                 │
    │  ┌─────────────────────────┐    │
    │  │                         │    │
    │  │    [ Camera viewfinder ]│    │
    │  │                         │    │
    │  │    Point at QR code     │    │
    │  │                         │    │
    │  └─────────────────────────┘    │
    │                                 │
    │  ─────────────────────────────  │
    │  Can't scan? Enter code:        │
    │  ┌─────────────────────────┐    │
    │  │ _ _ _ _ _ _             │    │
    │  └─────────────────────────┘    │
    └────────────┬────────────────────┘
                 │
                 │ Student shows QR
                 │ Auto-scan (< 2 seconds)
                 ▼
    ┌─────────────────────────────────┐
    │  VALIDATING...                  │
    │                                 │
    │  (Brief spinner)                │
    └────────────┬────────────────────┘
                 │
                 ▼
    ┌─────────────────────────────────┐
    │                                 │
    │         ✓ VALID!                │
    │                                 │
    │  (Large green checkmark)        │
    │  (Success sound: "ding!")       │
    │                                 │
    │  ─────────────────────────────  │
    │                                 │
    │  Deal: Chicken Biryani          │
    │  Discount: 50% (₹90 off)        │
    │  Final Price: ₹90               │
    │                                 │
    │  ─────────────────────────────  │
    │                                 │
    │  ┌─────────────────────────┐    │
    │  │      DONE               │    │
    │  └─────────────────────────┘    │
    │                                 │
    └────────────┬────────────────────┘
                 │
                 ▼
    ┌─────────────────┐
    │  Back to Scan   │
    │  (Ready for     │
    │   next customer)│
    └─────────────────┘
```

---

## 1.3 States and Edge Cases

### Student App - Discovery Screen States

| State | Trigger | Visual Treatment | User Action |
|-------|---------|------------------|-------------|
| **Loading** | App opening, location acquiring | Map skeleton with pulsing pins placeholder; "Finding deals near you..." | Wait |
| **Empty - No Deals** | No active deals in radius | Map visible with user pin only; Illustration: "No deals right now"; "Check back soon or expand your search" | [Expand Radius] button |
| **Empty - Filters Too Narrow** | User filtered out all results | "No deals match your filters"; Filter chip highlighted | [Clear Filters] button |
| **Populated** | Deals available | Map with color-coded pins; List with deal cards | Browse, tap deal |
| **Error - Location Failed** | GPS unavailable | Prompt to enable location or enter address manually | [Enable Location] [Enter Address] |
| **Error - Network** | No connection | Cached deals (if any) with "Offline" badge; "Connect to see latest deals" | [Retry] when connection returns |
| **Real-time Update** | New deal posted | Subtle toast: "New deal nearby!"; Pin appears with bounce animation | Tap to view |

### Student App - Deal Details States

| State | Visual Treatment | User Action |
|-------|------------------|-------------|
| **Loading** | Skeleton with placeholder image, shimmer effect | Wait |
| **Full Deal Info** | All information displayed, CTA prominent | [Claim Deal] |
| **Low Stock** (< 5 left) | "Only X left!" badge in red; Urgency indicator | [Claim Deal] |
| **Ending Soon** (< 30 min) | Timer in red; "Ending soon" badge | [Claim Deal] |
| **Sold Out** | "Sold Out" overlay; Grayed CTA; "Get notified for similar" | [Find Similar] [Notify Me] |
| **Expired** | "Deal Ended" overlay; Historical info visible | [Back to Deals] |
| **User at Claim Limit** | CTA disabled; "You have 2 active claims" message | [View My Claims] |

### Student App - Coupon States

| State | Visual Treatment | User Action |
|-------|------------------|-------------|
| **Active** | QR Code large + clear; Countdown timer prominent; "Show this to redeem" | Present to vendor |
| **Expiring Soon** (< 15 min) | Timer in red; Pulsing animation; Push notification sent | Rush to redeem |
| **Used** | "Redeemed" stamp overlay; Grayed QR; Timestamp shown; Verify prompt | [Verify with Photo] |
| **Expired** | "Expired" overlay; Full gray treatment; "Deal missed" message | [Find New Deals] |
| **Offline Mode** | QR still displayed (cached); "Offline - code may not scan" warning | Present anyway, use alphanumeric backup |

### Vendor Portal - Scanner States

| State | Visual Treatment | Feedback |
|-------|------------------|----------|
| **Ready to Scan** | Camera viewfinder active; "Point at QR code" instruction | None |
| **Scanning** | Highlight when QR detected | Brief processing |
| **Success** | Large green checkmark; "VALID" text; Ding sound; Deal info shown | Clear confirmation |
| **Invalid Code** | Large red X; "INVALID" text; Error sound | Explain reason |
| **Already Used** | Red X; "ALREADY USED"; Timestamp of previous use | Clear error |
| **Expired Coupon** | Red X; "EXPIRED"; When it expired | Clear error |
| **Camera Blocked** | "Enable camera" message; Settings link | [Enable Camera] |

---

## 1.4 Error Paths Summary

### Student Errors

| Error | Handling |
|-------|----------|
| Deal Sold Out | Show modal with "Find Similar" option |
| Deal Expired | Screen updates with "Deal Ended" overlay |
| Claim Limit Reached | Show message with link to "View My Claims" |
| Location Denied | Allow manual campus selection |
| Network Error | Show cached data with "Offline" badge |
| Coupon Already Used | Show "Already redeemed" with timestamp |
| Coupon Expired | Show "Expired" status with "Find New Deals" CTA |

### Vendor Errors

| Error | Handling |
|-------|----------|
| Invalid QR Code | Red X with "Not recognized" message |
| Coupon Already Used | Show when it was used |
| Coupon Expired | Show when it expired |
| Network Error | Retry option + manual entry fallback |
| Deal Creation Fails | Save draft, show retry |

---

## 1.5 UX Assumptions (Require Validation)

| ID | Assumption | Validation Method |
|----|------------|-------------------|
| A1 | Students prefer map view over list view | A/B test default view |
| A2 | 2-hour coupon expiry is sufficient | Monitor expiry rate |
| A3 | Walk-time filter (5/10/15 min) matches mental model | User testing |
| A4 | "Waste-Not" branding doesn't seem like "bad food" | User interviews |
| A5 | Single large Waste-Not button is discoverable | Vendor observation |
| A6 | 3 discount tiers (40/50/60%) are sufficient | Vendor feedback |
| A7 | Push notifications drive engagement | Track open rates |
| A8 | Student-Verified photos drive trust | Compare conversion |

---

# PART 2: UI OUTPUTS

## 2.1 Screen Inventory

### Student App (35 screens)

| # | Screen Name | Description |
|---|-------------|-------------|
| 01 | Splash | Brand moment on launch |
| 02-04 | Onboarding 1-3 | Value proposition screens |
| 05 | Sign Up | Account creation |
| 06-10 | Verification Flow | Student verification options |
| 11 | Campus Select | Choose campus |
| 12 | Permissions | Location + notifications |
| 13 | Login | Returning user |
| 14 | Discovery - Map | Main map view |
| 15 | Discovery - List | Card list view |
| 16 | Filter Panel | Filter options |
| 17 | Search | Search interface |
| 18 | Deal Details | Full deal information |
| 19-21 | Claim Flow | Confirm, processing, success |
| 22-24 | Coupon States | Active, used, expired |
| 25-26 | Verify Flow | Photo capture, success |
| 27-28 | Claims | Active and history |
| 29-32 | Profile | User info, savings, favorites, settings |
| 33-35 | States | Empty, error, offline |

### Vendor Portal (18 screens)

| # | Screen Name | Description |
|---|-------------|-------------|
| V01-V03 | Onboarding | Login, signup, pending |
| V04 | Dashboard | Home with hero metric |
| V05-V07 | Waste-Not Flow | Form, preview, success |
| V08-V09 | Create Deal | Full form, preview |
| V10-V11 | My Deals | Active list, detail |
| V12-V14 | Scanner | Ready, success, errors |
| V15 | Analytics | Performance overview |
| V16-V18 | Settings | Profile, settings, empty state |

---

## 2.2 Wireframe Layouts (Key Screens)

### Student: Discovery - Map View

```
┌─────────────────────────────────────┐
│ ◀ [Location name     ]  🔍  [Filter]│  <- Header
├─────────────────────────────────────┤
│                                     │
│           ┌───┐                     │
│           │ 🟢│ Deal pin            │
│           └───┘                     │
│                     ┌───┐           │
│                     │ 🟠│           │  <- Map area
│        📍          └───┘           │  <- 📍 = User
│      (You)                          │  <- 🟢 = Flash
│                                     │  <- 🟠 = Waste-Not
│    ┌───┐                ┌───┐      │
│    │ 🟠│                │ 🟢│      │
│    └───┘                └───┘      │
│                                     │
├─────────────────────────────────────┤
│ [5 min] [10 min] [Waste-Not] [More] │  <- Filter chips
├─────────────────────────────────────┤
│ ┌─────────────────────────────────┐ │
│ │ 🍕 Pizza Place          5 min  │ │  <- Deal preview card
│ │ ₹200 → ₹100 (50% OFF)   3 left │ │
│ │ ⏱️ 45 min left  [View Deal →]  │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│   [🗺️ Map]         [📋 List]        │  <- View toggle
├─────────────────────────────────────┤
│  🏠 Home  │  🎫 Claims  │  👤 Profile │  <- Bottom nav
└─────────────────────────────────────┘
```

### Student: Deal Details

```
┌─────────────────────────────────────┐
│ ◀ Back                    [♡ Save] │
├─────────────────────────────────────┤
│ ┌─────────────────────────────────┐ │
│ │         [Hero Image]            │ │
│ │  ┌─────────────┐                │ │
│ │  │ 🏷️ WASTE-NOT │               │ │
│ │  └─────────────┘                │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│  Biryani House                      │
│  ✅ Student Verified (23 photos)    │
│  ─────────────────────────────────  │
│  Chicken Biryani                    │
│  Authentic Hyderabadi style         │
│                                     │
│  ┌─────────────────────────────────┐│
│  │  ₹180  →  ₹90                  ││
│  │  You Save ₹90 (50% OFF)        ││
│  └─────────────────────────────────┘│
│                                     │
│  ⏱️ Ends in: 00:45:23              │
│  📦 8 remaining                     │
│  🚶 8 minutes walk                  │
│  ─────────────────────────────────  │
│  📸 Student Photos                  │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
│  │ 📷  │ │ 📷  │ │ 📷  │ │ +20 │   │
│  └─────┘ └─────┘ └─────┘ └─────┘   │
│  ─────────────────────────────────  │
│  📍 Location                        │
│  ┌─────────────────────────────────┐│
│  │     [Mini Map Preview]          ││
│  │     [Get Directions →]          ││
│  └─────────────────────────────────┘│
├─────────────────────────────────────┤
│ ┌─────────────────────────────────┐ │
│ │         CLAIM THIS DEAL         │ │
│ │         (Save ₹90)              │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Student: Coupon - Active

```
┌─────────────────────────────────────┐
│ ◀ Back                              │
├─────────────────────────────────────┤
│           YOUR COUPON               │
│  ┌─────────────────────────────────┐│
│  │      ┌───────────────────┐     ││
│  │      │                   │     ││
│  │      │     [QR CODE]     │     ││
│  │      │                   │     ││
│  │      └───────────────────┘     ││
│  │      Code: ABC123              ││
│  └─────────────────────────────────┘│
│  ─────────────────────────────────  │
│  ⏱️ Valid for:                      │
│  ┌─────────────────────────────────┐│
│  │       01 : 45 : 32              ││
│  │       hr   min   sec            ││
│  └─────────────────────────────────┘│
│  ─────────────────────────────────  │
│  🍗 Chicken Biryani                 │
│  Biryani House                      │
│  ₹180 → ₹90 (50% OFF)              │
│  ─────────────────────────────────  │
│  📍 Get Directions                  │
│  🚶 8 minutes walk                  │
│  ─────────────────────────────────  │
│  💡 Show this screen to the         │
│     counter staff to redeem         │
│  ─────────────────────────────────  │
│  [Cancel Coupon]                    │
└─────────────────────────────────────┘
```

### Vendor: Dashboard

```
┌─────────────────────────────────────┐
│  Findr Business                  ⚙️ │
├─────────────────────────────────────┤
│  Good evening, Rajesh! ☀️           │
│  ┌─────────────────────────────────┐│
│  │  💰 REVENUE RECOVERED           ││
│  │     This Week                   ││
│  │     ₹ 4,250                    ││
│  │     ↑ 23% vs last week         ││
│  │  "Money you saved from waste"  ││
│  └─────────────────────────────────┘│
│  ┌─────────────────────────────────┐│
│  │    🍲 POST SURPLUS DEAL         ││
│  │    Have leftovers? Sell them!  ││
│  └─────────────────────────────────┘│
│  Quick Stats                        │
│  ┌──────────┐  ┌──────────┐         │
│  │ 12       │  │ 8        │         │
│  │ Deals    │  │ Claims   │         │
│  │ Posted   │  │ Today    │         │
│  └──────────┘  └──────────┘         │
│  ─────────────────────────────────  │
│  🔥 Active Now                      │
│  ┌─────────────────────────────────┐│
│  │ Chicken Biryani  │ 5/10 claimed││
│  │ 50% OFF          │ 45 min left ││
│  └─────────────────────────────────┘│
├─────────────────────────────────────┤
│  🏠 Home │ ➕ Deals │ 📷 Scan │ 📊 Stats │
└─────────────────────────────────────┘
```

### Vendor: Waste-Not Quick Form

```
┌─────────────────────────────────────┐
│ ✕ Cancel          Post Surplus Deal │
├─────────────────────────────────────┤
│  🍲 What do you have left over?     │
│  ┌─────────────────────────────────┐│
│  │ Chicken Biryani                 ││
│  └─────────────────────────────────┘│
│  ─────────────────────────────────  │
│  📦 How many portions?              │
│       [ - ]     10     [ + ]        │
│  ─────────────────────────────────  │
│  💰 What's the normal price?        │
│  ┌─────────────────────────────────┐│
│  │ ₹ 180                           ││
│  └─────────────────────────────────┘│
│  ─────────────────────────────────  │
│  🏷️ Pick your discount:             │
│  ┌────────┐ ┌────────┐ ┌────────┐   │
│  │  40%   │ │████████│ │  60%   │   │
│  │  OFF   │ │  50%   │ │  OFF   │   │
│  │ ₹108   │ │ ₹90    │ │ ₹72    │   │
│  └────────┘ └────────┘ └────────┘   │
│  ─────────────────────────────────  │
│  ⏱️ Valid until:                    │
│       [  6:00 PM  ▼  ]              │
│       (2 hours from now)            │
├─────────────────────────────────────┤
│ ┌─────────────────────────────────┐ │
│ │      PREVIEW & POST             │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Vendor: Scanner Success

```
┌─────────────────────────────────────┐
│             SCAN COUPON             │
├─────────────────────────────────────┤
│                                     │
│           ┌───────────┐             │
│           │           │             │
│           │     ✓     │             │
│           │           │             │
│           └───────────┘             │
│             VALID!                  │
│  ─────────────────────────────────  │
│  Deal: Chicken Biryani              │
│  Original: ₹180                     │
│  Discount: 50%                      │
│  ─────────────────────────────────  │
│  Charge customer: ₹90              │
│  ─────────────────────────────────  │
├─────────────────────────────────────┤
│ ┌─────────────────────────────────┐ │
│ │         SCAN NEXT               │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

---

## 2.3 Design System Recommendations

### Base Framework
- **Material Design 3 (M3)** - Familiar, excellent PWA support

### Color System

| Token | Hex | Usage |
|-------|-----|-------|
| **Primary** | #2E7D32 | CTAs, success, Flash deals |
| **Primary Dark** | #1B5E20 | Pressed states |
| **Secondary** | #E65100 | Waste-Not deals, urgency |
| **Secondary Light** | #FF8A65 | Highlights |
| **Surface** | #FFFFFF | Cards, backgrounds |
| **On Surface** | #1C1B1F | Primary text |
| **On Surface Variant** | #6B6B6B | Secondary text |
| **Error** | #D32F2F | Error states |
| **Success** | #2E7D32 | Valid states |

### Typography Scale

| Element | Size | Weight |
|---------|------|--------|
| Display (Hero Metric) | 48px | Bold |
| H1 (Screen Title) | 24px | Semi-bold |
| H2 (Section Header) | 20px | Semi-bold |
| H3 (Card Title) | 16px | Medium |
| Body | 14px | Regular |
| Body Small | 12px | Regular |
| Price (Deal) | 20px | Bold |
| Timer (Large) | 32px | Bold |

### Spacing Scale
4, 8, 12, 16, 24, 32, 48 (4px base unit)

### Key Design Tokens

| Token | Value |
|-------|-------|
| Border Radius (Cards) | 12px |
| Border Radius (Buttons) | 8px |
| Border Radius (Chips) | 16px |
| Min Touch Target | 48x48px |
| Content Margins | 16px |
| Card Gutters | 12px |
| Bottom Nav Height | 56px |

---

## 2.4 Component Inventory

### Student App Components

| Component | States | Priority |
|-----------|--------|----------|
| Deal Card | Default, Low Stock, Ending Soon, Sold Out | P0 |
| Deal Pin (Map) | Flash (green), Waste-Not (orange), Cluster | P0 |
| Timer Badge | Normal, Urgent (red) | P0 |
| Walk Distance Badge | Standard | P0 |
| Student Verified Badge | Standard | P0 |
| Price Display | Standard | P0 |
| QR Coupon Display | Active, Used, Expired | P0 |
| Filter Chip | Selected, Unselected | P0 |
| Bottom Navigation | 3 items | P0 |
| Empty State | Various contexts | P1 |
| Error State | Various contexts | P1 |
| Loading Skeleton | Card, List, Details | P1 |

### Vendor Portal Components

| Component | States | Priority |
|-----------|--------|----------|
| Hero Metric Card | Standard | P0 |
| Waste-Not Button | Default, Pressed | P0 |
| Discount Tier Selector | Unselected, Selected | P0 |
| Quantity Stepper | Standard | P0 |
| Scanner Viewfinder | Ready, Success, Error | P0 |
| Validation Result | Valid (green), Invalid (red) | P0 |
| Active Deal Card | Active, Paused, Ending | P0 |
| Bottom Navigation | 4 items | P0 |

---

## 2.5 Interaction Notes

### Micro-interactions

| Interaction | Behavior |
|-------------|----------|
| Deal card tap | Scale down (0.98) on press |
| Claim button | Ripple effect, disable during processing |
| Coupon screen | Increase brightness to maximum |
| QR scan success | Green flash, "ding" sound, checkmark animation |
| QR scan error | Red flash, error sound, shake animation |
| Timer urgent | Pulsing animation for last 5 minutes |
| New deal on map | Pin bounce animation |

### Haptic Feedback

| Event | Type |
|-------|------|
| Button press | Light impact |
| Claim success | Success notification |
| Scan success | Success notification |
| Scan error | Error notification |

---

## 2.6 Accessibility (WCAG 2.1 AA)

| Requirement | Implementation |
|-------------|----------------|
| Color Contrast | Min 4.5:1 for body, 3:1 for large text |
| Touch Targets | Min 48x48px |
| Focus States | 2px outline for keyboard nav |
| Screen Reader | Alt text, accessible names, live regions |
| Motion | Respect prefers-reduced-motion |
| Text Scaling | Support up to 200% |

---

## 2.7 Figma File Structure

```
Findr_Design_v1
├── 📄 Cover
├── 📄 Design System (Colors, Typography, Spacing)
├── 📄 Components
│   ├── Buttons
│   ├── Cards (Deal, Coupon, Stat)
│   ├── Badges & Chips
│   ├── Navigation
│   ├── Forms
│   ├── Feedback
│   ├── Map Elements
│   └── QR/Scanner
├── 📄 Student App - Onboarding (13 screens)
├── 📄 Student App - Discovery (4 screens + states)
├── 📄 Student App - Deal Flow (8 screens + states)
├── 📄 Student App - Coupon (6 screens)
├── 📄 Student App - Profile (6 screens)
├── 📄 Student App - States (3 screens)
├── 📄 Vendor Portal - Onboarding (3 screens)
├── 📄 Vendor Portal - Dashboard (2 screens)
├── 📄 Vendor Portal - Deal Creation (5 screens)
├── 📄 Vendor Portal - Management (3 screens)
├── 📄 Vendor Portal - Scanner (4 screens)
├── 📄 Vendor Portal - Analytics (1 screen)
├── 📄 Admin/Investor Dashboard (1 screen - Desktop)
├── 📄 User Flows (4 flows)
└── 📄 Prototype (Student + Vendor paths)
```

---

## 2.8 Admin/Investor Dashboard (Desktop - Web)

### Purpose
Dashboard for team members, stakeholders, and investors to monitor platform health, track North Star metrics, and view business KPIs.

### Information Architecture

```
FINDR ADMIN DASHBOARD (Desktop Web)
│
├── HEADER
│   ├── Findr Logo
│   ├── Dashboard title: "Campus Food Health"
│   ├── Date range selector (Today / This Week / This Month / Custom)
│   └── Export / Share button
│
├── NORTH STAR HERO SECTION
│   ├── Primary Metric Card (Large)
│   │   ├── "Deals Successfully Claimed"
│   │   ├── Large number: "1,247"
│   │   ├── Period: "This Week"
│   │   ├── Trend: "↑ 18% vs last week"
│   │   └── Mini sparkline chart
│   │
│   └── Four Supporting Metric Cards (Medium)
│       ├── Active Students: "423"
│       ├── Active Establishments: "28"
│       ├── Total Student Savings: "₹87,450"
│       └── Revenue Recovered: "₹1.2L"
│
├── PULSE MAP SECTION
│   ├── "Real-Time Campus Pulse" title
│   ├── Interactive campus map showing:
│   │   ├── Green dots: Active Flash Deals
│   │   ├── Orange dots: Active Waste-Not Deals
│   │   └── Dot size: Remaining quantity
│   └── Legend explaining color coding
│
├── METRICS GRID (4 columns)
│   │
│   ├── ACQUISITION METRICS
│   │   ├── Students Registered: 412 / 500 target
│   │   ├── Establishments Onboarded: 28 / 30 target
│   │   ├── Verification Rate: 76%
│   │   └── CAC: ₹42
│   │
│   ├── ENGAGEMENT METRICS
│   │   ├── DAU/MAU Ratio: 34%
│   │   ├── Deals Viewed/Session: 6.2
│   │   ├── Claim Rate: 17%
│   │   ├── Time to Claim: 1.4 hours
│   │   └── Verifications/Week: 67
│   │
│   ├── RETENTION METRICS
│   │   ├── D7 Retention: 43%
│   │   ├── D30 Retention: 27%
│   │   ├── Claims/User/Month: 3.8
│   │   └── Vendor Churn: 8%
│   │
│   └── BUSINESS & IMPACT METRICS
│       ├── Revenue Recovered: ₹1.2L
│       ├── Meals Saved: 892
│       ├── Food Not Wasted: ~178 kg
│       ├── Student NPS: +48
│       └── Vendor NPS: +52
│
├── CHARTS SECTION (2 columns)
│   │
│   ├── LEFT: Waste Diverted Over Time
│   │   ├── Line chart showing trend
│   │   ├── Monthly comparison
│   │   └── Total impact in ₹ and kg
│   │
│   └── RIGHT: Claims by Hour
│       ├── Bar chart showing peak times
│       ├── Lunch peak (12-1 PM)
│       └── Dinner peak (7-9 PM)
│
└── FOOTER
    ├── Last updated timestamp
    └── Data refresh indicator
```

### Wireframe Layout (Desktop 1440px)

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│  🍽️ Findr                    Campus Food Health                [This Week ▼] [⬇️]  │
├──────────────────────────────────────────────────────────────────────────────────┤
│                                                                                   │
│  ┌───────────────────────────────────────┐  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ │
│  │         ⭐ NORTH STAR METRIC          │  │Active│ │Active│ │Stud  │ │Rev   │ │
│  │                                       │  │Studs │ │Estab │ │Saved │ │Recov │ │
│  │       Deals Claimed This Week        │  │      │ │      │ │      │ │      │ │
│  │               1,247                  │  │ 423  │ │  28  │ │₹87K  │ │₹1.2L │ │
│  │          ↑ 18% vs last week          │  │      │ │      │ │      │ │      │ │
│  │          ▁▂▃▄▅▆▇█ (sparkline)        │  │↑12%  │ │↑2    │ │↑23%  │ │↑15%  │ │
│  └───────────────────────────────────────┘  └──────┘ └──────┘ └──────┘ └──────┘ │
│                                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────────┐  │
│  │  📍 Real-Time Campus Pulse                                                  │  │
│  │  ┌────────────────────────────────────────────────────────────────────────┐│  │
│  │  │                                                                        ││  │
│  │  │          🟢      🟢                 🟠                                  ││  │
│  │  │                           🟢                  🟠                       ││  │
│  │  │     🟠              [CAMPUS MAP]                     🟢                ││  │
│  │  │                  🟢                        🟢                          ││  │
│  │  │              🟠                                                        ││  │
│  │  │                                                                        ││  │
│  │  └────────────────────────────────────────────────────────────────────────┘│  │
│  │  Legend: 🟢 Flash Deal  🟠 Waste-Not  (Size = Quantity Remaining)         │  │
│  └────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                   │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ │
│  │  ACQUISITION    │ │  ENGAGEMENT     │ │  RETENTION      │ │  BIZ & IMPACT   │ │
│  │─────────────────│ │─────────────────│ │─────────────────│ │─────────────────│ │
│  │ Students  412   │ │ DAU/MAU   34%   │ │ D7 Ret    43%   │ │ RevRecov ₹1.2L  │ │
│  │ Vendors    28   │ │ Views    6.2    │ │ D30 Ret   27%   │ │ Meals     892   │ │
│  │ Verify    76%   │ │ Claim    17%    │ │ Claims   3.8    │ │ Food kg   178   │ │
│  │ CAC      ₹42    │ │ Verif/wk  67    │ │ Churn     8%    │ │ NPS   +48/+52   │ │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘ └─────────────────┘ │
│                                                                                   │
│  ┌──────────────────────────────────────┐ ┌──────────────────────────────────────┐│
│  │  📈 Waste Diverted Over Time         │ │  ⏰ Claims by Hour of Day            ││
│  │  ┌────────────────────────────────┐  │ │  ┌────────────────────────────────┐  ││
│  │  │           ╱╲    ╱╲             │  │ │  │    ▄▄                          │  ││
│  │  │      ╱╲  ╱  ╲  ╱  ╲           │  │ │  │    ██      ▄▄                  │  ││
│  │  │  ╱╲╱  ╲╱    ╲╱    ╲          │  │ │  │    ██  ▄▄  ██  ▄▄  ██▄▄      │  ││
│  │  │  Jan Feb Mar Apr May Jun Jul  │  │ │  │    ██  ██  ██  ██  ████      │  ││
│  │  └────────────────────────────────┘  │ │  │  8 10 12 14 16 18 20 22      │  ││
│  │  Total: ₹1.2L saved | 240 kg diverted│ │  │  Peak: 12-1 PM (Lunch Rush)     │  ││
│  └──────────────────────────────────────┘ └──────────────────────────────────────┘│
│                                                                                   │
│  ────────────────────────────────────────────────────────────────────────────────│
│  Last updated: Feb 9, 2026 6:45 PM IST  •  Auto-refresh: 5 min  •  ⟳ Refresh Now │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### Design Specifications

| Element | Specification |
|---------|--------------|
| **Layout** | 1440px desktop, 12-column grid, 24px gutters |
| **North Star Card** | Prominent, 40% width, elevated with subtle shadow |
| **Secondary Metrics** | Four equal cards, 15% width each (Students, Establishments, Student Savings, Revenue Recovered) |
| **Map Section** | Interactive, 100% width, 400px height |
| **Metrics Grid** | 4 equal columns (Acquisition, Engagement, Retention, Business & Impact) |
| **Charts** | 2 columns, 50% width each, 300px height |

### Color Coding

| Element | Color | Meaning |
|---------|-------|---------|
| North Star | Primary Green (#2E7D32) | Core success metric |
| Positive Trends | Green | Growth, improvement |
| Negative Trends | Red (#D32F2F) | Decline, needs attention |
| Flash Deals (Map) | Green | Standard deals |
| Waste-Not (Map) | Orange (#E65100) | Surplus deals |
| Target Met | Green badge | On track |
| Target At Risk | Yellow badge | Needs attention |

---

# PART 3: OPEN QUESTIONS

| # | Question | Suggested Default |
|---|----------|-------------------|
| 1 | Exact radius for campus deals? | 2km |
| 2 | Can students browse before verification? | Yes, but can't claim |
| 3 | Repeated no-show handling? | Warn at 3, suspend at 5 |
| 4 | Can vendors cancel deals with active claims? | Yes, with notification |
| 5 | Max active deals per vendor? | Unlimited in MVP |
| 6 | Minimum discount percentage? | 20% suggested |
| 7 | How long to display verification photos? | 30 days |
| 8 | Photo moderation process? | Auto-publish with report flag |
| 9 | Show student names to vendors? | No - privacy |
| 10 | What analytics shared with vendors? | Aggregated only |

---

# SUMMARY

## Deliverables Created

**UX Outputs:**
- Complete information architecture (Student + Vendor)
- 3 detailed user flows (Happy paths)
- All screen states documented
- Error path handling
- 8 UX assumptions for validation
- Edge cases checklist

**UI Outputs:**
- 53 screen specifications (35 student + 18 vendor)
- Key wireframe layouts
- Component inventory with states
- Design system recommendations
- Interaction patterns
- Accessibility specifications
- Figma file structure

**Design Principles Applied:**
1. **Sofia-first** - Discovery-focused, urgency-driven
2. **Rajesh-friendly** - Max 3 taps, large touch targets
3. **Trust-building** - Student-Verified photos prominent
4. **Real-time urgency** - Countdown timers everywhere
5. **Accessible** - WCAG 2.1 AA compliant

---

**Ready for Figma implementation and developer handoff.**
