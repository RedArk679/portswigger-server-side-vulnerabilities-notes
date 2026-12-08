# Lab walkthrough: Unprotected admin functionality

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Access control poster](../../images/access-control.svg)

**Official lab:** [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)

## Objective

Find the exposed administration panel and delete the lab user `carlos`.

## The idea in plain English

A page can be hidden from normal navigation and still be accessible. Access control must be enforced by the server, not by whether a link is visible in the browser.

## Walkthrough

### 1. Inspect the crawler instructions

1. Launch the lab.
2. Append `/robots.txt` to the lab hostname.
3. Example:

```http
GET /robots.txt HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

4. Read the `Disallow` entry. In this lab it reveals the administrative path.

### 2. Open the admin panel

Replace `/robots.txt` in the browser address bar with the disclosed path. The path used by this lab is:

```text
/administrator-panel
```

You should see an admin interface despite not having an administrator account.

### 3. Complete the lab objective

1. Find the user-management section.
2. Locate the entry for `carlos`.
3. Use the delete action.
4. Confirm the lab banner reports success.

## What happened?

The application exposed an administrative function without checking the user's role. The `robots.txt` file merely disclosed the route; it did not create the vulnerability. The missing server-side authorization check is the vulnerability.

## Burp practice

1. Capture the request to `/administrator-panel`.
2. Send it to Repeater.
3. Send it without an authenticated session, if the lab permits.
4. Compare the response with a normal page.
5. Record whether the server itself denies the request.

## FFUF alternative

FFUF can discover hidden content paths in a lab, but the known `robots.txt` disclosure is the more direct method.

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/FUZZ' -w common-admin-paths.txt -mc all -ac
```

Only fuzz your Academy instance. If a path is found, open it manually and verify whether the server enforces authorization.

## Troubleshooting

- If `robots.txt` appears blank, confirm the hostname and path.
- If the panel does not load, copy the disclosed path exactly.
- If the delete action fails, inspect the actual request and response in Burp rather than repeatedly clicking.

## Remediation

Require server-side authorization checks on every administrative endpoint and every sensitive action. Do not rely on obscurity, hidden links, or crawler directives.

## Check your understanding

1. Did `robots.txt` cause the vulnerability?
2. What should the server check before returning an admin page?
3. Why is hiding an admin link not an access-control mechanism?
