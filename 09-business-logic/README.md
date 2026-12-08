# 09 — Business logic vulnerabilities

Official material: [Business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws)

## Explain it simply

A business logic flaw occurs when the application implements a workflow but fails to enforce an important business rule. The code may run as designed while the design itself allows an unexpected sequence or value.

```mermaid
flowchart TD
 A[User starts workflow] --> B[Application checks business rules]
 B --> C[Action / state transition]
 C --> D[Next workflow step]
 D --> E{Can a rule be bypassed?}
 E -- No --> F[Expected outcome]
 E -- Yes --> G[Business impact]
```

## What to inspect

- Whether steps can be skipped, repeated, or performed out of order.
- Price, quantity, discount, and account-state assumptions.
- Whether validation is enforced server-side.
- Whether unusual but syntactically valid values create unexpected outcomes.

Write down the expected business rule before testing. Then demonstrate exactly where actual behavior differs. Official [business logic labs](https://portswigger.net/web-security/logic-flaws).
