# Execution report — iteration 1

**Team:** 06 · **Build:** with-bugs · **Dates:** 19 Dec to 24 Dec 2026
**Executed by:** Tanaka Zindi CS-84–CS-91 · Tanyaradzwa Mrewa CS-01–CS-13 · Tinayeshe Mugwagwa CS-40–CS-49 (cart) and CS-80–CS-83 · Vimbainashe Aulyn Chidhau CS-40–CS-49 (qty)

---

## 1. Results

Testware finding, recorded before execution: `test-cases/3-shopping-cart-quantity.md` and
`test-cases/3-shopping-cart.md` both use CS-40 to CS-49, so ten identifiers name two different
cases each. We have not renumbered either file. To keep every row unambiguous, this log tags
those cases `(qty)` or `(cart)`. Raised in the retrospective.

Second finding: Story 2 (product information, TC-2.1.1 to TC-2.4.3) has no test cases in
`test-cases/`. Those 10 conditions cannot be executed this iteration.

Third finding: `test-cases/1-registration-form.md` states "This form uses CS-01 to CS-15" but
only CS-01 to CS-13 exist. Header corrected or noted; no case was added.

Suite size: 49 cases = 13 registration + 14 cart quantity + 10 shopping cart + 4 decision
table + 8 state transition.

### Registration form — `test-cases/1-registration-form.md`

| Case | Condition | Result | Defect | Note |
|------|-----------|--------|--------|------|
| CS-01 | TC-1.1.1, TC-1.1.2 | ___ | ___ | ___ |
| CS-02 | TC-1.1.1 | ___ | ___ | ___ |
| CS-03 | TC-1.1.1 | ___ | ___ | ___ |
| CS-04 | TC-1.2.1 | ___ | ___ | ___ |
| CS-05 | TC-1.2.2 | ___ | ___ | ___ |
| CS-06 | TC-1.2.2 | ___ | ___ | ___ |
| CS-07 | TC-1.3.1, TC-1.3.2 | ___ | ___ | ___ |
| CS-08 | TC-1.4.1 | ___ | ___ | ___ |
| CS-09 | TC-1.4.2 | ___ | ___ | ___ |
| CS-10 | TC-1.5.1, TC-1.5.2 | ___ | ___ | ___ |
| CS-11 | TC-1.1.1 | ___ | ___ | ___ |
| CS-12 | TC-1.1.1 | ___ | ___ | ___ |
| CS-13 | TC-1.1.1 | ___ | ___ | ___ |

### Shopping cart quantity — `test-cases/3-shopping-cart-quantity.md`

| Case | Condition | Result | Defect | Note |
|------|-----------|--------|--------|------|
| CS-40 (qty) | TC-3.1.1 | ___ | ___ | ___ |
| CS-41 (qty) | TC-3.1.2 | ___ | ___ | ___ |
| CS-42 (qty) | TC-3.1.3 | ___ | ___ | ___ |
| CS-43 (qty) | TC-3.1.4 | ___ | ___ | ___ |
| CS-44 (qty) | TC-3.2.1 | ___ | ___ | ___ |
| CS-45 (qty) | TC-3.2.2 | ___ | ___ | ___ |
| CS-46 (qty) | TC-3.2.3 | ___ | ___ | ___ |
| CS-47 (qty) | TC-3.3.1 | ___ | ___ | ___ |
| CS-48 (qty) | TC-3.3.2 | ___ | ___ | ___ |
| CS-49 (qty) | TC-3.3.3 | ___ | ___ | ___ |
| CS-50 | TC-3.3.4 | ___ | ___ | ___ |
| CS-51 | TC-3.3.5 | ___ | ___ | ___ |
| CS-52 | TC-3.3.6 | ___ | ___ | ___ |
| CS-53 | TC-3.3.7 | ___ | ___ | ___ |

### Shopping cart management — `test-cases/3-shopping-cart.md`

| Case | Condition | Result | Defect | Note |
|------|-----------|--------|--------|------|
| CS-40 (cart) | TC-3.1.1, TC-3.1.2, TC-3.1.3 | ___ | ___ | ___ |
| CS-41 (cart) | TC-3.2.1, TC-3.2.2 | ___ | ___ | ___ |
| CS-42 (cart) | TC-3.2.3, TC-3.3.1, TC-3.3.5–3.3.7 | ___ | ___ | ___ |
| CS-43 (cart) | TC-3.3.2, TC-3.3.5–3.3.7 | ___ | ___ | ___ |
| CS-44 (cart) | TC-3.3.3, TC-3.3.5–3.3.7 | ___ | ___ | ___ |
| CS-45 (cart) | TC-3.3.4, TC-3.3.5–3.3.7 | ___ | ___ | ___ |
| CS-46 (cart) | TC-3.1.1–3.1.4 | ___ | ___ | ___ |
| CS-47 (cart) | TC-3.4.1, TC-3.4.2, TC-3.4.3 | ___ | ___ | ___ |
| CS-48 (cart) | TC-3.4.1, TC-3.4.3, TC-3.5.1, TC-3.5.2 | ___ | ___ | ___ |
| CS-49 (cart) | TC-3.5.3 | ___ | ___ | ___ |

