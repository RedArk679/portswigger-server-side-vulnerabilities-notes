# Lab walkthrough: Basic SSRF against the local server

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![SSRF poster](../../images/ssrf.svg)

**Official lab:** [Basic SSRF against the local server](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)

## Objective

Use the product stock-check feature to make the server request its own admin interface, then delete `carlos`.

## The idea in plain English

Your browser cannot directly reach the lab's internal admin page. But the application has a stock-check feature that makes a server-side HTTP request to a URL supplied in a parameter. If you control that URL, you can make the server request a resource that is reachable from itself.

## Walkthrough

### 1. Confirm the admin page is not directly accessible

1. Launch the lab.
2. Try to browse to `/admin` directly.
3. Note that the request is blocked or unavailable.

### 2. Find the stock-check request

1. Open a product page.
2. Click **Check stock**.
3. In Burp HTTP history, find the stock-check request.
4. Send it to Repeater.

The request contains a parameter named `stockApi` (the exact request format may be URL-encoded).

### 3. Make the server request localhost

Change the `stockApi` value to:

```text
http://localhost/admin
```

Send the request. Inspect the response body. It should contain the HTML for the admin interface.

### 4. Identify the delete endpoint

Read the returned HTML and locate the admin action for deleting a user. The lab's action path is:

```text
http://localhost/admin/delete?username=carlos
```

### 5. Trigger the action through the vulnerable feature

Set `stockApi` to the delete URL and resend the stock-check request. The application server makes the internal request on your behalf. Confirm the lab's success message.

## Request pattern

```http
POST /product/stock HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

stockApi=http%3A%2F%2Flocalhost%2Fadmin
```

Use the exact method, path and parameter from your own captured request. The example shows the concept, not a guaranteed full request template.

## FFUF alternative

FFUF is not the best tool for this lab. The important work is changing the destination in one captured request and reading the server's response. Burp Repeater makes that much clearer. Do not use FFUF to probe internal networks outside an explicitly authorized lab.

## Troubleshooting

- If the response still shows stock information, confirm the entire URL parameter was replaced.
- If the application rejects the URL, check whether the original parameter was URL-encoded and let Burp encode it correctly.
- If the admin HTML appears but the delete action fails, copy the exact endpoint and query parameters from the returned page.

## Remediation

Use strict destination allowlists, block loopback and private network destinations after DNS resolution, validate redirects, and enforce egress network controls. Do not accept arbitrary URLs from users.

## Check your understanding

1. Which machine made the request to `localhost`?
2. Why could your browser not access the admin page directly?
3. Why should applications validate the final resolved destination, not just the URL string?
