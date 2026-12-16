# Test cases — State transition table: cart and checkout lifecycle

**Traces to:** `requirements/L3-test-basis.md`, Story 3 (AC-3.4, AC-3.5); Lab 1 session rows 2, 10 and 22
**Build:** with-bugs · **Author:** _Tanyaradzwa Mrewa_ · **Reviewed by:** _Vimbainashe Aulyn Chidhau_
**Technique:** state transition testing · **Cases:** `CS-84` to `CS-91`

---

## Why cart and checkout, not the admin order lifecycle

Story 3 is the team's cart story, and AC-3.5 already ties the cart to checkout. Admin is in scope through Story 2, so the admin order-status lifecycle could also be modelled. Lab 1 row 22, where one status change altered other orders, is a strong lead for iteration 2. *(Delete this paragraph if the team chooses otherwise.)*

## States

| ID | State | How you recognise it |
|---|---|---|
| S1 | Empty cart | Cart page shows the empty-cart message and a total of 0 |
| S2 | Cart with items | Cart page lists one or more products |
| S3 | Checkout: sign-in step | Checkout step 2 (sign in) is shown |
| S4 | Checkout: billing address step | Checkout step 3 (address form) is shown |
| S5 | Checkout: payment step | Checkout step 4 (payment method) is shown |
| S6 | Order placed | Order confirmation with an invoice number is shown |

## Events

| ID | Event |
|---|---|
| E1 | Add a product to the cart |
| E2 | Remove the only remaining product (X button) |
| E3 | Proceed: the proceed / next-step control of the current page |
| E4 | Confirm payment |
| E5 | Return to the cart (cart icon in the navigation) |

## The table — every state–event cell

**Valid** transitions are shown as **→ target (T*n*)**. Every other cell is **invalid**: it says what *should* happen, and *(assumption)* marks cells where the basis is silent. Invalid cells chosen for testing are marked **I*n***.

| State \ Event | E1 Add product | E2 Remove only product | E3 Proceed | E4 Confirm payment | E5 Return to cart |
|---|---|---|---|---|---|
| **S1 Empty cart** | **→ S2 (T1)** | Invalid: nothing to remove, so no control is shown; state unchanged. | **Invalid (I1):** blocked; control unavailable or message shown; stays in S1. (AC-3.5) | Invalid: no payment control without checkout; stays in S1. If reached by URL, refused with no order created. *(assumption)* | Invalid / no-op: already in the cart; stays in S1. |
| **S2 Cart with items** | **→ S2 (T2)** (another product added, totals updated) | **→ S1 (T3)** (AC-3.5) | **→ S3 (T4)** | Invalid: payment is not reachable from the cart; stays in S2, no order. *(assumption)* | Invalid / no-op: already in the cart; stays in S2. |
| **S3 Sign-in step** | Invalid: no add control on checkout pages. Via another tab, the cart updates and checkout must show the new contents. *(assumption)* | Invalid: no remove control here. Via another tab, the cart becomes empty and checkout must not continue. *(assumption)* | **→ S4 (T5)** once signed in. **Invalid (I2)** while *not* signed in: blocked, stays in S3. *(assumption DT-1)* | Invalid: payment is not reachable before the address step; stays in S3. *(assumption)* | **→ S2 (T8)** (cart unchanged) *(assumption)* |
| **S4 Address step** | Invalid: as S3/E1. *(assumption)* | Invalid: as S3/E2. *(assumption)* | **→ S5 (T6)** when the address is valid; with an invalid address, stays in S4 with a message. | Invalid: payment is not reachable before the address is complete; stays in S4. *(assumption)* | **→ S2 (T9)** (cart unchanged) *(assumption)* |
| **S5 Payment step** | **Invalid (I3):** product added from another tab. The amount paid and the order must match the cart at the moment of confirmation, or the customer is sent back to review. *(assumption)* | **Invalid (I4):** only product removed from another tab. Confirming payment must be refused with no order created, and the customer is returned to the empty cart. *(assumption)* | Invalid / no-op: the only way forward is E4; stays in S5. | **→ S6 (T7)** | **→ S2 (T10)** (cart unchanged) *(assumption)* |
| **S6 Order placed** | **→ S2 (T11)** (new cart holding only the new product) | Invalid: the cart is empty after an order, so there is nothing to remove; state unchanged. | Invalid / no-op: nothing to proceed to; stays in S6, no second order. | **Invalid (I5):** confirming again (double-click, Back then Confirm) creates **no second order or invoice**; stays in S6. | **→ S1 (T12)** (ordered products no longer in the cart) *(assumption)* |

