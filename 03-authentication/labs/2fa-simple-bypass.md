# Lab walkthrough: 2FA simple bypass

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Authentication poster](../../images/authentication.svg)

**Official lab:** [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

## Objective

Access Carlos's account page despite not knowing his email-based two-factor verification code.

## The idea in plain English

The application checks the password, then asks for a second factor. The flaw is that the account page can still be opened by directly requesting its URL before the second-factor step has been completed.

## Lab credentials

- Your account: `wiener:peter`
- Victim account: `carlos:montoya`

## Walkthrough

### 1. Learn the post-login destination

1. Log in as `wiener:peter`.
2. Open the Academy email client and retrieve the 2FA code sent to your account.
3. Complete the second-factor step.
4. Open **My account**.
5. Note the account page path. In this lab it is `/my-account`.

### 2. Start a fresh login as Carlos

1. Log out of Wiener's account.
2. Log in using `carlos:montoya`.
3. When the application prompts for the verification code, do not complete the code step.

### 3. Test direct navigation

1. In the address bar, replace the current URL path with `/my-account`.
2. Load the page.
3. If the account page loads, the lab is solved.

### 4. Confirm in Burp

In HTTP history, compare the request to the 2FA verification page with the direct request to `/my-account`. The server should have rejected access until 2FA was completed. In this lab it does not consistently enforce that state transition.

## What is the actual flaw?

The application treats a successful password check as sufficient for access to a protected resource. The second-factor step is present in the user journey but is not enforced on every authenticated endpoint.

## FFUF alternative

FFUF is not a meaningful alternative for this lab. The issue is a workflow/state enforcement failure, not a hidden path or a large list of values. Use the browser and Burp Repeater to replay the direct `GET /my-account` request while the session is still at the 2FA stage.

## Troubleshooting

- If you land on the login page, make sure you are still using Carlos's active session.
- Do not reuse Wiener's session cookie.
- If you accidentally complete 2FA, log out and repeat the test from a fresh Carlos login.
- Confirm the exact path from your own completed Wiener session.

## Remediation

Use a server-side session state such as `2FA_PENDING` and `2FA_COMPLETE`. Every protected endpoint must require the completed state, not merely a valid password-authenticated session.

## Check your understanding

1. What is the difference between password authentication and completed MFA?
2. Why is a hidden verification page not enough?
3. What server-side state should protect `/my-account`?
