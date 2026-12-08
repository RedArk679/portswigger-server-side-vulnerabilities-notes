# PortSwigger Server-Side Vulnerabilities — Visual Notes & Complete Apprentice Lab Walkthroughs

A practical, visual companion for the official [Server-side vulnerabilities — Apprentice learning path](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice).

**Completion target: all 15 hands-on labs listed in the current 52-item path.** The path's 52 items include learning articles as well as labs; this repository's individual walkthrough collection covers every lab item in that path.

## Start here

1. [Testing methodology](METHODOLOGY.md)
2. [Complete lab index — all 15 labs](LAB-INDEX.md)
3. [Study roadmap and progress tracker](ROADMAP.md)
4. [Burp Suite workflow poster](diagrams/burp-workflow.md)
5. [Visual poster gallery](images/README.md)

## Complete lab walkthroughs

| Topic | Lab walkthroughs |
|---|---:|
| Path traversal | 1 |
| Access control | 5 |
| Authentication | 2 |
| Server-side request forgery (SSRF) | 2 |
| File upload vulnerabilities | 2 |
| OS command injection | 1 |
| SQL injection | 2 |
| **Total** | **15** |

Open [LAB-INDEX.md](LAB-INDEX.md) for every title and direct link.

## Topic notes

| Topic | Overview |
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

The final three topic notes are supplementary study material, not additional labs in this particular 52-item Apprentice path.

## What each walkthrough contains

- Lab objective and required Academy credentials, where applicable
- Plain-English explanation and attack-flow poster
- Reconnaissance and the exact feature/request to locate
- Numbered browser and Burp Suite actions
- Request examples with placeholders for your own lab hostname/session
- What to compare in the response and what confirms the issue
- FFUF alternative or an explanation of why FFUF is not the right tool
- Common mistakes, troubleshooting, root cause and remediation
- Short knowledge check

## Important lab note

PortSwigger creates a unique lab hostname and session for each launch. Replace placeholders such as `YOUR-LAB-ID` and `YOUR-SESSION` with values from your own instance. Never copy another learner's lab secret, session cookie, or generated password.

## Responsible use

These procedures are written for the deliberately vulnerable PortSwigger Academy labs. Use them only in your own lab instance or another environment where you have explicit authorization.

## Official references

- [Server-side vulnerabilities — Apprentice learning path](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice)
- [All Web Security Academy labs](https://portswigger.net/web-security/all-labs)
- [All learning materials](https://portswigger.net/web-security/all-materials)

Independent study notes by RedArk Cyber Labs. Not affiliated with PortSwigger.
