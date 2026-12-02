# Post-Checkout Bill Splitting for Zomato Group Ordering (BA Case Study)

An independent **Business Analyst concept proposal** designing an in-app, post-checkout bill-splitting workflow for **Zomato Group Ordering**—built around India's post-October 2025 NPCI UPI regulatory rules, exact integer-paise calculation logic, edge-case handling, Given/When/Then user stories, and pilot KPIs.

* **[Read the Full 7-Page Case Study (PDF)](Zomato_Bill_Splitting_Case_Study.pdf)**
* **[Read the 1-Page Executive Summary (PDF)](Project%201%20Summary%20-%20Zomato%20Post-Checkout%20Bill%20Splitting.pdf)**

> *Disclaimer: Independent portfolio concept proposal based on publicly available secondary research and direct in-app observation (December 2026). Not affiliated with or endorsed by Zomato or Eternal Ltd.*

## The Business Problem
Zomato's Group Ordering lets a host share a cart link with up to **50 friends or colleagues**, but only the host can check out and pay for the entire bill. Without a built-in post-checkout delivery split—even after Eternal's sister app **District by Zomato** launched Splitpay for dine-in bills (June 2026)—hosts manually calculate items, GST, fees, and promo discounts and chase participants over WhatsApp and UPI, creating **"host hesitation."**

## Proposed Solution & Regulatory Design
* **Push-Based UPI Intent (NPCI Compliant):** Because NPCI discontinued UPI P2P collect requests effective **1 October 2025**, Zomato cannot fire pull-based collect requests on a host's behalf. Push-based **UPI Intent** pre-fills the host's verified UPI ID (VPA), exact amount, and order note inside GPay, PhonePe, or Paytm—keeping Zomato compliant, non-custodial (no escrow), and adding zero delay before restaurant confirmation.
* **2-Step Settlement Tracker:** Participants tap **"I've Paid"** (`Pending` -> `Awaiting Confirmation`), and the host verifies their bank app and taps **"Confirm"** (`Paid`) or **"Not Received"** (`Rejected`, prompting retry), or uses **"Mark as Paid"** for cash/direct transfers.
* **Exact Integer-Paise Business Rules:** Handles shared dishes (`+ Mark an item as shared`), deselected guests (**Treat Rule**), optional host fee absorption, even coupon/Zomato Gold deduction with an iterative **₹0 floor rule**, and **paise rounding down for friends** with any `₹0.01–₹0.02` remainder absorbed by the host (`₹0.00` reconciliation variance).

## Two-Screen Wireframe
![Split Group Order and Split Tracker Wireframe](Zomato.png)

## End-to-End Process Flow
![Post-Checkout Bill-Splitting Process Flow](Zomato%20Process%20flow.png)

## Worked Example Snapshot (Office Lunch — Treat Rule & Paise Rounding)
Four colleagues order lunch (`₹1,140` food + `₹100` taxes/fees - `₹120` coupon = **`₹1,120.00`** paid by Host Arjun). Priya (`₹240`) is unchecked for her birthday treat, splitting her items, fees, and discount across the 3 remaining payers:

| Participant | Item Cost | Shared Adjustments | Final Amount Owed | Status |
| :--- | ---: | ---: | ---: | :--- |
| **Arjun (Host)** | ₹300.00 | +₹73.34 *(incl. ₹0.01 rem.)* | **₹373.34** | Paid (Host) |
| **Rahul** | ₹250.00 | +₹73.33 | **₹323.33** | Pending |
| **Meera** | ₹350.00 | +₹73.33 | **₹423.33** | Pending |
| **Priya (Deselected)** | ₹240.00 | -₹240.00 *(Excluded)* | **₹0.00** | Excluded |
| **Total** | **₹1,140.00** | **-₹20.00** | **₹1,120.00** | Exact Match |

## What's Inside the Case Study
1. **Business Problem & Stakeholder Impact** (explicitly framing unmeasured assumptions as testable hypotheses)
2. **Post-Checkout Workflow & NPCI Regulatory Rationale** (push-based UPI Intent vs. collect/escrow)
3. **End-to-End Process Flowchart & Two-Screen Wireframes**
4. **7-Step Calculation Logic & Worked Reconciliation Example**
5. **Given/When/Then User Stories & Acceptance Criteria**
6. **8 Edge Cases & Exception Handling Rules** (partial cancellations/net refunds, ₹0 floor, invalid VPA payee lookup, 24h reminder cap, zero-item guests)
7. **V1 Scope Boundaries & Pilot KPIs** (Feature Adoption Rate, 72h Settlement Completion Rate, 30d Repeat Group Orders, and Rejected Payment Rate guardrail)
