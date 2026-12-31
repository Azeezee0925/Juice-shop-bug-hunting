# SQLi-002 — Boolean SQL Injection in Product Search

## Summary

A crafted search parameter appears to alter the SQL logic used by the OWASP Juice Shop product-search endpoint.

A normal search term returns no matching products, while a Boolean-based SQL injection test returns a broad product list. Earlier malformed-input tests also triggered SQLite syntax errors and exposed the generated SQL query.

- **Vulnerability:** SQL Injection (Boolean-based)
- **Target:** OWASP Juice Shop (Local Lab)
- **Endpoint:** `GET /rest/products/search`
- **Parameter:** `q`
- **Database:** SQLite
- **Status:** Confirmed in local lab
- **Severity:** Provisional — High

---

## 1. Description

The product-search endpoint accepts user input through the `q` parameter and searches product names and descriptions.

Testing revealed that specially crafted input could affect the SQL query's syntax and behavior.

A normal search returned an empty result set, while a Boolean logic test returned a broad list of products, including records marked as deleted.

This behavior is consistent with SQL injection caused by unsafe construction of a SQL query using user-controlled input.

## 2. Endpoint

`GET /rest/products/search?q=test123 HTTP/1.1`

Host: `127.0.0.1:42000`

## 3. Baseline Test

**Input:**

```text
test123
```

**Observed response:**

- HTTP Status: `200 OK`
- Response status: `success`
- Data: Empty array

```json
{
  "status": "success",
  "data": []
}
```

This establishes the baseline behavior for a search term with no matching products.

## 4. SQL Injection Test

**Test input:**

```sql
') OR 1=1--
```

**URL-encoded request:**

```http
GET /rest/products/search?q=%27%29%20OR%201=1-- HTTP/1.1
Host: 127.0.0.1:42000
```

### Observed response

- HTTP Status: `200 OK`
- Response status: `success`
- A broad product list was returned.
- The response contained product records with non-null `deletedAt` values.

## 5. SQL Query Disclosure

An earlier malformed-input test caused a SQLite syntax error and revealed the SQL query structure.

**Test input:**

```text
')
```

**Discovered query:**

```sql
SELECT * FROM Products
WHERE (
    (name LIKE '%INPUT%'
    OR description LIKE '%INPUT%')
    AND deletedAt IS NULL
)
ORDER BY name
```

The error response disclosed the generated SQL statement and SQLite error details.

## 6. Technical Explanation

The payload contains:

- `')` — attempts to close the existing SQL string and grouping.
- `OR 1=1` — introduces a condition that is always true.
- `--` — attempts to comment out the remaining SQL on the line.

If the input is interpreted as SQL rather than treated as literal search data, the Boolean condition may broaden the query's result set.

The observed response is consistent with successful query-logic manipulation.

## 7. Impact

The demonstrated impact includes:

- Manipulation of the product-search SQL query.
- Retrieval of a broad product result set despite a search term that normally returns no results.
- SQLite error disclosure revealing internal query structure.
- Bypass of the `deletedAt IS NULL` product visibility filter.

This finding currently demonstrates manipulation of the product-search query. It does not establish database-wide extraction, access to other tables, or server compromise.

### Deleted Product Filter Bypass

A product marked as deleted was tested using two requests:

1. Normal product-name search returned an empty result.
2. Boolean SQL injection returned the same product in the response.

The deleted product was identified as:

- **Product:** Christmas Super-Surprise-Box (2014 Edition)
- **Product ID:** `10`
- **Price:** `29.99`
- **Deleted status:** `deletedAt` was non-null

This demonstrates that the injected search query can bypass the application's intended deleted-product filtering condition.

### Christmas Special Basket Manipulation

Further testing was performed to assess whether the deleted product could be added to a shopping basket.

A request was submitted to:

`POST /api/BasketItems`

The request used the deleted product's ID:

```json
{
  "BasketId": "2",
  "ProductId": 10,
  "quantity": 1
}
```

**Observed result:**

- HTTP Status: `200 OK`
- The response confirmed that Product ID `10` was added to the basket.
- The deleted Christmas product was successfully added through the basket API.

Checkout completion has not yet been confirmed.

This additional test demonstrates that the deleted product was not only discoverable through SQL injection but could also be added to the basket through API manipulation.

## 8. Root Cause

The likely root cause is unsafe SQL query construction in which user-controlled search input is concatenated into a SQL `LIKE` expression.

The implementation should be reviewed to confirm the exact cause.

## 9. Remediation

- Use parameterized SQL queries or prepared statements.
- Treat search input strictly as data, not executable SQL.
- Keep application filtering conditions outside user-controlled SQL fragments.
- Suppress detailed database errors and stack traces from client responses.
- Log database errors securely on the server.
- Add tests for quotes, parentheses, Boolean operators, and SQL comment syntax.
- Enforce product availability and deletion status server-side when creating basket items and processing checkout.

## 10. Evidence

| Evidence | Description |
|---|---|
| Baseline request | Normal search using `test123` |
| Baseline response | HTTP 200 with empty result array |
| Boolean injection request | Crafted `q` parameter |
| Injection response | Broad product list returned |
| SQLite error response | Error and generated SQL disclosed |
| Deleted product response | Christmas product ID 10 returned despite non-null `deletedAt` |
| Basket API request | POST request using Product ID 10 |
| Basket API response | HTTP 200 confirming deleted product added |
| Burp screenshots | Captured request and response evidence |

## 11. Responsible Testing

Testing was performed against an intentionally vulnerable OWASP Juice Shop instance running locally for educational and security research purposes.

No external production systems were targeted.
