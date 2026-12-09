# 04 — Server-side request forgery (SSRF)

Official material: [SSRF](https://portswigger.net/web-security/ssrf)



## Visual learning poster

![ssrf poster](../images/learning-posters/ssrf.svg)

## Visual learning poster

![ssrf visual learning poster](../images/learning-posters/ssrf.svg)


## Explain it simply

SSRF occurs when an application makes a server-side request to a destination influenced by user input. The server may be able to reach internal systems that your browser cannot.

![04-ssrf poster](../images/ssrf.svg)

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


## FFUF alternative — limited destination-value testing

FFUF is not an SSRF scanner and must not be used to probe internal networks. In an Academy lab, it can compare a short list of lab-provided destination values in the captured URL parameter.

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/fetch?url=FUZZ' -w lab-approved-destinations.txt -mc all -ac
```

- Use only destination values explicitly provided or required by the lab.
- Do not substitute private IP ranges, cloud metadata addresses, or unrelated hosts.
- Inspect the backend response and verify the lab's intended evidence in Repeater.

**Best tool:** Repeater for SSRF reasoning and validation; FFUF only for a narrow, authorized list of lab values.


## Individual lab walkthroughs

- [Basic SSRF against the local server](labs/basic-ssrf-against-local-server.md)
- [Basic SSRF against another back-end system](labs/basic-ssrf-against-another-backend-system.md)
