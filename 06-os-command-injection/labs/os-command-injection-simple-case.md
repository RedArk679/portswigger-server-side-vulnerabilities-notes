# Lab walkthrough: OS command injection, simple case

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![OS command injection poster](../../images/os-command-injection.svg)

**Official lab:** [OS command injection, simple case](https://portswigger.net/web-security/os-command-injection/lab-simple)

## Objective

Use the product stock checker to execute the harmless `whoami` command and identify the operating-system user running the application process.

## The idea in plain English

The application builds a shell command using values from the request. If an input is inserted into a shell command without safe separation, shell metacharacters can cause an additional command to run.

## Walkthrough

### 1. Find the stock-check request

1. Launch the lab.
2. Open a product and click **Check stock**.
3. In Burp HTTP history, find the request that submits the product and store identifiers.
4. Send it to Repeater.

### 2. Establish the baseline

Send the original request. Observe the stock-check result and identify the parameter that represents the store. In this lab it is `storeID`.

### 3. Modify the store identifier

Change the `storeID` value to:

```text
1|whoami
```

Example parameter structure:

```http
stockApi=...&productId=1&storeID=1%7Cwhoami
```

Send the request.

### 4. Interpret the output

The response should include the operating-system username running the command. That output is evidence that the server interpreted the pipe as a shell operator and executed `whoami` as a second command.

The lab should mark itself solved.

## Why the payload works

- `1` is the expected store identifier.
- `|` is a shell pipe operator.
- `whoami` prints the current operating-system account.
- The vulnerable server passes the combined value into a shell command.

## FFUF alternative

FFUF can replay a captured lab request with a small, controlled list of non-destructive proof-of-concept values. Save the request as `stock.req`, replace only the `storeID` value with `FUZZ`, and use a lab-only list:

```bash
ffuf -request stock.req -request-proto https -w command-inputs.txt -mc all -ac
```

Use the exact harmless proof-of-concept from the lab and inspect the response manually. Repeater is preferable for the single test because it makes the command output easy to interpret. Do not use destructive commands.

## Troubleshooting

- **Only stock output appears:** confirm you changed `storeID`, not `productId`.
- **Request fails:** let Burp URL-encode the pipe character as needed.
- **No command output:** compare the original and modified response bodies; confirm the request reached the stock-check feature.
- **The output is unexpected:** use the exact lab proof of concept `1|whoami`.

## Remediation

Avoid invoking a shell when a safe library or API exists. If an OS process is required, pass arguments as a structured array, validate inputs against strict allowlists, and run the process with least privilege.

## Check your understanding

1. What does the pipe character do?
2. Why was `whoami` chosen?
3. What makes this a server-side vulnerability rather than a browser issue?
