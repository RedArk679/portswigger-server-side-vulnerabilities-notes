# Complete lab index — Server-side vulnerabilities (Apprentice)

**Official path:** [PortSwigger Server-side vulnerabilities — Apprentice](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice)

The current path shows **52 learning items**. These include explanatory learning materials and **15 individual hands-on labs**. This index tracks all 15 lab items, not the 52 reading/learning entries.

## Path traversal — 1 lab

1. [File path traversal, simple case](01-path-traversal/labs/file-path-traversal-simple-case.md)

## Access control — 5 labs

2. [Unprotected admin functionality](02-access-control/labs/unprotected-admin-functionality.md)
3. [Unprotected admin functionality with unpredictable URL](02-access-control/labs/unprotected-admin-functionality-unpredictable-url.md)
4. [User role controlled by request parameter](02-access-control/labs/user-role-controlled-by-request-parameter.md)
5. [User ID controlled by request parameter, with unpredictable user IDs](02-access-control/labs/user-id-controlled-by-request-parameter-unpredictable-user-ids.md)
6. [User ID controlled by request parameter with password disclosure](02-access-control/labs/user-id-controlled-by-request-parameter-password-disclosure.md)

## Authentication — 2 labs

7. [Username enumeration via different responses](03-authentication/labs/username-enumeration-via-different-responses.md)
8. [2FA simple bypass](03-authentication/labs/2fa-simple-bypass.md)

## Server-side request forgery (SSRF) — 2 labs

9. [Basic SSRF against the local server](04-ssrf/labs/basic-ssrf-against-local-server.md)
10. [Basic SSRF against another back-end system](04-ssrf/labs/basic-ssrf-against-another-backend-system.md)

## File upload — 2 labs

11. [Remote code execution via web shell upload](05-file-upload/labs/remote-code-execution-via-web-shell-upload.md)
12. [Web shell upload via Content-Type restriction bypass](05-file-upload/labs/web-shell-upload-content-type-restriction-bypass.md)

## OS command injection — 1 lab

13. [OS command injection, simple case](06-os-command-injection/labs/os-command-injection-simple-case.md)

## SQL injection — 2 labs

14. [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](07-sql-injection/labs/sqli-where-clause-hidden-data.md)
15. [SQL injection vulnerability allowing login bypass](07-sql-injection/labs/sqli-login-bypass.md)

---

## Walkthrough quality checklist

Each page should help you understand and reproduce the lab rather than blindly copy a payload:

- [ ] Identify the relevant application feature and HTTP request.
- [ ] Capture a baseline request and response.
- [ ] Change one input or control at a time.
- [ ] Understand why the test input changes server behavior.
- [ ] Confirm the result from response content or authenticated state, not status alone.
- [ ] Complete the Academy objective in your own instance.
- [ ] Record the root cause and a realistic remediation.
- [ ] Understand whether FFUF is useful or whether Repeater/Intruder is the better fit.

**Progress:** use [ROADMAP.md](ROADMAP.md) to track completion.
