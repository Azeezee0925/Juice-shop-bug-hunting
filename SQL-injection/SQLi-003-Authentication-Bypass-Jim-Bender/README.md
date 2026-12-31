# SQLi-003 — SQL Injection Authentication Bypass (Jim & Bender)

## Summary
A SQL injection vulnerability in the OWASP Juice Shop login endpoint allows authentication without valid passwords. By injecting SQL syntax into the email parameter, the login query can be manipulated to bypass password verification and authenticate as specific users.

This finding was verified against two accounts:
- Jim
- Bender

## Affected Endpoint
`POST /rest/user/login`

## Vulnerable Parameter
`email`

## Vulnerability Type
- SQL Injection (SQLi)
- Authentication Bypass
- CWE-89: Improper Neutralization of Special Elements Used in an SQL Command
- CWE-287: Improper Authentication

## Severity
**High — provisional**

Successful authentication as other users was demonstrated. Final severity depends on the privileges and sensitive data accessible through the affected accounts.

## Testing Environment
- OWASP Juice Shop — local authorized lab
- Burp Suite Repeater
- Browser-based account verification

## Proof of Concept

### Jim Account

Request body:

```json
{
  "email": "jim@juice-sh.op'--",
  "password": "1234"
}
```

Result:
- Login succeeded without Jim's valid password.
- The application authenticated the session as Jim.

### Bender Account

Request body:

```json
{
  "email": "bender@juice-sh.op'--",
  "password": "1234"
}
```

Result:
- Login succeeded without Bender's valid password.
- The application authenticated the session as Bender.

Note: The above requests represent the successful test pattern. Preserve the exact requests and responses from Burp as the primary evidence.

## Technical Explanation

The application appears to construct an SQL query using user-controlled login input without safely parameterizing it.

The injected comment syntax can cause the remaining password condition to be ignored, allowing the query to authenticate the targeted user without validating the supplied password.

## Impact

An attacker may be able to:
- Bypass authentication for known user accounts.
- Access account-specific data and functionality.
- Impersonate users without knowing their passwords.
- Potentially access privileged functionality if an affected account has elevated permissions.

## Evidence

- `request.txt` — successful login requests for Jim and Bender.
- `response.txt` — corresponding server responses.
- `screenshots/` — successful authentication and account identity verification.

## Remediation

- Use parameterized SQL queries / prepared statements.
- Never concatenate user-controlled input into SQL statements.
- Apply secure authentication logic that verifies credentials independently.
- Return generic authentication errors.
- Add regression tests for SQL injection payloads in login fields.

## Status
Confirmed in the local OWASP Juice Shop lab.

## Disclaimer
Testing was performed exclusively against a local OWASP Juice Shop instance for educational and authorized security research purposes.
