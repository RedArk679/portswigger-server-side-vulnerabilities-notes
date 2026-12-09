# 07 — SQL injection

Official material: [SQL injection](https://portswigger.net/web-security/sql-injection)



## Visual learning poster

![sql-injection poster](../images/learning-posters/sql-injection.svg)

## Visual learning poster

![sql injection visual learning poster](../images/learning-posters/sql-injection.svg)


## Explain it simply

SQL injection happens when application input changes the structure or meaning of a database query instead of being treated only as data.

![07-sql-injection poster](../images/sql-injection.svg)

## Core testing approach

1. Identify an input that affects database-backed content.
2. Capture a baseline request.
3. Send it to Repeater.
4. Change one input in a controlled way.
5. Compare response content and behavior.
6. Determine whether the input is interpreted as SQL syntax.
7. Confirm impact only in the lab and document the query context.

## Defenses

Use parameterized queries/prepared statements and least-privilege database accounts. Do not rely on escaping alone. Official [SQL injection labs](https://portswigger.net/web-security/sql-injection).


## FFUF alternative — lab-only parameter fuzzing

FFUF can send a short list of benign, lab-appropriate SQL test strings to one captured parameter. It is a request fuzzer, not a SQL injection verifier; dynamic responses and database errors require manual interpretation.

1. Capture the request and save a sanitized copy as `sqli.req`.
2. Replace only the parameter value under test with `FUZZ`.
3. Add the lab-prescribed candidate strings to `sqli-candidates.txt`.

```bash
ffuf -request sqli.req -request-proto https -w sqli-candidates.txt -mc all -ac
```

Compare response body, status, length and repeatability in Repeater. For blind SQLi, use the Academy's intended method; FFUF timing differences alone are not proof.

**Best tool:** FFUF for controlled candidate comparison; Repeater for query-context reasoning and confirmation.


## Individual lab walkthroughs

- [SQL injection in WHERE clause allowing retrieval of hidden data](labs/sqli-where-clause-hidden-data.md)
- [SQL injection vulnerability allowing login bypass](labs/sqli-login-bypass.md)
