# 08 — XML external entity (XXE) injection

Official material: [XXE injection](https://portswigger.net/web-security/xxe)

## Explain it simply

XXE occurs when an application parses attacker-controlled XML and allows external entity references to be resolved unsafely. Depending on parser configuration, this can expose local resources or trigger server-side network requests.

```mermaid
flowchart TD
 A[XML input] --> B[XML parser]
 B --> C{External entity resolution enabled?}
 C -- No --> D[Parse safely / reject]
 C -- Yes --> E[Resolve external entity]
 E --> F[Possible local file or network access]
```

## What to inspect

- Endpoints accepting XML or formats that contain XML.
- Whether the request body is parsed as XML.
- Parser errors and other observable behavior.
- Whether external entity resolution is disabled.

Use the intentionally vulnerable Academy environment only. Official [XXE labs](https://portswigger.net/web-security/xxe).
