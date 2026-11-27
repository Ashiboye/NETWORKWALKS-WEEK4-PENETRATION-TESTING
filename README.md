
# Networkwalks Week 4 – Penetration Testing Project

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Penetration%20Testing-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Risk](https://img.shields.io/badge/Risk-Critical-red)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-purple)

## Project Overview

This project was completed as part of the Networkwalks
Cybersecurity Training Programme, Week 4.

The objective was to conduct a black-box penetration
testing assessment of a designated healthcare web
application, identify security vulnerabilities, assess
their potential impact, and recommend appropriate
remediation measures.

## Project Information

| Item | Details |
|---|---|
| Author | Ashiboye Jeffery Amarh |
| Programme | Networkwalks Cybersecurity |
| Project | Week 4 – Penetration Testing |
| Assessment | Black-box penetration testing |
| Duration | 5 days |
| Completion Date | 26 November 2026 |
| Status | Completed |
| Overall Risk | Critical |

## Project Objectives

- Conduct reconnaissance and information gathering.
- Assess web application authentication mechanisms.
- Identify SQL injection vulnerabilities.
- Evaluate access control mechanisms.
- Assess password-protected document security.
- Investigate sensitive metadata exposure.
- Identify insecure storage of database backups.
- Document findings and recommend security improvements.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| Burp Suite | HTTP request and response analysis |
| ffuf | Web content discovery |
| ExifTool | Metadata analysis |
| QPDF | PDF security analysis |
| Password auditing tools | Password strength assessment |
| WHOIS | Domain information gathering |
| Dig / Nslookup | DNS reconnaissance |

## Penetration Testing Methodology

1. Scope and authorization review
2. Reconnaissance and information gathering
3. Web application security assessment
4. Authentication testing
5. Access control assessment
6. Document security analysis
7. Sensitive data exposure assessment
8. Risk classification
9. Remediation and reporting

## Security Findings

| ID | Vulnerability | Severity |
|---|---|---|
| MW4-001 | Username Enumeration | Medium |
| MW4-002 | SQL Injection Authentication Bypass | High |
| MW4-003 | Insecure Direct Object Reference | High |
| MW4-004 | Weak PDF Password Protection | Medium |
| MW4-005 | Sensitive Metadata Leakage | High |
| MW4-006 | Unauthenticated Database Backup Exposure | Critical |

## Risk Assessment

| Severity | Total |
|---|---:|
| Critical | 1 |
| High | 3 |
| Medium | 2 |
| Low | 0 |
| Total | 6 |

## Key Security Recommendations

- Implement parameterized SQL queries.
- Enforce server-side authorization checks.
- Remove database backups from public directories.
- Disable verbose production error messages.
- Sanitize document metadata before publication.
- Enforce strong document password protection.
- Implement consistent authentication error responses.
- Conduct regular vulnerability assessments.

## Project Milestones

- [x] Reconnaissance and information gathering
- [x] Authentication security assessment
- [x] Access control vulnerability assessment
- [x] Document security assessment
- [x] Sensitive data exposure assessment
- [x] Risk assessment and remediation planning
- [x] Final penetration testing report

## Skills Demonstrated

- Ethical hacking
- Web application penetration testing
- Vulnerability assessment
- Linux command-line operations
- Network reconnaissance
- HTTP traffic analysis
- Authentication security testing
- Access control assessment
- Metadata analysis
- Security risk classification
- Technical report writing

## Project Documentation

Supporting documentation is available in the
documentation directory.

- [Testing Methodology](documentation/methodology.md)
- [Security Findings](documentation/security-findings.md)
- [Remediation Recommendations](documentation/remediation.md)

## Ethical and Legal Disclaimer

This project was conducted for educational purposes
under the authorization described in the project brief.

Sensitive patient records, employee information,
credentials, database backups and identifying target
information have been excluded from this public
repository.

The information provided is intended for cybersecurity
education and defensive security awareness.

## Author

**Ashiboye Jeffery Amarh**

Cybersecurity | Computer Networking | Web Development

## Acknowledgements

Special appreciation to Networkwalks for providing
the practical cybersecurity training and project-based
learning opportunity.
