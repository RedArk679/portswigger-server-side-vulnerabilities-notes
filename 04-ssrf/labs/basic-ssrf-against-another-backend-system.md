# Lab walkthrough: Basic SSRF against another back-end system

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![SSRF poster](../../images/ssrf.svg)

**Official lab:** [Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system)

## Objective

Use the stock-check feature to identify the lab's internal admin service on port 8080, then use it to delete `carlos`.

## The idea in plain English

The vulnerable server can reach another machine on its internal network. The browser cannot. By changing the stock-check destination, you can ask the server to contact internal addresses and observe which one responds with the admin interface.

**Scope warning:** the address range and port below are part of this specific PortSwigger lab. Do not adapt this technique to scan networks you do not own or have explicit permission to test.

## Walkthrough

### 1. Capture the stock-check request

1. Launch the lab.
2. Open a product and click **Check stock**.
3. In Burp HTTP history, locate the request containing `stockApi`.
4. Send it to **Intruder**.

### 2. Prepare the internal address

The lab uses an internal range of `192.168.0.X` and the admin service listens on port `8080`.

Set the parameter to the following structure:

```text
http://192.168.0.1:8080/admin
```

In Intruder, highlight only the final octet (`1`) and add a payload position.

### 3. Configure the number payload

1. Select a **Sniper** attack.
2. In Payloads, choose **Numbers**.
3. Set the range from `1` to `255`, with a step of `1`.
4. Start the attack.
5. Sort or filter the results by status code and inspect unusual responses.

The internal host exposing the admin interface should return a successful response (typically 200) and a body containing admin functionality.

### 4. Confirm the admin interface

1. Send the interesting request to Repeater.
2. Inspect the response body to confirm it is the admin page, not just an unrelated 200 response.
3. Identify the delete action.

### 5. Delete Carlos

Change the stock-check destination to the discovered internal host's admin delete endpoint:

```text
http://192.168.0.X:8080/admin/delete?username=carlos
```

Replace `X` with the exact host found in your lab attack. Send the request and confirm completion.

## FFUF alternative

FFUF can vary the final octet if you export the exact captured request and use a numeric wordlist, but Burp Intruder is the recommended tool here because the lab is designed around a numeric payload and lets you sort responses interactively.

If you use FFUF, keep the list restricted to `1` through `255` for this lab and keep the destination path fixed at `/admin`. Do not broaden the range or test other networks.

## Troubleshooting

- **No useful result:** verify port `8080`, the `/admin` path and that the payload position is only the final IP octet.
- **Many 200 responses:** inspect response body and length; a status code is not enough to identify the admin service.
- **Delete request fails:** use the exact discovered host and the endpoint shown in the admin response.

## Remediation

Restrict server-side URL fetches to approved destinations, deny private and loopback ranges, validate DNS results and redirects, and use outbound firewall rules to limit internal access.

## Check your understanding

1. Why did the server have access to an internal service that your browser could not reach?
2. Why was port 8080 part of the destination?
3. Why should a 200 response be inspected before treating it as the admin host?
