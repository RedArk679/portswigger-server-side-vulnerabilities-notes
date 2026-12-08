# Study roadmap — Server-side vulnerabilities (Apprentice)

**Official path:** [PortSwigger Server-side vulnerabilities — Apprentice](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice)

The official page currently lists **52 learning items**. This repository provides individual walkthroughs for all **15 hands-on labs** in that path. Work through the official reading material as well as the labs; completing a lab does not mean every learning item is complete.

## Lab progress tracker

### Path traversal

- [ ] [File path traversal, simple case](01-path-traversal/labs/file-path-traversal-simple-case.md)

### Access control

- [ ] [Unprotected admin functionality](02-access-control/labs/unprotected-admin-functionality.md)
- [ ] [Unprotected admin functionality with unpredictable URL](02-access-control/labs/unprotected-admin-functionality-unpredictable-url.md)
- [ ] [User role controlled by request parameter](02-access-control/labs/user-role-controlled-by-request-parameter.md)
- [ ] [User ID controlled by request parameter, with unpredictable user IDs](02-access-control/labs/user-id-controlled-by-request-parameter-unpredictable-user-ids.md)
- [ ] [User ID controlled by request parameter with password disclosure](02-access-control/labs/user-id-controlled-by-request-parameter-password-disclosure.md)

### Authentication

- [ ] [Username enumeration via different responses](03-authentication/labs/username-enumeration-via-different-responses.md)
- [ ] [2FA simple bypass](03-authentication/labs/2fa-simple-bypass.md)

### SSRF

- [ ] [Basic SSRF against the local server](04-ssrf/labs/basic-ssrf-against-local-server.md)
- [ ] [Basic SSRF against another back-end system](04-ssrf/labs/basic-ssrf-against-another-backend-system.md)

### File upload

- [ ] [Remote code execution via web shell upload](05-file-upload/labs/remote-code-execution-via-web-shell-upload.md)
- [ ] [Web shell upload via Content-Type restriction bypass](05-file-upload/labs/web-shell-upload-content-type-restriction-bypass.md)

### OS command injection

- [ ] [OS command injection, simple case](06-os-command-injection/labs/os-command-injection-simple-case.md)

### SQL injection

- [ ] [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](07-sql-injection/labs/sqli-where-clause-hidden-data.md)
- [ ] [SQL injection vulnerability allowing login bypass](07-sql-injection/labs/sqli-login-bypass.md)

## Definition of done for each lab

- [ ] I can explain the vulnerability in plain English.
- [ ] I can find the relevant request without being shown which one.
- [ ] I can capture and explain a baseline request.
- [ ] I can explain every meaningful part of the test input.
- [ ] I can interpret the response without relying only on status or length.
- [ ] I can complete the lab in my own instance without copying a secret.
- [ ] I can explain the root cause and a practical fix.
- [ ] I can explain whether FFUF helped, or why Burp Repeater/Intruder was better.

## Study order

Follow the official path order: Path traversal → Access control → Authentication → SSRF → File upload → OS command injection → SQL injection.

## Supplementary topics

The repository also has overview notes for [XXE](08-xxe-injection/README.md), [business logic](09-business-logic/README.md), and [information disclosure](10-information-disclosure/README.md). They are useful extra study topics, but are not counted among the 15 lab walkthroughs above.
