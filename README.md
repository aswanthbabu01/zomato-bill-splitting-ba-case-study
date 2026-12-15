# Post-Checkout Bill Splitting for Zomato Group Ordering (BA Case Study)

An independent **Business Analyst concept proposal** for adding in-app, post-checkout bill splitting to **Zomato Group Ordering**. It is built around India's post-October 2025 NPCI UPI rules, exact integer-paise calculation logic, edge-case handling, Given/When/Then user stories, and pilot KPIs.

**[Read the Full Case Study (PDF)](Zomato_Bill_Splitting_Case_Study.pdf)**

> **Disclaimer:** This is an independent portfolio concept proposal based on publicly available secondary research and direct in-app observation (December 2026). It isn't affiliated with or endorsed by Zomato or Eternal Ltd., and no internal Zomato data or primary user research was used.

## Business Problem

Zomato's Group Ordering lets a host share a cart link with up to **50 friends or colleagues** so everyone can add their own dishes, yet only the host can check out and pay for the entire bill. Without a native way to split delivery bills after checkout, hosts end up doing manual maths on items, GST, fees, and promo discounts and chasing everyone over WhatsApp and UPI, which creates **"host hesitation"** on larger office lunches and gatherings.

## Key Findings & Constraints

* **Delivery Product Gap:** Eternal's sister app **District by Zomato** launched Splitpay for dine-in bills in June 2026, showing clear interest in group bill splitting, yet Zomato delivery Group Ordering still has no built-in split flow.
* **NPCI Regulatory Constraint:** Effective **1 October 2025**, NPCI discontinued UPI P2P collect (pull) requests to curb payment fraud, so Zomato can't trigger pull-based payment requests on a host's behalf.
* **Checkout & Compliance Trade-Off:** Pre-checkout splitting risks delaying restaurant confirmation while waiting on slow payers, and holding user funds inside Zomato triggers escrow and payment-aggregator overhead.

## Recommended Solution

1. **Post-Checkout Push-Based UPI Intent:** Keep checkout single-payer, then show a **"Split Bill with Group"** option right after payment. Tapping **"Pay Now"** opens GPay, PhonePe, or Paytm via UPI Intent with the host's verified UPI ID (VPA), exact amount, and order note pre-filled.
2. **2-Step Settlement Tracker:** Because P2P UPI settles directly between bank accounts, participants tap **"I've Paid"** (`Pending` -> `Awaiting Confirmation`), and the host checks their bank app and taps **"Confirm"** (`Paid`), **"Not Received"** (`Rejected`, prompting a retry), or **"Mark as Paid"** for cash or direct transfers.
3. **Exact Integer-Paise Engine & Pilot Validation:** Run all split maths in integer paise (covering shared dishes, the **Treat Rule** for unchecked guests, optional host fee absorption, an iterative **₹0 coupon floor**, and host-absorbed `₹0.01-₹0.02` rounding remainders), then validate assumptions in a single-city A/B pilot tracking Feature Adoption, 72-Hour Settlement Completion, 30-Day Repeat Group Orders, and Rejected Payment Rate.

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
