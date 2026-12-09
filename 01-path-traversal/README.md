# 01 — Path traversal

Official material: [Path traversal](https://portswigger.net/web-security/file-path-traversal)



## Visual learning poster

![path-traversal poster](../images/learning-posters/path-traversal.svg)

## Visual learning poster

![path traversal visual learning poster](../images/learning-posters/path-traversal.svg)


## Explain it simply

A website may load an image using a filename supplied in a request. If the server uses that input to build a filesystem path without ensuring the final path stays inside the intended directory, the input may point somewhere else on the server.

## Visual model

![01-path-traversal poster](../images/path-traversal.svg)

## Lab walkthrough

The complete step-by-step procedure is in [File path traversal, simple case](labs/file-path-traversal-simple-case.md).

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
