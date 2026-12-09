# 08 — XML external entity (XXE) injection

Official material: [XXE injection](https://portswigger.net/web-security/xxe)



## Visual learning poster

![xxe-injection poster](../images/learning-posters/xxe-injection.svg)

## Visual learning poster

![xxe injection visual learning poster](../images/learning-posters/xxe-injection.svg)


## Explain it simply

XXE occurs when an application parses attacker-controlled XML and allows external entity references to be resolved unsafely. Depending on parser configuration, this can expose local resources or trigger server-side network requests.

![08-xxe-injection poster](../images/xxe.svg)

## What to inspect

- Endpoints accepting XML or formats that contain XML.
- Whether the request body is parsed as XML.
- Parser errors and other observable behavior.
- Whether external entity resolution is disabled.

Use the intentionally vulnerable Academy environment only. Official [XXE labs](https://portswigger.net/web-security/xxe).


## FFUF alternative — limited XML-body variation

FFUF is not ideal for constructing or understanding complex XML documents. Burp Repeater is normally the better tool. If a lab calls for comparing a few prebuilt XML test bodies, save the captured request as `xxe.req`, place `FUZZ` at the intended XML value, and use a lab-only wordlist.

```bash
ffuf -request xxe.req -request-proto https -w xml-test-values.txt -mc all -ac
```

Use only XML test content explicitly relevant to the Academy lab. Inspect parser responses manually; a server error is not proof of XXE.

**Best tool:** Repeater for XML structure and parser behavior; FFUF only for a small, controlled set of body-value variations.
