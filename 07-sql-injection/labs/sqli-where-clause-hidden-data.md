# Lab walkthrough: SQL injection in WHERE clause allowing retrieval of hidden data

<badge>Apprentice</badge> <badge>PortSwigger Academy</badge>

![SQL injection poster](../../images/sql-injection.svg)

**Official lab:** [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)

## Objective

Manipulate the product category filter so the application displays products that are normally hidden or unreleased.

## The idea in plain English

The application builds a database query using the selected category. If the category value is inserted directly into SQL, an attacker may change the logic of the WHERE clause.

The lab's normal query is conceptually similar to:

```sql
SELECT * FROM products
WHERE category = 'Gifts' AND released = 1
```

## Walkthrough

### 1. Find the category filter request

1. Launch the lab.
2. Open a product category, such as **Gifts**.
3. In Burp HTTP history, find the request that includes the category parameter.
4. Send it to Repeater.
5. Send the original request to establish a baseline.

### 2. Change the category parameter

In Repeater, replace the category value with:

```text
' OR 1=1--
```

The URL-encoded form may appear as:

```text
'+OR+1=1--
```

Use the exact parameter name from your captured request.

### 3. Send and inspect the response

Send the modified request. The response should contain products from multiple categories, including items that were previously hidden by the `released = 1` condition.

Confirm by comparing the product list with the baseline.

## Why the payload works

- The apostrophe closes the original quoted category value.
- `OR 1=1` adds a condition that is always true.
- `--` comments out the remainder of the SQL statement in the lab's database syntax.
- The original category and release restrictions no longer constrain the results as intended.

## What to look for

- Additional products in the response body.
- Products from categories other than the selected one.
- Products that were not visible in the baseline response.
- A consistent difference when the request is repeated.

## FFUF alternative

FFUF can compare a small list of lab-only SQL test strings against the captured category parameter, but it cannot explain the query context. Save the request as `category.req`, replace only the category value with `FUZZ`, and use a short, controlled wordlist:

```bash
ffuf -request category.req -request-proto https -w sqli-category-tests.txt -mc all -ac
```

Inspect response bodies manually. Burp Repeater is the clearest tool for this single known payload.

## Troubleshooting

- **No extra products:** check the exact parameter and preserve the rest of the request.
- **Syntax error:** verify the quote and comment characters were transmitted as intended.
- **Status is still 200:** compare the actual product content; the status code alone does not show whether the query changed.
- **Response differs randomly:** repeat the baseline and test to rule out normal catalog changes.

## Remediation

Use parameterized queries so user input remains data, not SQL syntax. Do not construct SQL by concatenating request values. Apply least-privilege database permissions.

## Check your understanding

1. What part of the original SQL value does the apostrophe close?
2. Why does `1=1` change the filter logic?
3. Why are parameterized queries the correct fix?
