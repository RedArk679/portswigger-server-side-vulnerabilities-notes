# Lab walkthrough: User role controlled by request parameter

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Access control poster](../../images/access-control.svg)

**Official lab:** [User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)

## Objective

Use the lab's forgeable role cookie to access the admin panel and delete `carlos`.

## The idea in plain English

The application trusts a value supplied by the browser to decide whether the user is an administrator. A user can edit their own request, so a privilege decision must never depend on a client-controlled role flag.

## Credentials

- Username: `wiener`
- Password: `peter`

## Walkthrough

### 1. Confirm the restriction

1. Launch the lab.
2. Browse directly to `/admin`.
3. Observe that the application denies access or redirects you.
4. Keep this response as your baseline.

### 2. Capture the login response

1. Log in as `wiener:peter` with Burp Proxy enabled.
2. In HTTP history, select the login request and its response.
3. Inspect the response headers for a `Set-Cookie` header.
4. The lab sets a cookie named `Admin` with a false value.

### 3. Change the role cookie

The relevant response header looks like:

```http
Set-Cookie: Admin=false; ...
```

Change the value to:

```http
Set-Cookie: Admin=true; ...
```

You can do this in the browser's cookie storage or by modifying the subsequent request header in Repeater:

```http
Cookie: session=YOUR-SESSION; Admin=true
```

Keep your real session cookie. Change only the role flag.

### 4. Access the admin function

1. Request `/admin` again with the modified cookie.
2. Confirm that the admin panel is now returned.
3. Delete `carlos` using the panel.
4. Verify the lab success message.

## What proves the flaw?

The same ordinary user session was denied before the role value changed and granted admin functionality after the client-supplied cookie changed. That demonstrates a trust failure, not merely a hidden page.

## FFUF alternative

FFUF is not the right tool for this lab's core issue. The role value is a single request cookie and the meaningful test is a controlled before/after comparison. Use Burp Repeater to change `Admin=false` to `Admin=true`.

## Troubleshooting

- Do not replace or remove the session cookie while changing the role flag.
- If the browser keeps the old value, clear the relevant cookie and set the new value for the lab hostname.
- If the response still denies access, inspect whether the request actually contains `Admin=true`.

## Remediation

Store roles and permissions server-side. Treat cookies as untrusted input, protect session integrity, and check the authenticated user's role on every privileged request.

## Check your understanding

1. Why is a role cookie controlled by the browser unsafe?
2. Which value did you change?
3. Why should the server look up privileges from trusted server-side state?
