# Methodology — a repeatable web testing loop

Use this workflow in every Academy lab. The objective is to understand why the request behaves as it does, not to copy a payload.

```mermaid
flowchart TD
 A[Read lab objective] --> B[Browse feature normally]
 B --> C[Capture traffic in Burp Proxy]
 C --> D[Find input and trust boundary]
 D --> E[Send request to Repeater]
 E --> F[Keep baseline unchanged]
 F --> G[Form one hypothesis]
 G --> H[Change one variable]
 H --> I[Send and compare]
 I --> J{Evidence supports hypothesis?}
 J -- No --> G
 J -- Yes --> K[Validate lab impact]
 K --> L[Record evidence and remediation]
```

## Burp: what to inspect

| Signal | Why it matters | Caution |
|---|---|---|
| Status code | Success, redirect, rejection, server error | 200 does not prove success |
| Response length | Quickly spots changed responses | Dynamic content can change length |
| Response body | Shows returned data, errors, reflected input, state | Read the meaningful content |
| Headers | Cookies, content type, redirects, caching | A header alone rarely proves a flaw |
| Timing | Can indicate blind behavior | Timing is noisy; repeat and compare |
| Application state | Confirms whether an action actually occurred | Verify with a fresh view/request |

## Repeater routine

1. Browse the feature with Burp running.
2. Open **Proxy → HTTP history**.
3. Select the request that corresponds to the feature.
4. Right-click → **Send to Repeater**.
5. Keep the first tab/request as your baseline.
6. Change one parameter, header, path segment, or body value.
7. Click **Send** and compare status, headers, length, and body.
8. Explain what the difference proves and what it does not prove.

## Notes template

- Feature / endpoint:
- Baseline request:
- Input under test:
- Hypothesis:
- Single change:
- Response difference:
- What this proves:
- What it does not prove:
- Next test:
- Root cause / impact / fix:

**Golden rule:** one controlled change per request. If you change five things at once, you cannot tell which one caused the result.
