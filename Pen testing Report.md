## Installation

To set up OWASP Juice Shop locally, follow the instructions on the [official GitHub repository](https://github.com/juice-shop/juice-shop).

Installation Process:
```
Install Node.js on your computer.

On the command line run git clone https://github.com/juice-shop/juice-shop.git --depth 1.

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

