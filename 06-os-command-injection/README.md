# 06 — OS command injection

Official material: [OS command injection](https://portswigger.net/web-security/os-command-injection)

## Explain it simply

Command injection occurs when untrusted input is incorporated into an operating-system command in a way that lets the input alter what the server executes.

```mermaid
flowchart TD
 A[User-controlled input] --> B[Application constructs command]
 B --> C[Operating system executes]
 C --> D[Output or side effect]
 D --> E[Application response]
```

## What to inspect

- Features that invoke system utilities, such as diagnostics or lookups.
- The request parameter passed to the feature.
- Output, error messages, and controlled evidence of execution.
- Whether the application invokes a shell and safely separates arguments.

In an Academy lab, keep a baseline request, test one controlled input change, and compare the result. Do not test against real systems without explicit authorization.
