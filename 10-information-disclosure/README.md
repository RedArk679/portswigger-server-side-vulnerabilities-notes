# 10 — Information disclosure

Official material: [Information disclosure](https://portswigger.net/web-security/information-disclosure)

## Explain it simply

Information disclosure occurs when an application reveals information that users do not need and should not receive. The information may help someone understand the system or find further attack paths.

```mermaid
flowchart TD
 A[Request] --> B[Application response]
 B --> C{Unnecessary sensitive detail?}
 C -- No --> D[Expected response]
 C -- Yes --> E[Information disclosure]
 E --> F[Assess sensitivity and impact]
```

## What to inspect

- Verbose error messages and stack traces.
- Debug pages, comments, source maps, and metadata.
- Exposed backup or configuration files.
- Response headers that reveal unnecessary implementation details.

Assess the sensitivity and practical impact; not every disclosed technology detail is a security vulnerability. Official [information disclosure labs](https://portswigger.net/web-security/information-disclosure).
