# Test cases — Decision table: may checkout proceed?

**Traces to:** `requirements/L3-test-basis.md`, Story 3 (AC-3.3, AC-3.5, open question 12)  
**Build:** with-bugs · **Author:** (name) · **Reviewed by:** (name)  
**Technique:** Decision table testing · **Cases:** CS-80 to CS-83

## The rule in one sentence

A customer may move from the cart into checkout only when the cart contains at least one product; AC-3.5 says checkout cannot proceed from an empty cart, and AC-3.3 says an invalid quantity is never saved to the cart.

The table is filled from the test basis, not from the product. Where the basis says nothing, the cell is `?` and the gap is listed under Open questions.

## Conditions and actions

| ID | Condition (yes / no) |
| --- | --- |
| C1 | The cart contains at least one product |
| C2 | The customer is signed in |
| C3 | Every quantity saved in the cart is a positive whole number |

| ID | Action |
| --- | --- |
| A1 | The customer moves on to the next checkout step |
| A2 | Checkout is blocked: the proceed control is unavailable or an explanatory message is shown (open question 12) |
| A3 | The customer is asked to sign in before checkout continues |

## Full table — all 8 columns, before collapsing

| | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| C1 Cart not empty | Y | Y | Y | Y | N | N | N | N |
| C2 Signed in | Y | Y | N | N | Y | Y | N | N |
| C3 All quantities valid | Y | N | Y | N | Y | N | Y | N |
| A1 Next checkout step | X | — | ? | — | | — | | — |
| A2 Checkout blocked | | — | ? | — | X | — | X | — |
| A3 Asked to sign in | | — | ? | — | | — | | — |
| Feasible? | yes | infeasible | yes | infeasible | yes | infeasible | yes | infeasible |

`X` = the action happens · `?` = the basis does not say (open question) · `—` = column infeasible, so no actions apply

### Infeasible columns, with reasons

| Column | Why it cannot occur |
| --- | --- |
| R2, R4 | AC-3.3 says a zero, negative, fractional or blank quantity is rejected and the previously saved quantity is kept, so the cart can never hold an invalid quantity. This is an assumption about the product, not a fact about it, and Lab 1 row 6 suggests it may not hold. CS-83 checks it. |
| R6, R8 | An empty cart has no quantities, so “every saved quantity is valid” is vacuously true. C3 = N is a contradiction when C1 = N. |

### Where the basis is silent (R3)

The basis says nothing about whether checkout needs a signed-in customer. R3 is therefore filled with `?` and becomes open question DT-1 below. For the case, we record an assumption and test it.

## Collapsed table

- C2 makes no difference when C1 = N: R5 and R7 both lead to A2. They are merged into rule C.
- C3 is fixed by C1 once infeasible columns are set aside.
- R1 and R3 differ on C2 and their actions may differ (R3 is unknown), so they stay separate.

| | Rule A (= R1) | Rule B (= R3) | Rule C (= R5 + R7) |
| --- | :---: | :---: | :---: |
| C1 Cart not empty | Y | Y | N |
| C2 Signed in | Y | N | – |
| C3 All quantities valid | Y | Y | Y |
| A1 Next checkout step | X | assumed: after sign-in | |
| A2 Checkout blocked | | | X |
| A3 Asked to sign in | | assumed: X | |
| Case | CS-80 | CS-81 | CS-82 |

`–` = indifferent. Feasible rules: **3** (A, B, C). Infeasible columns kept: **4** (R2, R4, R6, R8).

## Open questions

| # | Question | What we assumed | Why it matters |
| --- | --- | --- | --- |
| DT-1 | Must a customer be signed in to check out, or is guest checkout allowed? | Checkout continues, but the customer is asked to sign in before the address step (A3, then A1). | Decides the expected result of CS-81. If guest checkout is intended, CS-81’s expected result is wrong. That would be a test-design finding, not a reason to edit the case. |
| DT-2 | Does a non-empty cart always allow checkout, or are there other blockers (out-of-stock product, minimum order value)? | No other blockers. | The basis only gives the negative rule (empty means blocked). Any hidden blocker would add a fourth condition. |
| DT-3 | How is checkout blocked: hidden button, disabled button or message? (Repeats L3 Q12.) | Any of these passes, as long as the customer cannot reach the next step. | Without this, “blocked” in CS-82 has to be judged loosely. |

