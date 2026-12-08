# Lab walkthrough: Unprotected admin functionality with unpredictable URL

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Access control poster](../../images/access-control.svg)

**Official lab:** [Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)

## Objective

Find the hidden administration URL in the application's client-side JavaScript, access it without admin authorization, and delete `carlos`.

## The idea in plain English

A difficult-to-guess URL is not an access-control mechanism. If the application reveals the route in source code, anyone who can load that source can discover it. Even if the route remained secret, the server would still need to authorize access.

## Walkthrough

### 1. Inspect the home page source

1. Launch the lab and open its home page.
2. Right-click and choose **View page source**, or use Burp's response viewer.
3. Search the source for terms such as `admin`, `administrator`, or `panel`.
4. Inspect the JavaScript included in the page.
5. Identify the unusual admin path disclosed by the JavaScript. Do not guess it; copy the actual path shown in your lab instance.

### 2. Verify the route

1. Paste the discovered path into the browser address bar, keeping the lab hostname unchanged.
2. Confirm that the administration panel loads without an administrator session.
3. In Burp HTTP history, find the request to that path.
4. Send it to Repeater and replay it to confirm the response is repeatable.

### 3. Delete the target account

Use the admin interface to locate and delete `carlos`. Confirm the Academy success message.

## What to look for

- A route embedded in JavaScript or an inline script.
- A response that returns admin functionality to a normal unauthenticated visitor.
- A successful administrative action without an appropriate role check.

## FFUF alternative

FFUF can discover paths when a route is not disclosed, but it is not needed for this lab because the JavaScript contains the location. If you want to practise controlled discovery, use a small wordlist against your lab only:

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/FUZZ' -w admin-paths.txt -mc all -ac
```

A 200 response is only a lead. Open the route and verify the function and authorization behavior manually.

## Troubleshooting

- **Cannot find the path:** use the browser's page-source view and search the entire document, not just visible text.
- **Path appears in an external script:** open that script from the source and search it too.
- **Panel loads but action fails:** inspect the delete request and its response in Repeater.

## Remediation

Never treat an unpredictable URL as authorization. Enforce role-based access control on the server for both page access and administrative actions. Avoid embedding sensitive routes as a substitute for authentication.

## Check your understanding

1. Why can client-side JavaScript disclose hidden routes?
2. What is the difference between route discovery and authorization?
3. What server-side check should protect the delete action?
