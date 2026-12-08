# Lab walkthrough: Remote code execution via web shell upload

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![File upload poster](../../images/file-upload.svg)

**Official lab:** [Remote code execution via web shell upload](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload)

## Objective

Upload a basic PHP web shell through the avatar feature, use it to read the lab file `/home/carlos/secret`, and submit the secret.

## The idea in plain English

The application accepts an uploaded file without checking whether it is a safe image. It stores the file in a web-accessible directory. If the server executes PHP in that directory, requesting the uploaded PHP file runs its code.

This walkthrough is strictly for the isolated Academy lab.

## Credentials

- Username: `wiener`
- Password: `peter`

## Walkthrough

### 1. Locate the upload feature

1. Launch the lab.
2. Log in as `wiener:peter`.
3. Open **My account**.
4. Find the avatar upload form.

### 2. Upload a normal image first

1. Upload an ordinary image.
2. Return to the account page and confirm the avatar preview appears.
3. In Burp HTTP history, locate the GET request that retrieves the avatar.
4. Note the storage path. In this lab it follows the pattern `/files/avatars/<filename>`.

This tells you where the application serves uploaded files.

### 3. Create the lab proof-of-concept file

Create a file named `exploit.php` containing:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

This code reads only the secret file specified in the lab objective and prints its contents.

### 4. Upload the PHP file

1. Use the avatar form to upload `exploit.php).
2. Inspect the upload response in Burp.
3. The vulnerable lab accepts it without enforcing an image-only policy.

### 5. Request the uploaded PHP file

In Repeater, take the avatar GET request you captured earlier and change the path to:

```http
GET /files/avatars/exploit.php HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

Send the request. If PHP is executed, the response body contains the secret.

### 6. Complete the lab

Copy the secret from the response and submit it using the lab banner's solution control.

## What proves the vulnerability?

The uploaded file is stored in a public location and interpreted as server-side code when requested. A normal file download would return the file bytes; execution returns the output of the PHP statement.

## FFUF alternative

FFUF does not replace the multipart upload test. Use Burp Repeater to change the uploaded file and preserve the multipart boundaries. FFUF may help discover a known retrieval path, but in this lab you already observe it from the normal avatar request.

## Troubleshooting

- **Upload rejected:** confirm you are using the lab's avatar form and the exact PHP filename.
- **PHP source is displayed rather than executed:** verify the URL path and note the difference between serving static content and executing server-side code.
- **404:** use the avatar retrieval path observed in HTTP history and replace only the filename.
- **No secret in response:** inspect the full response body and ensure the file contents match the code above.

## Remediation

Allowlist required file types using server-side content inspection, generate server-side filenames, store uploads outside the web root, disable script execution in upload directories, and serve files through a controlled download handler.

## Check your understanding

1. Why did you upload a normal image before the PHP file?
2. What did the avatar GET request reveal?
3. Why is storing an uploaded file under a web-accessible path dangerous?
