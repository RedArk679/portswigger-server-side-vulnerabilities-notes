# 05 — File upload vulnerabilities

Official material: [File upload vulnerabilities](https://portswigger.net/web-security/file-upload)



## Visual learning poster

![file-upload poster](../images/learning-posters/file-upload.svg)

## Visual learning poster

![file upload visual learning poster](../images/learning-posters/file-upload.svg)


## Explain it simply

An upload feature is unsafe when the server trusts the filename, extension, MIME type, or content without validating what is actually stored and how it will be served.

![05-file-upload poster](../images/file-upload.svg)

## What to inspect

- Client-provided filename and extension.
- Content-Type header versus actual content.
- Server-side validation and error messages.
- Storage location and whether uploaded content is executable.
- Whether the server renames files and prevents path manipulation.

In the lab, capture the upload request, replay it in Repeater, change one property at a time, and verify where/how the uploaded file is served. Official [file upload labs](https://portswigger.net/web-security/file-upload).


## FFUF alternative — what it can and cannot do

FFUF is not a practical replacement for Burp Repeater when testing multipart upload bodies, file contents, MIME types or filename handling. Use Repeater to modify one upload property at a time.

FFUF can help with a separate discovery step, such as checking whether a lab exposes a known uploaded-file retrieval path:

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/FUZZ' -w content-paths.txt -mc all -ac
```

- Keep the target restricted to your Academy lab.
- Use only paths relevant to the upload workflow.
- Confirm any result manually; a discovered path does not prove an upload vulnerability.

**Best tool:** Repeater for upload testing; FFUF only for authorized content-path discovery.


## Individual lab walkthroughs

- [Remote code execution via web shell upload](labs/remote-code-execution-via-web-shell-upload.md)
- [Web shell upload via Content-Type restriction bypass](labs/web-shell-upload-content-type-restriction-bypass.md)
