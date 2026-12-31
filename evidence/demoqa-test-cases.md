# DemoQA Checkout - Sample Test Cases

| ID | Scenario | Steps | Expected result |
|---|---|---|---|
| TC-001 | Add demo item | 1. Open catalog. 2. Add "Desk Lamp". 3. Open cart. | Cart contains one Desk Lamp and total is $24. |
| TC-002 | Remove cart item | 1. Add Desk Lamp. 2. Select remove. | Cart is empty and total changes to $0. |
| TC-003 | Invalid coupon | Enter `NOT-A-COUPON` and apply. | Validation message explains that the coupon is invalid. |
| TC-004 | Mobile layout | Repeat TC-001 at 375px width. | Controls remain visible and reachable. |

Dummy data only.
