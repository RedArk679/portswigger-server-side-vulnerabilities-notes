# Lab walkthrough: SQL injection vulnerability allowing login bypass

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![SQL injection poster](../../images/sql-injection.svg)

**Official lab:** [SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass)

## Objective

Use the vulnerable login query to authenticate as the `administrator` account without knowing its password.

## The idea in plain English

The login form checks a username and password against a database. If the application inserts the username directly into SQL, a crafted username can change the query so that the password check is ignored.

## Walkthrough

### 1. Capture the login request

1. Launch the lab.
2. Open the login page.
3. Submit any test username and password.
4. In Burp HTTP history, locate `POST /login`.
5. Send the request to Repeater.

### 2. Modify the username only

Set the username parameter to:

```text
administrator'--
```

Keep the password field unchanged. The important point is that the test changes only the username value.

### 3. Send the request

Send it from Repeater. If the query is vulnerable, the database interprets the username as the administrator account and comments out the remainder of the SQL statement, including the password comparison.

### 4. Confirm the result

Inspect the response and session behavior. A successful login normally redirects you to an authenticated page. Follow the redirect in the browser and confirm that the account is `administrator`.

The Academy lab should mark itself solved.

## Why the payload works

A vulnerable query may be conceptually similar to:

```sql
SELECT * FROM users
WHERE username = 'INPUT' AND password = 'PASSWORD'
```

The supplied username closes the quoted value and comments out the rest of the query. The password condition is no longer evaluated as intended.

## FFUF alternative

FFUF can test a small list of candidate username inputs against a captured lab request, but this is a single known proof-of-concept and Repeater is more useful. If practising fuzzing, save the request as `login.req`, replace only the username value with `FUZZ`, and use a short lab-specific SQL test list:

```bash
ffuf -request login.req -request-proto https -w sqli-login-tests.txt -mc all -ac
```

Do not treat a status-code difference as proof. Confirm the authenticated identity in the lab.

## Troubleshooting

- **Still returns login failure:** ensure the apostrophe and comment marker are part of the username value and the request is correctly encoded.
- **Redirect not obvious:** inspect the `Location` header and session cookie in Repeater.
- **You appear logged in as another account:** verify the account name displayed after following the redirect.

## Remediation

Use parameterized queries for credentials, compare password hashes using a safe authentication flow, and ensure authentication logic cannot be altered by user input. Never concatenate raw form values into SQL.

## Check your understanding

1. Which part of the login query is being commented out?
2. Why does the password field no longer determine the result?
3. How would parameterized SQL prevent this?
