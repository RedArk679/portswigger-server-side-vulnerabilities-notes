# Server-side request flow

![Server-side request flow poster](../images/server-side-request-flow.svg)

The central testing question is: **which server-side operation does this input influence?**

- Path traversal: filesystem path resolution.
- SQL injection: database query construction.
- SSRF: server-originated network request.
- OS command injection: operating-system command execution.
- XXE: XML parser entity resolution.
