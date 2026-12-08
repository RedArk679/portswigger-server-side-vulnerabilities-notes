# Lab walkthrough: User ID controlled by request parameter, with unpredictable user IDs

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Access control poster](../../images/access-control.svg)

**Official lab:** [User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

## Objective

Find Carlos's unpredictable user identifier, use it to access his account page as Wiener, and submit Carlos's API key.

## The idea in plain English

The application uses a hard-to-guess identifier instead of a username. That makes guessing harder, but it does not protect the object if the application fails to check who is allowed to read it.

## Credentials

- Username: `wiener`
- Password: `peter`

## Walkthrough

### 1. Find Carlos's public profile reference

1. Launch the lab.
2. Browse the blog section.
3. Open a blog post authored by `carlos`.
4. Click the author name.
5. Inspect the resulting URL. It contains Carlos's user identifier, usually a GUID-like value.
6. Copy the identifier exactly.

### 2. Log in as Wiener

1. Log in using `wiener:peter`.
2. Open **My account**.
3. Observe the account URL and its `id` parameter.
4. Send this account request to Burp Repeater.

Example structure:

```http
GET /my-account?id=YOUR-USER-ID HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
Cookie: session=YOUR-SESSION
```

### 3. Substitute Carlos's identifier

Replace only the `id` value with the GUID you copied from Carlos's author link. Send the request.

Inspect the response body. It should display Carlos's account data, including his API key.

### 4. Complete the lab

Copy Carlos's API key from the response and submit it using the Academy lab's solution control.

## Why the GUID does not protect the account

The identifier is difficult to predict, but it is exposed in a public profile link. More importantly, the server uses the identifier to choose an account without confirming that the current session owns that account.

## FFUF alternative

FFUF is not needed to discover the GUID because the lab intentionally exposes it through the public author link. Do not brute-force GUIDs. Use Burp Repeater to replay the account request with the exact identifier you observed.

## Troubleshooting

- **404 or wrong account:** copy the entire identifier from the author link; do not truncate it.
- **Redirect to login:** ensure the Repeater request retains Wiener's session cookie.
- **No API key visible:** inspect the complete response body, not only the rendered browser view.

## Remediation

Authorize every account lookup against the authenticated principal. Random identifiers can reduce enumeration, but they must never replace access checks.

## Check your understanding

1. Where did Carlos's GUID come from?
2. Why is a GUID not an authorization control?
3. Which part of the request selected the account?
