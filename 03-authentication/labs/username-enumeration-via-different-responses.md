# Lab walkthrough — Username enumeration via different responses

**Level:** Apprentice  
**Official lab:** [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based)

## Objective

Identify a valid username by observing a consistent difference between the application's response to valid and invalid usernames. Then use the lab's intended workflow to complete the challenge.

## Mental model

```mermaid
flowchart TD
 A[Submit login request] --> B[Server checks username]
 B --> C{Username exists?}
 C -- No --> D[Invalid username response]
 C -- Yes --> E[Password verification]
 E --> F[Different response may reveal valid account]
 D --> G[Compare responses]
 F --> G
 G --> H[Confirm candidate consistently]
```

## Step-by-step in Burp

1. Start the lab and open the login page.
2. Enter a deliberately invalid username and any password, then submit.
3. In Burp **Proxy → HTTP history**, find the login POST request.
4. Right-click it and choose **Send to Repeater**.
5. Send the request unchanged. Record the baseline response.
6. Change only the username to another candidate. Keep the password and every other request detail unchanged.
7. Send again. Compare:
   - Status code
   - Response length
   - Response body and error message
   - Redirect behavior
8. If one username produces a different response, repeat the comparison to rule out a transient or dynamic response.
9. Once you have a consistent candidate, use the lab's supplied username/password list and the intended Academy workflow to continue.
10. Verify the lab completion message. Record the confirmed username and the exact response difference.

## What does a different response length mean?

A response-length difference is a **signal to investigate**, not proof by itself. The server may include different error text, dynamic tokens, or other content. Open the response body and identify the exact difference.

```mermaid
flowchart LR
 A[Invalid username request] --> B[Record response]
 C[Candidate username request] --> D[Record response]
 B --> E[Compare body and length]
 D --> E
 E --> F{Repeatable difference?}
 F -- No --> G[Try another candidate / inspect noise]
 F -- Yes --> H[Inspect exact text and confirm]
```

## Common mistakes

- Changing username and password together.
- Comparing requests with different cookies or CSRF tokens.
- Treating a single length difference as confirmation.
- Looking only at the status code.
- Forgetting to repeat a promising comparison.

## Evidence to save

- Baseline request/response for invalid username.
- Candidate request/response.
- The exact response text or structural difference.
- Repeat test showing the difference is consistent.
- Lab completion confirmation.

## Why this matters in a real assessment

Username enumeration can make later password attacks more efficient and can reveal account existence. Report the issue with evidence, affected endpoint, practical impact, and remediation such as generic authentication errors and consistent response behavior. Rate limiting and monitoring are also important, but do not replace safe response design.
