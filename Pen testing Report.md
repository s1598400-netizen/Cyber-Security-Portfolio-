## Installation

To set up OWASP Juice Shop locally, follow the instructions on the [official GitHub repository](https://github.com/juice-shop/juice-shop).

Installation Process:
```
Install Node.js on your computer.

On the command line run git clone https://github.com/juice-shop/juice-shop.git 

Go into the cloned folder with cd juice-shop

Run npm install. This only has to be done before the first start or after you changed the source code.

Run npm start to launch the application.

Browse to http://localhost:3000
```
<img width="730" height="695" alt="image" src="https://github.com/user-attachments/assets/470cf201-9696-47c3-9fa0-cc8e83c11a32" />

### 1 - SQL Injection Brute Force in User Login

The login form is vulnerable to SQL injection. By entering `' OR 1=1 --` in the Email field and anything in the password field, the application logs in as the first user in the database (the admin user). By exploiting this vulnerability, the attacker can escalate privileges, gaining administrative access to the application and enabling multiple further attacks.
<img width="482" height="380" alt="image" src="https://github.com/user-attachments/assets/0a1a18d4-bad7-4ac5-9094-15b4672e73c5" />
<img width="877" height="77" alt="image" src="https://github.com/user-attachments/assets/a9f7bb1c-9f0d-4d80-8ab6-df8bef2eba25" />

```
CWE ID:

CWE-89: SQL Injection
Severity: 10 (Critical) - Potential to gain administrative access to the application.
```

Remediation: Find the lines containing the vulnerability and fix. 

Vulnerability Located: Line 15

<img width="1302" height="420" alt="image" src="https://github.com/user-attachments/assets/5f173ca8-234a-46a6-8dd4-0acaf159432d" />

Code that prevents SQL Injection 
<img width="1302" height="247" alt="image" src="https://github.com/user-attachments/assets/5aa0ac2a-5707-4108-8ee9-2dacfb2a6206" />


