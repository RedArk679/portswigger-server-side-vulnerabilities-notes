# 06 — OS command injection

Official material: [OS command injection](https://portswigger.net/web-security/os-command-injection)



## Visual learning poster

![os-command-injection poster](../images/learning-posters/os-command-injection.svg)

## Visual learning poster

![os command injection visual learning poster](../images/learning-posters/os-command-injection.svg)


## Explain it simply

Command injection occurs when untrusted input is incorporated into an operating-system command in a way that lets the input alter what the server executes.

![06-os-command-injection poster](../images/os-command-injection.svg)

## What to inspect

- Features that invoke system utilities, such as diagnostics or lookups.
- The request parameter passed to the feature.
- Output, error messages, and controlled evidence of execution.
- Whether the application invokes a shell and safely separates arguments.

In an Academy lab, keep a baseline request, test one controlled input change, and compare the result. Do not test against real systems without explicit authorization.


## FFUF alternative — controlled input variation

FFUF can replay a captured Academy request with a small, purpose-built list of lab-safe test values. It cannot reliably interpret blind or time-based behavior, and it should not be used to run destructive commands.

1. Capture the lab request in Burp and save a sanitized copy as `command-test.req`.
2. Replace only the tested parameter value with `FUZZ`.
3. Put the non-destructive, lab-prescribed test strings in `command-inputs.txt`.

```bash
ffuf -request command-test.req -request-proto https -w command-inputs.txt -mc all -ac
```

Inspect interesting responses manually. For blind/time-delay labs, use Repeater and follow the Academy's exact controlled timing method instead.

**Best tool:** FFUF for a small response-comparison set; Repeater for blind behavior and careful validation.


## Individual lab walkthroughs

- [OS command injection, simple case](labs/os-command-injection-simple-case.md)