### Decision table — `test-cases/3-checkout-decision-table.md`

| Case | Condition | Result | Defect | Note |
|------|-----------|--------|--------|------|
| CS-80 | DT rule A | ___ | ___ | ___ |
| CS-81 | DT rule B (assumption DT-1) | ___ | ___ | ___ |
| CS-82 | DT rule C · TC-3.5.3 · invalid I1 | ___ | ___ | ___ |
| CS-83 | DT R2/R4 infeasibility check | ___ | ___ | ___ |

### State transitions — `test-cases/3-cart-checkout-states.md`

| Case | Condition | Result | Defect | Note |
|------|-----------|--------|--------|------|
| CS-84 | T1, T2, T4, T5, T6, T7, T12 | ___ | ___ | ___ |
| CS-85 | T3 | ___ | ___ | ___ |
| CS-86 | T8, T9, T10 | ___ | ___ | ___ |
| CS-87 | T7, T11 | ___ | ___ | ___ |
| CS-88 | invalid I5 | ___ | ___ | ___ |
| CS-89 | invalid I4 | ___ | ___ | ___ |
| CS-90 | invalid I2 | ___ | ___ | ___ |
| CS-91 | invalid I3 | ___ | ___ | ___ |

Permitted results: `pass` = actual matched expected; `fail` = actual differed and a defect report
exists (number in Defect column); `blocked` = could not be executed (say why in Note);
`not run` = could have been executed, was not (say why in Note).

---

## 2. Coverage

How each figure is counted, so anyone can reproduce it from section 1:

- **Conditions:** a TC counts if at least one case listing it has result pass or fail.
  Denominator: all 40 conditions in `L3-test-basis.md` (10 + 10 + 20). The 10 Story 2 conditions
  have no cases, so the maximum possible is 30 of 40.
- **Cases executed:** count of pass + fail rows. Denominator: 49.
- **Decision table rules:** rules A, B and C, counted when their case is pass or fail.
  Denominator: 3 feasible rules.
- **Valid transitions:** T1–T12, counted when a case that lists them is pass or fail. A case that
  fails partway counts only the transitions actually reached; say which in its note.
  Denominator: 12.
- **Invalid transitions:** I1–I5, counted the same way. Denominator: 20 invalid transitions in
  the table (18 invalid cells + 2 guarded cases).

| Measure | Count | Of | Percentage |
|---|---|---|---|
| Test conditions with at least one case executed | ___ | 40 | ___ % |
| Cases executed (pass + fail) | ___ | 49 total cases | ___ % |
| Decision table rules exercised | ___ | 3 feasible rules | ___ % |
| Valid state transitions exercised | ___ | 12 valid transitions | ___ % |
| Invalid state transitions exercised | ___ | 20 invalid transitions in the table | ___ % |

---

## 3. Defects found this iteration

| Issue | Title | Severity | Found by case |
|---|---|---|---|
| ___ | ___ | ___ | ___ |

Found by executing the designed cases: ___ · Found by noticing something else while in there: ___

---

## 4. Against the exit criteria

Copied from `plans/L4-iteration-1-plan.md`, section 5.

| Exit criterion from the plan | Met? | Evidence |
|---|---|---|
| All planned test conditions (TC-1.x, TC-2.x, TC-3.x) have been executed at least once and their results logged in GitHub Issues. | not met | Story 2 (TC-2.1.1 to TC-2.4.3, 10 conditions) has no test cases, so it cannot have been executed. Conditions executed: ___ of 40 (section 2). Plan finding: the criterion says results are logged in GitHub Issues, but results are logged in this report and Issues hold only defects, so that half cannot be checked as written. |
| No open "Critical" or "High" severity defects remain in the Product Search or Checkout flows. | partly / unmeasurable | Plan finding 1: Product Search is not in scope (section 1 of the plan) and has no cases, so that half is unmeasurable. Plan finding 2: our defect template's severities are Critical, Major, Moderate and Minor; there is no "High". Checkout, read as Critical + Major: ___ open (list issue numbers). |
| At least 90% of all executed test cases pass. | ___ | pass ___ ÷ (pass + fail) ___ = ___ %. Blocked and not-run cases are excluded, because the plan says "executed". |
| All defects found have been logged in GitHub Issues with clear reproduction steps and a screenshot showing the failure. | ___ | Checked each issue in section 3: ___ of ___ have steps and a screenshot. Note: the defect template does not make the screenshot field required, so this depends on discipline, not the form. |

---

## 5. What we would tell a release meeting

(team to write after execution — Tanaka owns this, three sentences, no more)
