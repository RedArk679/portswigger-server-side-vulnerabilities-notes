# Lab walkthrough — Username enumeration via different responses

**Level:** Apprentice  
**Official lab:** [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based)

## Objective

Identify a valid username by observing a consistent difference between the application's response to valid and invalid usernames. Then use the lab's intended workflow to complete the challenge.

## Mental model

![Username enumeration workflow poster](../../images/username-enumeration.svg)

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

![Username enumeration workflow poster](../../images/username-enumeration.svg)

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


## FFUF alternative — automate the username comparison

FFUF can submit a supplied username list while keeping the rest of the captured login request unchanged.

1. Capture the login POST request in Burp and save a sanitized copy as `login.req`.
2. Replace only the username value in the request with `FUZZ`. Keep the password, cookies, CSRF token and other fields as required by the live lab.
3. Use a candidate list supplied for the Academy exercise.

```bash
ffuf -request login.req -request-proto https -w usernames.txt -mc all -ac
```

- Review response size, words, lines, status and redirects for outliers.
- Re-send interesting candidates in Burp Repeater and inspect the exact response body.
- If the lab uses a dynamic CSRF token, refresh the request before running FFUF; an expired token can make all responses misleading.
- A different response length is only a lead. Repeat the comparison and verify the candidate using the lab's intended workflow.

**When to choose which tool:** FFUF is useful for comparing a username list; Repeater is better for understanding why two individual responses differ.
