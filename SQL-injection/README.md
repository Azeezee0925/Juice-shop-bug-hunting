# SQL Injection (SQLi) — OWASP Juice Shop

## Overview

This section documents SQL Injection vulnerabilities identified and investigated in OWASP Juice Shop using manual testing and Burp Suite.

The objective is to explore SQL Injection beyond basic payloads, investigate different injection techniques, validate their security impact, and maintain reproducible vulnerability documentation with supporting evidence.

The research covers authentication bypass, data extraction, blind injection, parameter manipulation, API-based injection, and other SQL injection techniques where applicable.

## Testing Environment

| Component | Details |
|---|---|
| Target | OWASP Juice Shop |
| Environment | Local Vulnerable Lab |
| Interception Proxy | Burp Suite Community Edition |
| Browser | Mozilla Firefox |
| Testing Method | Manual HTTP Request Manipulation |
| Database | SQLite (Juice Shop backend) |

## SQL Injection Testing Scope

### 1. Authentication SQL Injection
- Login authentication bypass
- Boolean-based authentication manipulation
- Credential validation bypass
- Authentication behavior under different payloads

### 2. Error-Based SQL Injection
- SQL syntax error behavior
- Database error disclosure
- Error response analysis

### 3. Union-Based SQL Injection
- UNION SELECT injection
- Column count identification
- Data extraction feasibility
- Database structure exploration

### 4. Boolean-Based Blind SQL Injection
- True/false condition testing
- Response behavior comparison
- Conditional data inference

### 5. Time-Based Blind SQL Injection
- Conditional delay testing
- Timing-based inference
- Database-specific delay techniques

### 6. Search and Input-Based SQL Injection
- Product search input testing
- Filter and query parameter testing
- String and numeric parameter manipulation

### 7. API-Based SQL Injection
- JSON body parameter testing
- REST endpoint investigation
- HTTP request modification using Burp Suite

### 8. Advanced SQL Injection Techniques
- Comment-based query manipulation
- Quote handling and escaping
- Encoding variations
- SQLite-specific payload testing
- Injection behavior across different query contexts

### 9. Second-Order SQL Injection
- Stored input investigation
- Delayed query execution scenarios
- Persistent input handling analysis

**Note:** The listed techniques represent the research scope, not confirmed vulnerabilities. Each technique will be tested and documented based on actual results.

## Testing Methodology

1. Identify application functionality and potential SQL injection entry points.
2. Capture the original HTTP request using Burp Suite Proxy.
3. Send the request to Burp Repeater.
4. Identify the input parameter and its expected behavior.
5. Test relevant SQL injection payloads.
6. Compare normal and manipulated responses.
7. Validate successful exploitation and determine its impact.
8. Capture sanitized HTTP requests, responses, and screenshots.
9. Document the finding with reproduction steps and remediation.
10. Maintain a finding status based on reproducible evidence.

## Vulnerability Reports

| Finding ID | Vulnerability | Endpoint | Status |
|---|---|---|---|
| SQLi-001 | Authentication Bypass via SQL Injection | `POST /rest/user/login` | Confirmed |

## Evidence Structure

```text
SQL-Injection/
│
├── README.md
│
├── SQLi-001-Authentication-Bypass/
│   ├── README.md
│   ├── request.txt
│   ├── response.txt
│   └── screenshots/
│       ├── sqli-login-success.png
│       └── invalid-login-401.png
│
└── Future-Findings/
```

## Evidence Requirements

Every documented finding should contain:

- Original HTTP request
- Modified HTTP request
- Successful exploitation response
- Comparison with normal application behavior
- Screenshot evidence
- Reproduction instructions
- Security impact
- Remediation recommendations

Authentication tokens, session cookies, and other sensitive credentials must be redacted before publication.

## Screenshots

### 1. SQL Injection Payload
![SQLi Payload](screenshots/sqli-payload.png)

### 2. Burp Suite Response
![Burp Response](screenshots/burp-response.png)

### 3. Administrator Login
![Admin Login Success](screenshots/admin-login-success.png)

## Disclaimer

All testing is performed against OWASP Juice Shop, an intentionally vulnerable application designed for security education and testing.

This research is conducted in a controlled local environment for educational purposes.

