# Lab walkthrough: Username enumeration via different responses

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Username enumeration poster](../../images/username-enumeration.svg)

**Official lab:** [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

## Objective

Identify a valid username, identify that account's password using the lab-provided candidate list, then log in and open the account page.

## The idea in plain English

The login function responds differently depending on whether the username exists. An invalid username produces one message, while a valid username with a wrong password produces another. That difference leaks account validity.

## Walkthrough

### 1. Establish a baseline

1. Launch the lab and open the login page.
2. Submit a made-up username and password.
3. In Burp **Proxy → HTTP history**, locate `POST /login`.
4. Send it to **Intruder**.
5. Keep the password fixed and mark only the username value as the payload position.

### 2. Enumerate usernames

1. Choose a **Sniper** attack.
2. In Payloads, select **Simple list**.
3. Paste the candidate usernames supplied by the lab.
4. Start the attack.
5. Compare response lengths and bodies.
6. Most invalid candidates should return an `Invalid username` message. One valid candidate should instead produce an `Incorrect password` response.
7. Record that username.

Do not select a username based on response length alone. Open the outlier response and verify the message difference.

### 3. Enumerate the password

1. Return to the captured login request.
2. Clear the username payload position and insert the valid username you found.
3. Mark only the password value as the payload position.
4. Replace the Intruder payload list with the candidate passwords supplied by the lab.
5. Start the attack.
6. Compare status codes and response messages. A successful login typically produces a redirect (often 302), while failed attempts return the login page.
7. Record the password associated with the successful response.

### 4. Confirm the credentials

Log in through the browser using the discovered username and password. Open **My account** to complete the lab.

## Example request shape

```http
POST /login HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=FUZZ&password=STATIC-TEST-VALUE
```

For the second stage, keep the valid username fixed and replace the password with `FUZZ`.

## FFUF alternative

FFUF can automate the username comparison if you save the exact login request from Burp and replace only the username value with `FUZZ`.

```bash
ffuf -request login.req -request-proto https -w usernames.txt -mc all -ac
```

Then edit a fresh copy of the request so the valid username is fixed and the password value is `FUZZ`:

```bash
ffuf -request login-password.req -request-proto https -w passwords.txt -mc all -ac
```

Review response length, words, lines, status and redirects. If the lab uses a changing CSRF token, refresh the request before the run. Burp Intruder is usually easier for this two-stage exercise because you can inspect and compare responses in one place.

## Troubleshooting

- **All lengths look identical:** inspect the response text; compare the exact error messages.
- **No 302 appears:** verify the username and that the password list is the lab-provided list.
- **FFUF returns the same result for every candidate:** check that `FUZZ` replaced the correct form field and that the session/CSRF token is current.
- **A response is unusually long:** inspect it manually before treating it as a valid account.

## Remediation

Use generic login errors that do not reveal whether the username exists. Apply consistent response behavior, rate limiting, monitoring, and multi-factor authentication.

## Check your understanding

1. What response difference revealed a valid username?
2. Why did you enumerate the username before the password?
3. Why is a redirect useful evidence but not the only thing to inspect?
