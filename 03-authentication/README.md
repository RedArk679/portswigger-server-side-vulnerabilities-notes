# 03 — Authentication

Official material: [Authentication vulnerabilities](https://portswigger.net/web-security/authentication)

## Explain it simply

Authentication verifies that a user is who they claim to be. Weaknesses may exist in login, password reset, multi-factor authentication, or session handling.

```mermaid
flowchart TD
 A[User submits credentials] --> B[Server verifies identity]
 B --> C{Valid?}
 C -- No --> D[Reject safely]
 C -- Yes --> E[Create authenticated session]
 E --> F[Check authorization for each protected action]
```

## Username enumeration: what to compare

When testing the Academy's username-enumeration lab, compare responses for a known-invalid username and a candidate username while keeping the password and all other request details constant.

Inspect:
- Response body wording
- Status code
- Response length
- Redirect behavior
- Any consistent timing difference (timing is weaker evidence)

A single unusual response length is a lead, not proof. Repeat the comparison and inspect the actual response content. Burp **Repeater** is useful for controlled manual comparisons; **Intruder** can help automate a supplied candidate list in the lab.

## Safe lab workflow

1. Capture the login request in Proxy history.
2. Send it to Repeater and preserve a baseline.
3. Change only the username.
4. Compare responses.
5. Confirm a candidate using the lab's intended workflow.
6. Record the exact response distinction and why it reveals account validity.

Use only Academy-provided accounts and wordlists. Official [authentication labs](https://portswigger.net/web-security/authentication).
