# Execution report — iteration 1

Team: 06
Build: with-bugs
Dates: 19 Dec to 24 Dec 2026
Executed by: Tanaka Zindi CS-84–CS-91 · Tanyaradzwa Mrewa CS-01–CS-13 · Tinayeshe Mugwagwa CS-40–CS-49 (cart) and CS-80–CS-83 · Vimbainashe Aulyn Chidhau CS-40–CS-49 (qty)

## 1. Results

Two things we found while setting this up before running anything:

1. The files `3-shopping-cart-quantity.md` and `3-shopping-cart.md` both use the IDs CS-40 to CS-49. So ten case numbers belong to two different cases. We didn't renumber anything because we didn't want to break links from Lab 5. In this log we write them as (qty) or (cart) so you can tell which one is meant.
2. Story 2 (product information, TC-2.1.1 to TC-2.4.3) has no test cases at all. So those 10 conditions can't be run this iteration.

Also, the registration file header says CS-01 to CS-15 but only CS-01 to CS-13 actually exist. We didn't add fake cases, just noting it here.

Total suite: 49 cases (13 reg + 14 qty + 10 cart + 4 decision table + 8 state).

### Registration form — `test-cases/1-registration-form.md`

| Case | Condition | Result | Defect | Note |
|---|---|---|---|---|
| CS-01 | TC-1.1.1, TC-1.1.2 | [fill] | | |
| CS-02 | TC-1.1.1 | [fill] | | |
| CS-03 | TC-1.1.1 | [fill] | | |
| CS-04 | TC-1.2.1 | [fill] | | |
| CS-05 | TC-1.2.2 | [fill] | | |
| CS-06 | TC-1.2.2 | [fill] | | |
| CS-07 | TC-1.3.1, TC-1.3.2 | [fill] | | |
| CS-08 | TC-1.4.1 | [fill] | | |
| CS-09 | TC-1.4.2 | [fill] | | |
| CS-10 | TC-1.5.1, TC-1.5.2 | [fill] | | |
| CS-11 | TC-1.1.1 | [fill] | | |
| CS-12 | TC-1.1.1 | [fill] | | |
| CS-13 | TC-1.1.1 | [fill] | | |

### Shopping cart quantity — `test-cases/3-shopping-cart-quantity.md`

| Case | Condition | Result | Defect | Note |
|---|---|---|---|---|
| CS-40 (qty) | TC-3.1.1 | [fill] | | |
| CS-41 (qty) | TC-3.1.2 | [fill] | | |
| CS-42 (qty) | TC-3.1.3 | [fill] | | |
| CS-43 (qty) | TC-3.1.4 | [fill] | | |
| CS-44 (qty) | TC-3.2.1 | [fill] | | |
| CS-45 (qty) | TC-3.2.2 | [fill] | | |
| CS-46 (qty) | TC-3.2.3 | [fill] | | |
| CS-47 (qty) | TC-3.3.1 | [fill] | | |
| CS-48 (qty) | TC-3.3.2 | [fill] | | |
| CS-49 (qty) | TC-3.3.3 | [fill] | | |
| CS-50 | TC-3.3.4 | [fill] | | |
| CS-51 | TC-3.3.5 | [fill] | | |
| CS-52 | TC-3.3.6 | [fill] | | |
| CS-53 | TC-3.3.7 | [fill] | | |

### Shopping cart management — `test-cases/3-shopping-cart.md`

| Case | Condition | Result | Defect | Note |
|---|---|---|---|---|
| CS-40 (cart) | TC-3.1.1, TC-3.1.2, TC-3.1.3 | [fill] | | |
| CS-41 (cart) | TC-3.2.1, TC-3.2.2 | [fill] | | |
| CS-42 (cart) | TC-3.2.3, TC-3.3.1, TC-3.3.5–3.3.7 | [fill] | | |
| CS-43 (cart) | TC-3.3.2, TC-3.3.5–3.3.7 | [fill] | | |
| CS-44 (cart) | TC-3.3.3, TC-3.3.5–3.3.7 | [fill] | | |
| CS-45 (cart) | TC-3.3.4, TC-3.3.5–3.3.7 | [fill] | | |
| CS-46 (cart) | TC-3.1.1–3.1.4 | [fill] | | |
| CS-47 (cart) | TC-3.4.1, TC-3.4.2, TC-3.4.3 | [fill] | | |
| CS-48 (cart) | TC-3.4.1, TC-3.4.3, TC-3.5.1, TC-3.5.2 | [fill] | | |
| CS-49 (cart) | TC-3.5.3 | [fill] | | |

### Decision table — `test-cases/3-checkout-decision-table.md`

| Case | Condition | Result | Defect | Note |
|---|---|---|---|---|
| CS-80 | DT rule A | [fill] | | |
| CS-81 | DT rule B (assumption DT-1) | [fill] | | |
| CS-82 | DT rule C · TC-3.5.3 · invalid I1 | [fill] | | |
| CS-83 | DT R2/R4 infeasibility check | [fill] | | |