**Cells: 30** (6 states × 5 events). **Valid transitions: 12** (T1–T12, one cell each). **Invalid cells: 18.**
Two valid cells also carry a guarded invalid case: S3/E3 while not signed in (I2), and S4/E3 with an invalid address.
**Invalid transitions in the table: 20** (18 invalid cells + 2 guarded cases). This is the denominator for the coverage table.

## Coverage level chosen

- **All 12 valid transitions** (0-switch coverage of valid transitions). This is the minimum.
- **5 invalid transitions** chosen as the riskiest, because each one can lose money or create a wrong order:

| Invalid | Cell | Why it is risky | Case |
|---|---|---|---|
| I1 | S1 + E3 | Empty-cart checkout, AC-3.5 directly | CS-82 (decision table) |
| I2 | S3 + E3, not signed in | Order without an account (DT-1) | CS-90 |
| I3 | S5 + E1 | Charged amount differs from the order | CS-91 |
| I4 | S5 + E2 | Payment for an empty cart | CS-89 |
| I5 | S6 + E4 | Double order / double charge; Lab 1 row 10 saw payment pages behave oddly | CS-88 |

---

## Cases — valid transitions

### CS-84 — Full path from empty cart to order placed, then back to cart

- **Covers:** T1, T2, T4, T5, T6, T7, T12
- **Type:** valid
- **Preconditions:** Signed in as `customer@practicesoftwaretesting.com`. Cart is empty (S1).
- **Data:** Products: Combination Pliers, Claw Hammer. Payment method: Bank transfer (Lab 1 row 10: the only method seen reaching a confirmation). Use the account's saved billing address.
- **Steps:**
  1. Add Combination Pliers to the cart. *(T1)*
  2. Add Claw Hammer to the cart. *(T2)*
  3. Open the cart and click proceed-to-checkout. *(T4)*
  4. On the sign-in step, click proceed. *(T5)*
  5. On the address step, check the address is complete and click proceed. *(T6)*
  6. On the payment step, choose Bank transfer, fill the required fields and click Confirm. *(T7)*
  7. Click the cart icon. *(T12)*
- **Expected result:** After step 1 the cart lists one product; after step 2 it lists both, with the total equal to the sum of line totals. Steps 3–6 each reach the next checkout step. Step 6 shows an order confirmation with an invoice number. After step 7, the cart is empty and shows a total of 0. (AC-3.1, AC-3.5)

### CS-85 — Removing the only product empties the cart

- **Covers:** T3
- **Type:** valid
- **Preconditions:** Cart contains Combination Pliers × 1 only (S2).
- **Steps:**
  1. Open the cart.
  2. Click the remove (X) button for Combination Pliers.
- **Expected result:** The product row disappears. The cart shows the empty-cart message and a total of 0. (AC-3.4, AC-3.5)

### CS-86 — Leaving checkout at each step returns to an unchanged cart

- **Covers:** T8, T9, T10
- **Type:** valid
- **Preconditions:** Signed in. Cart contains Combination Pliers × 2. Note the cart total.
- **Steps:**
  1. Proceed to the sign-in step, then click the cart icon. *(T8)*
  2. Proceed to the address step, then click the cart icon. *(T9)*
  3. Proceed to the payment step, then click the cart icon. *(T10)*
