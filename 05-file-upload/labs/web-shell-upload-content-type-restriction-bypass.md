# Lab walkthrough: Web shell upload via Content-Type restriction bypass

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![File upload poster](../../images/file-upload.svg)

**Official lab:** [Web shell upload via Content-Type restriction bypass](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)

## Objective

Bypass the lab's client-controllable MIME-type check, upload a PHP proof-of-concept file, and retrieve the secret file.

## The idea in plain English

The application checks the uploaded part's `Content-Type` header and trusts that value to decide whether the file is an image. The header is supplied by the client, so it can be changed in Burp. A MIME type is a label, not proof of what the file contains.

## Credentials

- Username: `wiener`
- Password: `peter`

## Walkthrough

### 1. Find and understand the upload request

1. Launch the lab and log in.
2. Open **My account** and upload an ordinary image.
3. Find the `POST /my-account/avatar` request in Burp HTTP history.
4. Send it to Repeater.
5. Inspect the multipart body. Each file part has a `Content-Disposition` header and a `Content-Type` header.

### 2. Prepare the PHP proof of concept

Create `exploit.php` with this lab-specific code:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

### 3. Observe the restriction

Attempt to upload the PHP file normally. The application should reject it and indicate that it only accepts image MIME types.

### 4. Change the MIME header

In the captured multipart request, find the part containing `exploit.php`. Change only that part's content type to:

```http
Content-Type: image/jpeg
```

Keep the filename and PHP body unchanged. Preserve the multipart boundary and other request fields. Send the request.

The lab accepts the file because it trusts the supplied MIME label.

### 5. Execute the uploaded file

Use the avatar retrieval request observed when you uploaded the ordinary image. Change its path to:

```http
GET /files/avatars/exploit.php HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

Send the request. The response should contain the lab secret.

### 6. Complete the lab

Submit the returned secret using the Academy lab banner.

## What to inspect

- The file part's `Content-Type` header, not just the overall request content type.
- The server's upload response.
- The later GET request to the stored file.
- Whether the server executes the PHP body.

## FFUF alternative

FFUF is not suitable for editing multipart file bytes and boundaries. Use Burp Repeater. It is important here to change the file-part MIME header while leaving the payload and boundary intact.

## Troubleshooting

- **Still rejected:** make sure you changed the Content-Type of the file part, not the top-level request header.
- **Malformed multipart request:** do not delete or alter the boundary markers.
- **Upload accepted but no output:** verify the filename in the retrieval URL and inspect the response body.
- **Request contains a stale CSRF token:** refresh the upload page and capture a new request.

## Remediation

Do not trust the client-supplied MIME type. Validate file signatures and content server-side, normalize file names, store files outside executable directories, and prevent server-side script execution for uploaded content.

## Check your understanding

1. Who controls the MIME type in a multipart request?
2. Why does changing `image/jpeg` not turn PHP into a JPEG?
3. Why should uploaded files never be executed by the web server?
