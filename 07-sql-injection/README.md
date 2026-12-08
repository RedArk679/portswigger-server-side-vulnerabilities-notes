# 07 — SQL injection

Official material: [SQL injection](https://portswigger.net/web-security/sql-injection)

## Explain it simply

SQL injection happens when application input changes the structure or meaning of a database query instead of being treated only as data.

```mermaid
flowchart TD
 A[User input] --> B[Application builds database query]
 B --> C[(Database)]
 C --> D[Query result]
 D --> E[Application response]
 B -. Unsafe query construction .-> F[SQL injection risk]
```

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