- **Expected result:** After each of steps 1, 2 and 3, the cart page is shown with Combination Pliers × 2 and the same total as noted. Nothing is added, removed or ordered. *(Assumption: returning to the cart is allowed from every checkout step.)*

### CS-87 — After an order, adding a product starts a fresh cart

- **Covers:** T7, T11
- **Type:** valid
- **Preconditions:** Signed in. Cart contains Combination Pliers × 1.
- **Steps:**
  1. Complete checkout with Bank transfer, as in CS-84 steps 3–6.
  2. From the confirmation page, open Claw Hammer and add it to the cart.
  3. Open the cart.
- **Expected result:** The cart contains only Claw Hammer × 1. Combination Pliers from the placed order does not reappear. (T11)

## Cases — invalid transitions

### CS-88 — I5: confirming payment twice does not create a second order

- **Covers:** I5 (S6 + E4)
- **Type:** invalid
- **Preconditions:** Signed in. Cart contains Combination Pliers × 1. Open *My account → Invoices* in a second tab and note the number of invoices.
- **Steps:**
  1. Proceed through checkout to the payment step and choose Bank transfer.
  2. Double-click Confirm.
  3. When the confirmation shows, press the browser Back button and, if Confirm is visible, click it again.
  4. Refresh the Invoices tab and count the invoices.
- **Expected result:** Exactly **one** new invoice/order exists. The second confirm is ignored or refused. (I5)

### CS-89 — I4: the only product is removed in another tab while at payment

- **Covers:** I4 (S5 + E2)
- **Type:** invalid *(expected result is an assumption)*
- **Preconditions:** Signed in. Cart contains Combination Pliers × 1. Note the number of invoices.
- **Steps:**
  1. In tab A, proceed through checkout to the payment step and choose Bank transfer.
  2. In tab B, open the cart and remove Combination Pliers. **If removal does not work, mark this case blocked** with the removal defect number.
  3. In tab A, click Confirm.
- **Expected result:** No order is created and the invoice count is unchanged. The customer gets a message or is returned to the empty cart. (I4, AC-3.5)

### CS-90 — I2: proceeding past the sign-in step without signing in

- **Covers:** I2 (S3 + E3, not signed in)
- **Type:** invalid *(expected result is an assumption, DT-1)*
- **Preconditions:** Not signed in (private window). Cart contains Combination Pliers × 1.
- **Steps:**
  1. Open the cart and proceed to the sign-in step.
  2. Without signing in, try every visible control that could move forward: proceed button, step tabs at the top.
- **Expected result:** The address and payment steps are not reachable while signed out. The customer stays on the sign-in step. (I2)

### CS-91 — I3: a product is added in another tab while at payment

- **Covers:** I3 (S5 + E1)
- **Type:** invalid *(expected result is an assumption)*
- **Preconditions:** Signed in. Cart contains Combination Pliers × 1. Note its price.
- **Steps:**
  1. In tab A, proceed through checkout to the payment step and choose Bank transfer.
  2. In tab B, add Claw Hammer to the cart.
  3. In tab A, click Confirm.
  4. Open the new invoice under *My account → Invoices*.
- **Expected result:** The invoice lists the same products and total that the customer saw before confirming. Either the order holds only Combination Pliers, or the customer was shown the changed cart before paying. The invoice never holds a product or amount the customer did not see. (I3)

---

## Coverage

| Transition | Case |
|---|---|
| T1, T2, T4, T5, T6, T12 | CS-84 |
| T3 | CS-85 |
| T7 | CS-84, CS-87 |
| T8, T9, T10 | CS-86 |
| T11 | CS-87 |
| I1 | CS-82 |
| I2 | CS-90 |
| I3 | CS-91 |
| I4 | CS-89 |
| I5 | CS-88 |

**Valid transitions planned: 12 of 12. Invalid transitions planned: 5 of 20.**
