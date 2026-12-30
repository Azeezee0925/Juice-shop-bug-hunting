# OWASP Juice Shop — Web Application Bug Hunting

A hands-on web application security research project focused on identifying, exploiting, validating, and documenting security vulnerabilities in OWASP Juice Shop using Burp Suite.

The goal is to explore vulnerability classes beyond basic demonstrations, understand their underlying causes, verify their real-world security impact, and maintain structured proof-of-concept documentation.

## Project Objectives

- Identify and investigate vulnerabilities across OWASP Juice Shop.
- Perform manual security testing using Burp Suite.
- Explore vulnerability variations, advanced exploitation techniques, and edge cases.
- Validate findings through reproducible testing.
- Document vulnerabilities with technical evidence, HTTP requests, responses, and screenshots.
- Build a structured web application security research portfolio.

## Target Application

**OWASP Juice Shop**

An intentionally vulnerable web application designed for security training, penetration testing practice, and vulnerability research.

| Property | Details |
|---|---|
| Application | OWASP Juice Shop |
| Testing Environment | Local Lab |
| Primary Tool | Burp Suite |
| Browser | Firefox |
| Testing Approach | Manual Web Application Security Testing |

## Scope of Testing

The project covers multiple vulnerability classes, including:

- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
- Broken Access Control
- Authentication and Authorization Flaws
- Insecure Direct Object References (IDOR)
- API Security Vulnerabilities
- Security Misconfiguration
- Sensitive Information Exposure
- Business Logic Vulnerabilities
- Server-Side Request Forgery (SSRF)
- Client-Side Security Issues
- Other vulnerabilities identified during testing

Each vulnerability class will be investigated independently and documented with evidence.

## Methodology

Each finding follows a structured testing process:

1. **Reconnaissance** — Identify application functionality, endpoints, and input parameters.
2. **Request Interception** — Capture HTTP requests using Burp Suite Proxy.
3. **Manual Testing** — Investigate vulnerable inputs and application behavior.
4. **Payload Testing** — Test relevant vulnerability techniques and variations.
5. **Validation** — Confirm whether the vulnerability is reproducible.
6. **Impact Assessment** — Determine the actual security consequences.
7. **Evidence Collection** — Save sanitized requests, responses, and screenshots.
8. **Documentation** — Prepare a structured vulnerability report.
9. **Remediation Research** — Identify appropriate defensive measures.

## Tools

- OWASP Juice Shop
- Burp Suite Community Edition
- Mozilla Firefox
- Git
- GitHub
- Browser Developer Tools

Additional tools may be introduced as the research progresses.

## Repository Structure

```text
juice-shop-bug-hunting/
│
├── README.md
│
├── SQL-Injection/
│   ├── README.md
│   ├── SQLi-001-Authentication-Bypass/
│   │   ├── README.md
│   │   ├── request.txt
│   │   ├── response.txt
│   │   └── screenshots/
│   └── ...
│
├── Cross-Site-Scripting/
│
├── Broken-Access-Control/
│
├── Authentication/
│
├── API-Security/
│
├── Business-Logic/
│
└── Findings/
    └── confirmed-vulnerabilities.md
```

## Finding Documentation

Every confirmed vulnerability will include:

- Finding ID and title
- Vulnerability category
- Severity and impact
- Affected endpoint and parameter
- Description and technical explanation
- Proof-of-concept payload
- Reproduction steps
- Original and modified HTTP requests
- Relevant HTTP responses
- Screenshots and supporting evidence
- Root cause analysis
- Recommended remediation
- Validation status

## Current Progress

### SQL Injection

| ID | Finding | Status |
|---|---|---|
| SQLi-001 | Authentication Bypass via SQL Injection | Confirmed |

Research is ongoing to identify additional SQL injection vulnerabilities and techniques.

## Disclaimer

This project is conducted against OWASP Juice Shop, an intentionally vulnerable application used for authorized security testing and educational purposes.

All testing is restricted to the local lab environment.

This repository is intended for educational purposes, vulnerability research, and improving web application security knowledge.

