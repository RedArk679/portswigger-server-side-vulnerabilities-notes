# 02 — Access control

Official material: [Access control vulnerabilities](https://portswigger.net/web-security/access-control)

## Explain it simply

Authentication asks **who are you?** Authorization asks **what are you allowed to do?** Access control is broken when the server fails to check permissions for the requested object or action.

```mermaid
flowchart TD
 A[User sends request] --> B[Server identifies session]
 B --> C[Check permission for this object and action]
 C --> D{Authorized?}
 D -- Yes --> E[Perform action]
 D -- No --> F[Reject request]
```

## What to test in a lab

1. Browse as the account supplied by the lab.
2. Identify requests for privileged functions or user-specific objects.
3. Compare behavior between lab accounts when provided.
4. Check whether changing an object identifier exposes another user's object.
5. Check whether a lower-privileged user can call a higher-privileged function directly.
6. Verify the returned data or state change. A URL name alone is not evidence.

## Key terms

- **Vertical escalation:** lower privilege performs a higher-privilege action.
- **Horizontal escalation:** one user accesses another user's data at the same privilege level.
- **IDOR:** an object reference is manipulated without adequate ownership/authorization checks.
- **Unprotected functionality:** a sensitive function is reachable without proper authorization.

Create a subfolder for each exact lab title and capture baseline request, modified request, response, missing authorization check, and remediation.
