# Server-side request flow

```mermaid
flowchart LR
 B[Browser / tester] -->|HTTP request| W[Web application]
 W --> V[Input validation]
 V --> A[Application logic]
 A --> F[(Filesystem)]
 A --> D[(Database)]
 A --> S[Internal / external service]
 F --> A
 D --> A
 S --> A
 A -->|HTTP response| B
```

The central testing question is: **which server-side operation does this input influence?**

- Path traversal: filesystem path resolution.
- SQL injection: database query construction.
- SSRF: server-originated network request.
- OS command injection: operating-system command execution.
- XXE: XML parser entity resolution.
