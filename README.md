# Post-Checkout Bill Splitting for Zomato Group Ordering (BA Case Study)

An independent **Business Analyst concept proposal** for adding in-app, post-checkout bill splitting to **Zomato Group Ordering**. It is built around India's post-October 2025 NPCI UPI rules, exact integer-paise calculation logic, edge-case handling, Given/When/Then user stories, and pilot KPIs.

**[Read the Full Case Study (PDF)](Zomato_Bill_Splitting_Case_Study.pdf)**

> **Disclaimer:** This is an independent portfolio concept proposal based on publicly available secondary research and direct in-app observation (December 2026). It isn't affiliated with or endorsed by Zomato or Eternal Ltd., and no internal Zomato data or primary user research was used.

## Key Findings & Recommended Solution

* **Observed Product Gap:** Zomato's Group Ordering lets up to **50 friends or colleagues** add dishes to a shared cart, yet only the host can check out and pay. Even though Eternal's sister app **District by Zomato** launched Splitpay for dine-in bills in June 2026, delivery hosts still have to do manual maths on items, taxes, fees, and coupons and chase everyone over WhatsApp, creating **"host hesitation."**
* **Recommendation 1 (Post-Checkout Push-Based UPI Intent):** Keep checkout single-payer so restaurant confirmation isn't delayed, then let the host trigger a split immediately after payment. Because **NPCI discontinued UPI P2P collect requests from 1 October 2025**, use push-based **UPI Intent** (opening GPay, PhonePe, or Paytm with the host's verified VPA, exact amount, and order note pre-filled). That stays compliant and avoids escrow overhead.
* **Recommendation 2 (2-Step Settlement Tracker):** Because P2P UPI settles bank-to-bank outside Zomato, pair UPI Intent with a 2-step tracker: participants tap **"I've Paid"** (`Pending` -> `Awaiting Confirmation`), and the host taps **"Confirm"** (`Paid`), **"Not Received"** (`Rejected`, prompting a retry), or **"Mark as Paid"** for cash or direct transfers.
* **Recommendation 3 (Zero-Variance Integer-Paise Engine & Pilot Rollout):** Run all split maths in integer paise (handling shared dishes, the **Treat Rule** for unchecked guests, optional host fee coverage, an iterative **₹0 coupon floor**, and host-absorbed `₹0.01-₹0.02` rounding remainders), then validate core assumptions via a single-city A/B pilot tracking Feature Adoption, 72-Hour Settlement Completion, 30-Day Repeat Group Orders, and Rejected Payment Rate.

## Two-Screen Wireframe

![Split Group Order and Split Tracker Wireframe](Zomato.png)

## Worked Example (Office Lunch: Treat Rule & Paise Rounding)

Four colleagues order lunch (`₹1,140` food + `₹100` taxes/fees - `₹120` coupon = **`₹1,120.00`** paid by Host Arjun). Priya (`₹240`) is unchecked for her birthday treat, splitting her items, fees, and discount across the 3 remaining payers:

| Participant | Item Cost | Shared Adjustments | Final Amount Owed | Status |
| :--- | ---: | ---: | ---: | :--- |
| **Arjun (Host)** | ₹300.00 | +₹73.34 *(incl. ₹0.01 rem.)* | **₹373.34** | Paid (Host) |
| **Rahul** | ₹250.00 | +₹73.33 | **₹323.33** | Pending |
| **Meera** | ₹350.00 | +₹73.33 | **₹423.33** | Pending |
| **Priya (Deselected)** | ₹240.00 | -₹240.00 *(Excluded)* | **₹0.00** | Excluded |
| **Total** | **₹1,140.00** | **-₹20.00** | **₹1,120.00** | Exact Match |

## End-to-End Process Flow

![Post-Checkout Bill-Splitting Process Flow](Zomato%20Process%20flow.png)

## What's Inside the Full Case Study

1. **Business Problem & Stakeholder Impact:** Frames unmeasured assumptions as explicit hypotheses to test before rollout.
2. **Post-Checkout Workflow & NPCI Regulatory Rationale:** Explains why push-based UPI Intent beats pull-based collect requests and escrow setups.
3. **End-to-End Process Flowchart & Two-Screen Wireframes:** Maps the happy path, failed-transfer retries, and cash/direct overrides.
4. **Calculation Logic & Worked Reconciliation Example:** Shows exact integer-paise maths with zero reconciliation variance.
5. **Given/When/Then User Stories & Acceptance Criteria:** Covers the Treat Rule, optional host fee absorption, and 2-step UPI verification.
6. **8 Edge Cases & Exception Handling Rules:** Covers partial cancellations and net refunds, the ₹0 coupon floor, VPA payee-name lookup, the 24-hour reminder cap, and zero-item guests.
7. **V1 Scope Boundaries & Pilot KPIs:** Defines what stays out of V1 alongside the four pilot success and guardrail metrics.
