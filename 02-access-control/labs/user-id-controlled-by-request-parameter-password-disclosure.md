# Lab walkthrough: User ID controlled by request parameter with password disclosure

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Access control poster](../../images/access-control.svg)

**Official lab:** [User ID controlled by request parameter with password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)

## Objective

Retrieve the administrator's password from the account page, log in as the administrator, and delete `carlos`.

## The idea in plain English

The account page uses an `id` parameter to select whose account to display. It also places the current password in a masked HTML input. Masking hides the characters visually, but the value remains in the HTML response.

## Credentials

- Your account: `wiener:peter`

## Walkthrough

### 1. Inspect your own account page

1. Launch the lab and log in as `wiener:peter`.
2. Open **My account**.
3. Note the URL, which includes an `id` parameter.
4. In Burp HTTP history, find the `GET /my-account?id=wiener` request.
5. Send it to Repeater.

### 2. Change the selected account

Change the parameter to:

```http
GET /my-account?id=administrator HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
Cookie: session=YOUR-SESSION
```

Send the request. Keep Wiener's session cookie; only the account identifier changes.

### 3. Inspect the raw HTML response

1. Search the response body for `type="password"`.
2. Find the password input element.
3. Inspect its `value` attribute. The browser displays dots because the field is masked, but the HTML value contains the actual password.
4. Copy the administrator password from your own lab response. Do not use a password copied from another person's write-up; lab instances differ.

### 4. Escalate to administrator

1. Log out of Wiener's account.
2. Log in with username `administrator` and the password you just retrieved.
3. Open the admin panel.
4. Delete `carlos`.
5. Confirm the lab is solved.

## What proves the vulnerability?

A normal user session can request the administrator's account page by changing a client-controlled identifier. The response discloses a secret credential in a masked form field. The combination enables horizontal data access followed by vertical privilege escalation.

## FFUF alternative

FFUF can test a short list of candidate account identifiers, but it is not necessary here because the lab's target identifier is known: `administrator`.

If you want to compare known account names in your lab, save the account request as `account.req`, replace the `id` value with `FUZZ`, and use a small list containing only the lab's documented account names:

```bash
ffuf -request account.req -request-proto https -w lab-account-names.txt -mc all -ac
```

Inspect the response bodies manually. A 200 response alone does not prove sensitive disclosure.

## Troubleshooting

- **You only see dots:** inspect the raw response in Repeater or page source; do not rely on the visual form control.
- **Administrator page is not returned:** confirm the request still uses your active Wiener session and the parameter is exactly `id`.
- **Login fails:** copy the value attribute exactly, including case and punctuation.

## Remediation

Never disclose existing passwords after authentication. Store passwords using a strong password hash, never retrieve them for display, and authorize access to each account object using the authenticated user's permissions.

## Check your understanding

1. Why does a password input's masking not protect its HTML value?
2. What is the horizontal escalation step?
3. What turns it into vertical escalation?
