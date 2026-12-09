# 10 — Information disclosure

Official material: [Information disclosure](https://portswigger.net/web-security/information-disclosure)


## Visual learning poster

![information-disclosure poster](../images/learning-posters/information-disclosure.svg)

## Explain it simply

Information disclosure occurs when an application reveals information that users do not need and should not receive. The information may help someone understand the system or find further attack paths.

![10-information-disclosure poster](../images/information-disclosure.svg)

## What to inspect

- Verbose error messages and stack traces.
- Debug pages, comments, source maps, and metadata.
- Exposed backup or configuration files.
- Response headers that reveal unnecessary implementation details.

Assess the sensitivity and practical impact; not every disclosed technology detail is a security vulnerability. Official [information disclosure labs](https://portswigger.net/web-security/information-disclosure).


## FFUF alternative — content discovery

FFUF is especially useful for discovering exposed paths and common backup or configuration filenames in an authorized Academy lab.

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/FUZZ' -w content-discovery.txt -mc all -ac
```

- Use a suitable, modest content-discovery wordlist.
- Review status, size, words and lines; filter only after observing the baseline.
- Open interesting results manually and assess whether the content is genuinely sensitive.
- Keep all fuzzing inside the lab hostname.

**Best tool:** FFUF for path discovery; Repeater/browser for confirming the disclosed content and its impact.
