# 09 — Business logic vulnerabilities

Official material: [Business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws)



## Visual learning poster

![business-logic poster](../images/learning-posters/business-logic.svg)

## Visual learning poster

![business logic visual learning poster](../images/learning-posters/business-logic.svg)


## Explain it simply

A business logic flaw occurs when the application implements a workflow but fails to enforce an important business rule. The code may run as designed while the design itself allows an unexpected sequence or value.

![09-business-logic poster](../images/business-logic.svg)

## What to inspect

- Whether steps can be skipped, repeated, or performed out of order.
- Price, quantity, discount, and account-state assumptions.
- Whether validation is enforced server-side.
- Whether unusual but syntactically valid values create unexpected outcomes.

Write down the expected business rule before testing. Then demonstrate exactly where actual behavior differs. Official [business logic labs](https://portswigger.net/web-security/logic-flaws).


## FFUF alternative — controlled value and route checks

Business logic flaws usually require understanding a workflow, so FFUF cannot replace manual reasoning. It can compare a small list of lab-relevant values in a single captured request or discover a known workflow route.

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/checkout?quantity=FUZZ' -w lab-quantity-values.txt -mc all -ac
```

- Use only values relevant to the specific lab objective.
- Do not assume an unusual response means the business rule was bypassed.
- Verify the resulting application state manually and follow the full workflow.

**Best tool:** Repeater for sequencing and state validation; FFUF for narrow value comparisons only.
