# 01 — Path traversal

Official material: [Path traversal](https://portswigger.net/web-security/file-path-traversal)

## Explain it simply

A website may load an image using a filename supplied in a request. If the server uses that input to build a filesystem path without ensuring the final path stays inside the intended directory, the input may point somewhere else on the server.

## Visual model

![01-path-traversal poster](../images/path-traversal.svg)

## Lab: File path traversal, simple case — Apprentice

[Open official lab](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice/path-traversal)

### Guided procedure

1. Start the lab and browse a product page.
2. Open Burp **Proxy → HTTP history**.
3. Find the request that loads a product image or other file.
4. Identify the filename parameter/path segment.
5. Right-click → **Send to Repeater**.
6. Send the original request unchanged. This is your baseline.
7. Observe status, content type, response length, and especially the response body.
8. Test the path traversal pattern from the official learning material, adjusting directory depth based on the request's path context.
9. Send the modified request and inspect whether the response contains the designated lab file.
10. A changed status or response length is only a clue. Confirm the actual returned content and the lab completion indicator.
11. Save the exact successful request and explain why it resolved outside the intended directory.

**Walkthrough status:** procedure prepared; exact successful request must be captured from the live lab before it is marked verified.

## Troubleshooting

| Observation | Possible explanation | What to check |
|---|---|---|
| 400 / 403 | Input rejected or access denied | Response body and filtering behavior |
| 404 | File/path does not exist | Target path and directory depth |
| 200 with unexpected content | Different file or error page returned | Body and content type |
| Different response length | Something changed | Inspect body; length is not proof |

## Defenses

- Avoid raw user input in filesystem paths.
- Map public file IDs to server-side filenames.
- Canonicalize the resolved path and verify it remains within the intended directory.
- Apply least-privilege filesystem permissions.
- Do not rely only on a blacklist of traversal strings.

## Knowledge check

1. Which request field controlled the file?
2. What did the baseline return?
3. What evidence proved the target file was returned?
4. Why is status code alone insufficient?
5. What server-side check prevents directory escape?


## FFUF alternative — controlled filename fuzzing

FFUF can automate a small, lab-specific candidate list against the filename parameter. It does not understand filesystem context, so use it to compare responses—not to declare a traversal finding.

```bash
ffuf -u 'https://YOUR-LAB-ID.web-security-academy.net/image?filename=FUZZ' -w traversal-candidates.txt -mc all -ac
```

- Replace the URL and parameter with the request you captured.
- Build the wordlist from traversal patterns taught in the current Academy lab.
- Compare response body, content type and length; inspect interesting results manually in Repeater.
- Do not scan other hosts or use guessed file paths outside the lab.

**Best tool:** Repeater for understanding path depth and validating the returned file; FFUF for repeatable candidate comparison.


## Individual lab walkthroughs

- [File path traversal, simple case](labs/file-path-traversal-simple-case.md)
