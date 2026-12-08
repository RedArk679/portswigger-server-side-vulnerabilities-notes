# 05 — File upload vulnerabilities

Official material: [File upload vulnerabilities](https://portswigger.net/web-security/file-upload)

## Explain it simply

An upload feature is unsafe when the server trusts the filename, extension, MIME type, or content without validating what is actually stored and how it will be served.

```mermaid
flowchart TD
 A[User uploads file] --> B[Server validates]
 B --> C{Validation and storage safe?}
 C -- Yes --> D[Store safely; serve as inert content]
 C -- No --> E[Unexpected file type or unsafe location]
 E --> F[Possible disclosure or code execution]
```

## What to inspect

- Client-provided filename and extension.
- Content-Type header versus actual content.
- Server-side validation and error messages.
- Storage location and whether uploaded content is executable.
- Whether the server renames files and prevents path manipulation.

In the lab, capture the upload request, replay it in Repeater, change one property at a time, and verify where/how the uploaded file is served. Official [file upload labs](https://portswigger.net/web-security/file-upload).
