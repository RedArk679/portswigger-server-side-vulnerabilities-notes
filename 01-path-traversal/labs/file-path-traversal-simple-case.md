# Lab walkthrough: File path traversal, simple case

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![Path traversal poster](../../images/path-traversal.svg)

**Official lab:** [File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple)

## Objective

Retrieve the contents of the Linux file `/etc/passwd` by manipulating the filename used to retrieve a product image.

## The idea in plain English

The application expects a filename such as `58.jpg`. The server takes that value and reads a file from an image directory. If it does not safely constrain the final path, directory-navigation sequences can make the server read a file outside that directory.

Think of the image directory as a room. The application should not let a filename use `../` to walk out of that room.

## Before you start

1. Launch your own instance of the Academy lab.
2. Open Burp Suite and use its browser, or configure your browser to proxy through Burp.
3. Browse the home page and open a product.
4. In Burp, go to **Proxy → HTTP history**.

## Walkthrough

### 1. Find the image request

1. In the browser, load a product page.
2. In HTTP history, find a request that retrieves a product image.
3. Look for a request similar to:

```http
GET /image?filename=45.jpg HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

The exact image filename can differ. The important part is the `filename` parameter.

### 2. Send it to Repeater

1. Right-click the image request.
2. Select **Send to Repeater**.
3. Open the Repeater tab.
4. Send the original request once. This is your baseline.
5. Confirm that the response contains image data and a successful status.

### 3. Change only the filename

Replace the filename value with the lab's traversal sequence:

```http
GET /image?filename=../../../etc/passwd HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

Send the request.

### 4. Read the response

A successful response contains text from `/etc/passwd`, rather than image data. Look for familiar account-file entries, commonly including `root:` and other system accounts.

The lab should mark itself solved once the file is retrieved.

## Why the payload works

- `..` means “parent directory”.
- Each `../` moves one directory level upward.
- `/etc/passwd` is the target file on the lab's Linux server.
- The vulnerable application concatenates or resolves the supplied filename without safely restricting the final location.

## What to inspect in Burp

| Signal | Baseline | Traversal request |
|---|---|---|
| Parameter | Image filename | Path traversal string |
| Content type | Usually image | Usually text |
| Response body | Binary image | Account-file text |
| Meaning | Normal file retrieval | Server read outside image folder |

Do not rely on the status code alone. A server can return 200 for both an image and a text file.

## FFUF alternative

FFUF can compare a small, lab-only list of candidate traversal values. It does not replace the reasoning needed to determine the correct path depth.

1. Capture the exact image request and save it as `image.req`.
2. Replace only the filename value with `FUZZ`.
3. Put candidate traversal strings in `traversal-values.txt`.

```bash
ffuf -request image.req -request-proto https -w traversal-values.txt -mc all -ac
```

Use Repeater to inspect any interesting response. Keep the target limited to your Academy lab.

## Common problems

- **404 or empty response:** check the parameter name and the number of parent-directory steps.
- **Image still returned:** confirm you edited the image request, not a page request.
- **Request fails in FFUF:** the saved request may contain expired cookies or other session-specific headers; refresh it in Burp.
- **Only status codes differ:** inspect the body and content type before drawing a conclusion.

## Root cause and remediation

The server trusts a client-controlled path. A secure implementation should map an opaque file identifier to a server-controlled file, canonicalize the resolved path, verify it remains inside the permitted directory, and deny access otherwise.

## Check your understanding

1. Which request contained the user-controlled filename?
2. What does each `../` do?
3. Why is response content more useful than status code alone?

**Completion evidence:** record the request you changed, the response evidence, and the remediation in your lab notes.
