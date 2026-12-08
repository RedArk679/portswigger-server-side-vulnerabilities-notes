# PortSwigger Server-Side Vulnerabilities — Visual Notes & Lab Walkthroughs

A practical, diagram-led study guide for PortSwigger Web Security Academy. Built around a repeatable Burp Suite workflow, plain-English explanations, annotated requests/responses, and lab-by-lab notes.

## Start here

1. [Testing methodology](METHODOLOGY.md)
2. [Study roadmap](ROADMAP.md)
3. [Burp workflow diagram](diagrams/burp-workflow.md)
4. Begin with [Path Traversal](01-path-traversal/README.md)

## Topics

| Topic | Notes |
|---|---|
| Path traversal | [01](01-path-traversal/README.md) |
| Access control | [02](02-access-control/README.md) |
| Authentication | [03](03-authentication/README.md) |
| SSRF | [04](04-ssrf/README.md) |
| File upload | [05](05-file-upload/README.md) |
| OS command injection | [06](06-os-command-injection/README.md) |
| SQL injection | [07](07-sql-injection/README.md) |
| XXE injection | [08](08-xxe-injection/README.md) |
| Business logic | [09](09-business-logic/README.md) |
| Information disclosure | [10](10-information-disclosure/README.md) |

The official Apprentice learning path currently lists 52 learning items. This repository is an independent companion; always use the live Academy page for current lab titles and availability.

## Every lab walkthrough

Each lab record should include: objective and difficulty; simple explanation; attack-flow diagram; reconnaissance; exact Burp actions; baseline and modified HTTP requests; response interpretation; payload explanation; troubleshooting; root cause and remediation; and a knowledge check.

## Visual learning

Diagrams are colourful SVG poster images with numbered steps, icons, arrows and clear security concepts. They render directly on GitHub and remain crisp when resized. See the [poster gallery](images/README.md).

## Responsible use

Practice only in PortSwigger Academy labs, systems you own, or environments where you have explicit authorization. Do not use lab techniques against real targets without written permission.

## Official references

- [Server-side vulnerabilities learning path](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice)
- [All Web Security Academy labs](https://portswigger.net/web-security/all-labs)
- [All learning materials](https://portswigger.net/web-security/all-materials)

Independent study notes by RedArk Cyber Labs. Not affiliated with PortSwigger.