### State transitions — `test-cases/3-cart-checkout-states.md`

| Case | Condition | Result | Defect | Note |
|---|---|---|---|---|
| CS-84 | T1, T2, T4, T5, T6, T7, T12 | fail | #9 | Payment displayed as successful, but clicking Confirm produced no invoice or order confirmation. Both products remained in the cart. |
| CS-85 | T3 | fail | #10 | Clicking X beside the only cart item did not remove it. The cart remained unchanged, with no error or warning message. |
| CS-86 | T8, T9, T10 | pass | — | Returned to cart from sign-in, address and payment steps. Combination Pliers × 2 and the cart total remained unchanged. |
| CS-87 | T7, T11 | fail | #9 | Checkout did not display an order confirmation or invoice number (T7 failed). Combination Pliers remained in the cart and disappeared only after signing in again. T11 could not be tested because the order-placed state was never reached. |
| CS-88 | invalid I5 | blocked | #9 | Double-clicking Confirm left the user on the payment page. Invoice count remained 7 before and after. No order-confirmation state was reached, so duplicate-order prevention could not be tested. |
| CS-89 | invalid I4 | blocked | — | At the payment stage, duplicating the tab required signing in again. After signing in, the cart was empty. Could not remove the last item in the second tab while preserving the original checkout state, so I4 was not tested. |v
| CS-90 | invalid I2 | pass | — | Checkout required authentication. The unsigned-in customer could not proceed to the address or payment stages. |
| CS-91 | invalid I3 | blocked | — | Duplicating the checkout tab required signing in again. After signing in, the cart was empty. Could not add Claw Hammer to the original cart during payment, so I3 was not tested. |

Allowed results: pass, fail (needs defect #), blocked (say why), not run (say why).

## 2. Coverage

How we counted these so anyone can check:

- Conditions: count a TC if any case with that TC is pass or fail. Out of 40 total (10+10+20). Story 2 has no cases so max possible is 30/40.
- Cases executed: count of pass + fail out of 49.
- Decision table rules: A, B, C count if their case is pass/fail, out of 3.
- Valid transitions: T1–T12 count if the case covering them is pass/fail. If a case fails halfway, only count the transitions we actually reached and say which in the note. Out of 12.
- Invalid transitions: I1–I5 same rule. Out of 20 in the table (18 invalid cells + 2 guarded).

| Measure | Count | Of | % |
|---|---|---|---|
| Conditions executed | [fill] | 40 | [fill]% |
| Cases executed (pass+fail) | [fill] | 49 | [fill]% |
| DT rules exercised | [fill] | 3 | [fill]% |
| Valid transitions exercised | [fill] | 12 | [fill]% |
| Invalid transitions exercised | [fill] | 20 | [fill]% |

## 3. Defects found this iteration

| Issue | Title | Severity | Found by case |
|---|---|---|---|
| #9 | Checkout confirmation does not create an order or clear the cart | Major (proposed; verify issue severity) | CS-84 |
| #10 | Remove button does not remove the last item from the shopping cart | Major | CS-85 |

| | | | |

Found by designed cases: [2] · Found by noticing while in there: [0]

## 4. Against the exit criteria

From `plans/L4-iteration-1-plan.md` section 5.

| Criterion | Met? | Evidence |
|---|---|---|
| All planned test conditions (TC-1.x, TC-2.x, TC-3.x) executed at least once and logged in GitHub Issues. | not met | Story 2 (TC-2.1.1–2.4.3, 10 conditions) has no test cases so it can't be executed. Conditions executed: [fill] of 40. Also the plan says results are in GitHub Issues, but we log results in this report and only defects go in Issues, so that half can't be checked as written. |
| No open Critical or High severity defects remain in Product Search or Checkout. | partly / unmeasurable | Product Search is out of scope so that half can't be checked. Also our defect template has Critical, Major, Moderate, Minor — there is no "High". Reading Checkout as Critical + Major: [fill] open (issue #s). |
| At least 90% of executed test cases pass. | [fill] | pass [fill] ÷ (pass + fail) [fill] = [fill]%. Blocked and not-run excluded since the plan says executed. |
| All defects logged in GitHub Issues with clear steps and a screenshot. | [fill] | Checked issues in section 3: [fill] of [fill] have steps and a screenshot. Note: screenshot isn't a required field in the template so it's on us, not the form. |

## 5. What we would tell a release meeting
Our checkout testing identified failures in order confirmation and cart item removal, while some additional checkout scenarios could not be completed. These defects and blocked scenarios mean we cannot yet demonstrate that the checkout workflow meets all planned requirements. We recommend against releasing the current build until the major checkout issues are resolved and the blocked tests are successfully rerun.
