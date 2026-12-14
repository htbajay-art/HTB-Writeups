# 🔐 Hack The Box – Appointment Write-up

## 📌 Machine Information

| Details | Information |
|---|---|
| Platform | Hack The Box |
| Machine | Appointment |
| Difficulty | Very Easy |
| Category | Starting Point – Tier 1 |
| Target IP | `10.129.183.182` |
| Operating System | Linux |
| Main Vulnerability | SQL Injection |
| Attack Type | Authentication Bypass |

**🏆 HTB Achievement:** [Appointment – Completed](https://labs.hackthebox.com/achievement/machine/2309631/402)

---

## 🎯 Introduction

Appointment is a beginner-friendly Hack The Box machine focused on **Web Application Security and SQL Injection**.

The objective is to enumerate the target web server, identify the login page, discover an SQL Injection vulnerability, bypass authentication, and retrieve the flag.

### 🛠️ Tools Used

- Kali Linux
- Nmap
- Firefox Browser
- SQL Injection

---

## 1️⃣ Enumeration – Nmap Scan

First, I performed an Nmap scan to identify open ports and available services.

**Command:**

```bash
nmap 10.129.183.182
```

**Result:**

```text
PORT   STATE SERVICE
80/tcp open  http
```

Only port **80 (HTTP)** was open.

Next, I performed service and version detection.

```bash
nmap -sV -T4 10.129.183.182
```

**Result:**

```text
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
```

**Findings:**
- Port 80 – HTTP
- Web Server – Apache
- Version – 2.4.38
- Operating System Information – Debian

### 📸 Nmap Scan Evidence

<img width="1482" alt="Nmap Enumeration" src="https://github.com/user-attachments/assets/e979d334-bd2f-4d26-b6f7-a74f23892a8e" />

---

## 2️⃣ Web Application Enumeration

After identifying the HTTP service, I accessed the target IP through Firefox.

**URL:**

```text
http://10.129.183.182
```

The website displayed a login page containing:

- Username field
- Password field
- Login button

Since no credentials were available, I examined the login functionality for possible vulnerabilities.

### 📸 Target Website

<img width="1757" alt="Appointment Web Application" src="https://github.com/user-attachments/assets/91b65ca1-65d1-4e89-876f-115f39c87f78" />

---

## 3️⃣ Identifying SQL Injection

The login form accepts username and password inputs.

Applications that directly insert user input into SQL queries without proper validation may be vulnerable to SQL Injection.

For example, a vulnerable PHP application might construct a query like:

```php
SELECT * FROM users
WHERE username='$username'
AND password='$password';
```

If user input is not properly handled, an attacker may manipulate the SQL query and bypass authentication.

### SQL Injection Payload

**Username:**

```text
admin'#
```

**Password:**

```text
abc123
```

### Explanation

- `admin` – Specifies the administrator username.
- `'` – Closes the existing SQL string.
- `#` – Comments out the remaining SQL query in MySQL.

This causes the password verification portion of the query to be ignored.

---

## 4️⃣ Authentication Bypass

I entered the SQL Injection payload into the login form:

```text
Username: admin'#
Password: abc123
```

After submitting the login form, the application accepted the modified SQL query and bypassed the normal authentication process.

I successfully accessed the protected page.

---

## 5️⃣ Flag Capture 🏁

After successful authentication, the website displayed the congratulatory message along with the flag.

**Flag:**

```text
e3d0796d002a446c0e622226f42e9672
```

### 📸 Successful Flag Capture

<img width="922" alt="Appointment Flag" src="https://github.com/user-attachments/assets/be907922-789c-4503-9d68-695a44df2618" />

---

## 🔍 Complete Attack Chain

1. Nmap Enumeration
2. Port 80 Discovery
3. Apache Service Identification
4. Web Application Enumeration
5. Login Page Discovery
6. SQL Injection Identification
7. Authentication Bypass
8. Flag Capture

---

## 📚 Key Learnings

Through this machine, I learned:

- How to perform basic Nmap enumeration.
- How to identify HTTP services and web server versions.
- How to examine login forms for security vulnerabilities.
- How SQL Injection works.
- How SQL comments can manipulate database queries.
- How authentication can be bypassed through insecure SQL queries.

---

## 🛡️ Prevention

Developers can prevent SQL Injection by implementing:

- Parameterized SQL queries.
- Prepared statements.
- Proper input validation.
- Secure authentication mechanisms.
- Least-privilege database accounts.

**Reference:** [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

<details>
<summary>🏆 Final Result – Appointment</summary>

**Platform:** Hack The Box

**Machine:** Appointment

**Status:** Successfully Completed

**Vulnerability:** SQL Injection

**Result:** Flag Captured

</details>

**Machine Completed: Appointment – Hack The Box Starting Point**

*Learning by doing. Securing by understanding.* 🔐
