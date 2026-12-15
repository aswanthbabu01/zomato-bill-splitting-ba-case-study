# Post-Checkout Bill Splitting for Zomato Group Ordering (BA Case Study)

An independent **Business Analyst concept proposal** for adding in-app, post-checkout bill splitting to **Zomato Group Ordering**. It is built around India's post-October 2025 NPCI UPI rules, exact integer-paise calculation logic, edge-case handling, Given/When/Then user stories, and pilot KPIs.

**[Read the Full Case Study (PDF)](Zomato_Bill_Splitting_Case_Study.pdf)**

> **Disclaimer:** This is an independent portfolio concept proposal based on publicly available secondary research and direct in-app observation (December 2026). It isn't affiliated with or endorsed by Zomato or Eternal Ltd., and no internal Zomato data or primary user research was used.

## The Business Problem

Zomato's Group Ordering lets a host share a cart link with up to **50 friends or colleagues**, but only the host can check out and pay for the entire bill. Right now, there is no built-in way to split a delivery bill after checkout, even though Eternal's sister app **District by Zomato** launched Splitpay for dine-in bills in June 2026. Without a native option for delivery, hosts end up doing the maths themselves (items, GST, fees, and promo discounts) and chasing everyone over WhatsApp and UPI, which creates **"host hesitation."**

## Proposed Solution & Regulatory Design

* **Push-Based UPI Intent (NPCI Compliant):** Because NPCI discontinued UPI P2P collect requests from **1 October 2025**, Zomato can't trigger pull-based collect requests on a host's behalf. Push-based **UPI Intent** opens GPay, PhonePe, or Paytm with the host's verified UPI ID (VPA), exact amount, and order note already filled in. That keeps Zomato compliant, avoids escrow overhead, and adds zero delay before restaurant confirmation.
* **2-Step Settlement Tracker:** Participants tap **"I've Paid"** (`Pending` -> `Awaiting Confirmation`), and the host checks their bank app and taps **"Confirm"** (`Paid`) or **"Not Received"** (`Rejected`, prompting a retry). For cash or direct transfers, the host can tap **"Mark as Paid"** directly.
* **Exact Integer-Paise Business Rules:** Handles shared dishes (`+ Mark an item as shared`), deselected guests (**Treat Rule**), optional host fee absorption, even coupon/Zomato Gold deductions with an iterative **₹0 floor rule**, and **paise rounding down for friends** so the host absorbs any `₹0.01-₹0.02` remainder (`₹0.00` variance).

## Two-Screen Wireframe

![Split Group Order and Split Tracker Wireframe](Zomato.png)

## End-to-End Process Flow

![Post-Checkout Bill-Splitting Process Flow](Zomato%20Process%20flow.png)

## Worked Example (Office Lunch: Treat Rule & Paise Rounding)

Four colleagues order lunch (`₹1,140` food + `₹100` taxes/fees - `₹120` coupon = **`₹1,120.00`** paid by Host Arjun). Priya (`₹240`) is unchecked for her birthday treat, splitting her items, fees, and discount across the 3 remaining payers:

| Participant | Item Cost | Shared Adjustments | Final Amount Owed | Status |
| :--- | ---: | ---: | ---: | :--- |
| **Arjun (Host)** | ₹300.00 | +₹73.34 *(incl. ₹0.01 rem.)* | **₹373.34** | Paid (Host) |
| **Rahul** | ₹250.00 | +₹73.33 | **₹323.33** | Pending |
| **Meera** | ₹350.00 | +₹73.33 | **₹423.33** | Pending |
| **Priya (Deselected)** | ₹240.00 | -₹240.00 *(Excluded)* | **₹0.00** | Excluded |
| **Total** | **₹1,140.00** | **-₹20.00** | **₹1,120.00** | Exact Match |

## What's Inside the Case Study

1. **Business Problem & Stakeholder Impact:** Frames unmeasured assumptions as explicit hypotheses to validate before rollout.
2. **Post-Checkout Workflow & NPCI Regulatory Rationale:** Explains why push-based UPI Intent beats pull-based collect requests and escrow setups.
3. **End-to-End Process Flowchart & Two-Screen Wireframes:** Maps the happy path, failed-transfer retries, and cash/direct overrides.
4. **7-Step Calculation Logic & Worked Reconciliation Example:** Shows exact integer-paise maths with zero reconciliation variance.
5. **Given/When/Then User Stories & Acceptance Criteria:** Covers the Treat Rule, optional host fee absorption, and 2-step UPI verification.
6. **8 Edge Cases & Exception Handling Rules:** Covers partial cancellations and net refunds, the ₹0 coupon floor, VPA payee-name lookup, the 24-hour reminder cap, and zero-item guests.
7. **V1 Scope Boundaries & Pilot KPIs:** Defines what stays out of V1 plus Feature Adoption Rate, 72-Hour Settlement Completion Rate, 30-Day Repeat Group Orders, and the Rejected Payment Rate guardrail.