## Cases

### CS-80 — Rule A: signed-in customer with a non-empty cart can proceed

**Covers:** Decision table rule A (R1)  
**Type:** Valid  
**Preconditions:** Signed in as `customer@practicesoftwaretesting.com`. Cart contains Combination Pliers × 1 and nothing else.  
**Data:** —

**Steps:**

1. Open the cart.
2. Click the proceed-to-checkout control.
3. If a sign-in step is shown, click its proceed control without changing anything.

**Expected result:** The customer reaches the billing address step and is not asked to sign in again. (Rule A, AC-3.5 by implication.)

### CS-81 — Rule B: customer who is not signed in, with a non-empty cart

**Covers:** Decision table rule B (R3)  
**Type:** Valid (expected result is an assumption, open question DT-1)  
**Preconditions:** Not signed in (open a private window). Cart contains Combination Pliers × 1.  
**Data:** —

**Steps:**

1. Open the cart.
2. Click the proceed-to-checkout control.
3. Observe the next screen. Do not sign in yet.
4. Sign in as `customer@practicesoftwaretesting.com` and continue.

**Expected result:** After step 2, the customer is asked to sign in and cannot reach the address step without signing in. After step 4, the cart still holds Combination Pliers × 1 and the customer reaches the billing address step. (Rule B, assumption DT-1.)

### CS-82 — Rule C: checkout is blocked when the cart is empty

**Covers:** Decision table rule C (R5 + R7); TC-3.5.3; state transition S1 + E3 (invalid)  
**Type:** Invalid  
**Preconditions:** Signed in as `customer@practicesoftwaretesting.com`. Cart contains Combination Pliers × 1.  
**Data:** —

**Steps:**

1. Open the cart and remove Combination Pliers with its remove (X) button.
2. Confirm the cart now shows as empty. If the product cannot be removed, mark this case blocked and note “removal defect, see CS-48 (cart file)”.
3. Look for a proceed-to-checkout control and try to use it.
4. Sign out, open the cart, and repeat step 3. This covers the merged column R7.

**Expected result:** In both step 3 and step 4, the customer cannot reach the sign-in, address or payment steps. The control is unavailable or a message explains that the cart is empty. (Rule C, AC-3.5, open questions 12 / DT-3.)

### CS-83 — Check the infeasibility assumption behind R2 / R4

**Covers:** Decision table columns R2 and R4 (marked infeasible); AC-3.3  
**Type:** Invalid (error guessing on a modelling assumption)  
**Preconditions:** Signed in as `customer@practicesoftwaretesting.com`. Cart contains Combination Pliers × 2.  
**Data:** Quantity = 0, then 1.5.

**Steps:**

1. In the cart, change the quantity to 0 and click outside the field.
2. Without refreshing, click the proceed-to-checkout control and continue as far as the payment step.
3. Note the quantity and total shown at the payment step.
4. Return to the cart, enter 1.5, and repeat steps 2–3.

**Expected result:** The invalid quantity is never saved. Checkout either refuses to proceed or continues with the previously saved quantity of 2. The quantity at the payment step is never 0 or 1.5. If an invalid quantity reaches the payment step, R2 is not actually infeasible in this build: file a defect and record the table as a test-design finding. (AC-3.3.)

## Coverage

| Rule / column | Status | Case |
| --- | --- | --- |
| Rule A (R1) | Feasible | CS-80 |
| Rule B (R3) | Feasible, assumption DT-1 | CS-81 |
| Rule C (R5 + R7) | Feasible | CS-82 |
| R2, R4 | Infeasible (AC-3.3), assumption checked | CS-83 |
| R6, R8 | Infeasible (contradiction) | — |

**Feasible rules:** 3 · **Cases:** 4
