# 04 — Server-side request forgery (SSRF)

Official material: [SSRF](https://portswigger.net/web-security/ssrf)

## Explain it simply

SSRF occurs when an application makes a server-side request to a destination influenced by user input. The server may be able to reach internal systems that your browser cannot.

```mermaid
flowchart LR
 T[Tester / browser] -->|URL or host input| A[Target application]
 A -->|Server-side request| I[Internal or external destination]
 I --> R[Response / side effect]
 R --> A
 A --> T
```

## What to inspect

- URL fields in image fetchers, importers, previews, and webhook features.
- Requests that cause the backend to retrieve remote content.
- Whether the fetched response is reflected to the browser.
- Whether the server validates destinations and blocks internal address ranges.

## Lab method

1. Identify the feature that fetches a URL.
2. Capture its request in Burp.
3. Send it to Repeater.
4. Record the normal destination and response.
5. In the lab only, test the destination behavior described by the Academy material.
6. Determine whether the server made the request by examining the lab's observable response or completion condition.

Official [SSRF labs](https://portswigger.net/web-security/ssrf).
