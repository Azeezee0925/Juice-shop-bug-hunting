# SQLi-001: Authentication Bypass via SQL Injection

<escape> </escape>

## 1. Vulnerability Overview

| Attribute | Details |
|---|---|
| Finding ID | SQLi-001 |
| Vulnerability | SQL Injection |
| Subtype | Authentication Bypass |
| Severity | Critical |
| Target | OWASP Juice Shop |
| Endpoint | `/rest/user/login` |
| HTTP Method | POST |
| Vulnerable Parameter | `email` |
| Testing Tool | Burp Suite Community Edition |
| Status | Confirmed |
| Environment | Local Vulnerable Lab |

## 2. Description

The login endpoint of OWASP Juice Shop was found vulnerable to SQL Injection through the email parameter.

By manipulating the email input with a SQL injection payload, it was possible to bypass the application's normal authentication process and successfully log in as the administrator without supplying valid administrator credentials.

The vulnerability occurs when user-controlled input is incorporated into a database query without appropriate parameterization or secure query handling.

## 3. Affected Endpoint

```http
POST /rest/user/login
```

### Vulnerable Parameter

| Parameter | Type | Purpose |
|---|---|---|
| email | JSON String | User login identifier |

## 4. Proof of Concept

### Payload

```sql
'abcd' OR 1=1--
```

### Request

```http
POST /rest/user/login HTTP/1.1
Host: 127.0.0.1:42000
Content-Type: application/json

{
  "email": "'abcd' OR 1=1--",
  "password": "1234"
}
```

## 5. Steps to Reproduce

1. Launch OWASP Juice Shop in the local testing environment.
2. Open the application in Firefox configured to use Burp Suite.
3. Navigate to the login page.
4. Enter the SQL injection payload into the email field.
5. Enter an arbitrary password.
6. Submit the login form.
7. Observe the application's authentication behavior.
8. Verify whether administrator access has been granted.

## 6. Observed Results

| Test Case | Result |
|---|---|
| SQL injection payload in email | HTTP 200 OK |
| Invalid login attempt | HTTP 401 Unauthorized |
| Returned identity | `admin@juice-sh.op` |
| Authentication token returned | Yes |
| Administrator login through web interface | Successful |

The injected login request returned an authentication token associated with the administrator account.

The vulnerability was successfully reproduced through the application's normal login interface.

## 7. Security Impact

Successful exploitation may allow an unauthenticated attacker to bypass login authentication and obtain administrator-level access.

Potential consequences include:

- Unauthorized administrative access
- Exposure of sensitive application information
- Access to privileged application functionality
- Compromise of application-level confidentiality and integrity

## 8. Evidence

Supporting evidence is maintained alongside this report.

| Evidence | Description |
|---|---|
| `request.txt` | SQL injection login request |
| `response.txt` | Sanitized server response |
| `screenshots/sqli-login-success.png` | Successful administrator login |
| `screenshots/invalid-login-401.png` | Invalid login comparison |

## 9. Root Cause

The likely root cause is unsafe construction or handling of database queries using user-controlled authentication input.

The precise backend query implementation should be inspected before claiming a specific vulnerable code pattern.

## 10. Remediation

- Use parameterized queries or prepared statements.
- Never concatenate user-controlled input into SQL queries.
- Implement secure authentication logic.
- Ensure user identity is verified independently of injected query conditions.
- Apply least privilege to database access.
- Add regression tests for SQL injection attempts.

## 11. Validation Status

**Confirmed in the local OWASP Juice Shop lab.**

The SQL injection payload successfully bypassed authentication and granted administrator access through the normal web login interface.

## Screenshots

### 1. SQL Injection Payload
![SQLi Payload](screenshots/sqli-payload.png)

### 2. Burp Suite Response
![Burp Response](screenshots/burp-response.png)

### 3. Administrator Login
![Admin Login Success](screenshots/admin-login-success.png)


## 12. References

- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection
- OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
- OWASP SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

