# Web Application Security Report: OWASP Juice Shop

[View Pen Testing Report](./Pen%20testing%20Report.md)

**Report by**: Genesis Recinos

## Summary

OWASP Juice Shop is an intentionally insecure web application written in Node.js, Express, and Angular. It includes vulnerabilities from the OWASP Top Ten and other security flaws found in real-world applications. This project serves as a learning guide for understanding and mitigating web application security issues.
For more information on OWASP Juice Shop, visit the [official OWASP Juice Shop page](https://owasp.org/www-project-juice-shop/).

### Approach

The approach for this assessment involved systematically identifying vulnerabilities in the OWASP Juice Shop application. The assessment focused on understanding exploitation techniques, evaluating the severity of each vulnerability, and suggesting remediation strategies to mitigate. Each identified vulnerability was mapped to its corresponding [CWE (Common Weakness Enumeration)](https://cwe.mitre.org/) and evaluated using the [Common Vulnerability Scoring System (CVSS)](https://www.first.org/cvss/) calculator to provide a standardized severity rating.

### Scope

The scope of this security assessment covered the OWASP Juice Shop application, which is an intentionally insecure web application used for educational purposes.The following components were included in the assessment:
- Application endpoints
- User authentication mechanisms
- Data storage practices
- Input validation processes
- Access control measures

### Tools
- [Burp Suite Community Edition](https://portswigger.net/burp)
- [JWT Editor Burp Extension](https://portswigger.net/bappstore/26aaa5ded2f74beea19e2ed8345a93dd)
- [Sqlmap](https://sqlmap.org/)
- [CrackStation](https://crackstation.net/)
- [Hashcat](https://hashcat.net/)
- [JWT.io](https://jwt.io/)
- [FoxyProxy](https://getfoxyproxy.org/)
- [Firefox](https://www.mozilla.org/)
- [Docker](https://www.docker.com/)
- [Kali Linux](https://www.kali.org/)
- [Ubuntu](https://ubuntu.com/)
- [Windows Subsystem for Linux](https://learn.microsoft.com/windows/wsl/)

## Summary of Findings

| Finding # | Severity Level | Finding Name                                          | Severity Score |
|-----------|----------------|-------------------------------------------------------|----------------|
| 1         | High           | Directory Listing Exposure in '/ftp'                  | 7.5            |
| 2         | Medium         | Sensitive Data Exposure in Main.js                    | 5.3            |
| 3         | Critical       | SQL Injection Brute Force in User Login               | 10             |
| 4         | Critical       | SQL Injection in Product Search                       | 9.8            |
| 5         | Critical       | Weak Password Hashing (MD5)                           | 9.1            |
| 6         | High           | Cross-Site Request Forgery (CSRF) in Change Password  | 8.0            |
| 7         | Medium         | DOM XSS in Product Search                             | 5.4            |
| 8         | High           | Broken Access Control in Basket Functionality         | 8.1            |
| 9         | Medium         | Improper Input Validation in Basket Functionality     | 6.5            |
| 10        | High           | Improper Input Validation in File Upload Functionality| 9.8            |
| 11        | High           | Insecure Design and Implementation of JWT             | 7.1            |

## Remediation Summary

As a result of this assessment, there are several opportunities to strengthen the security of the OWASP Juice Shop application. Remediation efforts are prioritized below, starting with those that will likely take the least amount of time and effort to complete. It is essential to ensure that all remediation steps and mitigating controls are carefully planned and tested to prevent any service disruptions or loss of data.

**General Recommendations**
- Implement Proper Access Control: Ensure that all directories and files are properly secured and access is restricted to authorized users only.
- Use Secure Password Hashing Algorithms: Replace MD5 with a more secure hashing algorithm and implement salting and peppering techniques.
- Enforce Strong Input Validation: Validate and sanitize all user inputs to prevent SQL injection and XSS attacks.
- Implement Anti-CSRF Tokens: Ensure that all state-changing requests require a unique token that is verified on the server-side.
- Use Strong JWT Algorithms: Use stronger algorithms such as HS512 for token signing and ensure tokens have a short expiration time.

