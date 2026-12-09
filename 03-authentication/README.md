# 03 — Authentication

Official material: [Authentication vulnerabilities](https://portswigger.net/web-security/authentication)



## Visual learning poster

![authentication poster](../images/learning-posters/authentication.svg)

## Visual learning poster

![authentication visual learning poster](../images/learning-posters/authentication.svg)


## Explain it simply

Authentication verifies that a user is who they claim to be. Weaknesses may exist in login, password reset, multi-factor authentication, or session handling.

![03-authentication poster](../images/authentication.svg)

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


## FFUF alternative — username enumeration

Capture the exact Academy login request in Burp, save a sanitized copy as `login.req`, and replace only the username value with `FUZZ`.

```bash
ffuf -request login.req -request-proto https -w usernames.txt -mc all -ac
```

- Keep the password and all other fields unchanged.
- Review response size, words, lines, status and redirects for outliers.
- Use Repeater to replay candidates and inspect the response body. A size difference alone is not confirmation.
- Use only the Academy lab hostname and its intended candidate list.

**Best tool:** FFUF for comparing a username list; Repeater for validating the response distinction manually.


## Individual lab walkthroughs

- [Username enumeration via different responses](labs/username-enumeration-via-different-responses.md)
- [2FA simple bypass](labs/2fa-simple-bypass.md)
