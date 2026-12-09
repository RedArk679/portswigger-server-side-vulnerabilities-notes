# 02 — Access control

Official material: [Access control vulnerabilities](https://portswigger.net/web-security/access-control)



## Visual learning poster

![access-control poster](../images/learning-posters/access-control.svg)

## Visual learning poster

![access control visual learning poster](../images/learning-posters/access-control.svg)


## Explain it simply

Authentication asks **who are you?** Authorization asks **what are you allowed to do?** Access control is broken when the server fails to check permissions for the requested object or action.

![02-access-control poster](../images/access-control.svg)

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


## FFUF alternative — endpoint and object-ID discovery

FFUF can enumerate candidate paths or test a controlled set of object identifiers. It cannot decide whether access is authorized; compare responses while logged in as the lab's supplied users.

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/account/FUZZ' -w candidate-ids.txt -H 'Cookie: session=YOUR-LAB-SESSION' -mc all -ac
```

- Use only IDs and endpoints relevant to the Academy lab.
- Repeat with the second lab account's own session cookie.
- Compare the actual returned object and permissions, not just status codes.
- Keep session tokens private; never commit them to your notes.

**Best tool:** FFUF for controlled enumeration; Repeater for changing one ID and proving the authorization failure.


## Individual lab walkthroughs

- [Unprotected admin functionality](labs/unprotected-admin-functionality.md)
- [Unprotected admin functionality with unpredictable URL](labs/unprotected-admin-functionality-unpredictable-url.md)
- [User role controlled by request parameter](labs/user-role-controlled-by-request-parameter.md)
- [User ID controlled by request parameter, with unpredictable user IDs](labs/user-id-controlled-by-request-parameter-unpredictable-user-ids.md)
- [User ID controlled by request parameter with password disclosure](labs/user-id-controlled-by-request-parameter-password-disclosure.md)
