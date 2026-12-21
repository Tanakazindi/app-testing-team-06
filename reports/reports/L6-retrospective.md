# Retrospective — iteration I

Team: 06 · Date: [fill] · Present: Tanaka Zindi, Tanyaradzwa Mrewa, Tinayeshe Mugwagwa, Vimbainashe Aulyn Chidhau
Time box: 15 minutes.

## 0. The action from last time

Skipped — this is retrospective I so there's nothing to check yet.

## 1. What went well

- We agreed the split in writing before we started running anything. Every CS range had one owner so nobody ran the same case twice and nothing got missed.
- We spotted the duplicate CS-40–CS-49 IDs before executing, and tagged rows (qty)/(cart) instead of renumbering. Saved us a mess later and we didn't have to touch merged files.
- The state transition table has every cell filled including the invalid ones, so we know the invalid coverage denominator (20) is solid.

## 2. What slowed us down

- Two files (quantity and shopping cart) ended up designing cases for the same conditions (TC-3.1.1–3.3.7) without knowing about each other. That duplicated work and caused the CS-40–CS-49 collision. Cost us about 30 minutes of cross-checking and tagging.
- Story 2 has no test cases at all, so 10 of our 40 conditions couldn't be executed. We didn't catch that until we were setting up execution.
- The registration file header said CS-01 to CS-15 but we only wrote 13. Small thing but it made us double-check the whole file.

## 3. The tester's three questions

Which defects escaped, and why?
[fill in once we see the actual defect list and whether any came from outside the designed cases]

What did our own testware cost us?
The duplicate IDs cost us time and made the log confusing until we tagged them. Story 2 missing cost us 10 conditions we couldn't run. Also CS-89 would be blocked if the cart removal is broken — we'll know after we run it.

What would we test differently next iteration?
Before we freeze the suite next time, check that every Story has at least one case AND that no CS- numbers collide across files.

## 4. The action

| Action | Owner | How we'll know it happened |
|---|---|---|
| Before freezing iteration 2's suite, check that every Story in L3-test-basis has at least one case and that CS- IDs are unique across all files. | Tanyaradzwa Mrewa | At retrospective II: the check is written down and appears in the iteration 2 suite before execution starts. |

Parked for later:
- Nothing else for now.
