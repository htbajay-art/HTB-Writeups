# 🐊 Hack The Box – Crocodile Write-up

**Platform:** Hack The Box
**Machine:** Crocodile
**Difficulty:** Easy
**Category:** Starting Point – Tier 1
**Author:** Ajay M
**Status:** Completed ✅

🔗 **Achievement:** [HTB Crocodile](https://labs.hackthebox.com/achievement/machine/2309631/404)

---

## 🎯 Introduction

Crocodile is an introductory Hack The Box machine that focuses on FTP enumeration, anonymous authentication, credential discovery, directory brute-forcing, and web application authentication.

The objective is to identify sensitive credentials exposed through an FTP service and use them to access an administrative login panel on the web server.

### Learning Objectives

- Network scanning using Nmap.
- FTP service enumeration.
- Anonymous FTP authentication.
- Downloading files from FTP servers.
- Extracting usernames and passwords.
- Web directory enumeration using Gobuster.
- Discovering hidden login pages.
- Authentication using discovered credentials.

---

## 1. 🔎 Enumeration – Nmap Scan

First, perform an Nmap scan to identify open ports and running services.

**Command:**

```bash
nmap -sC -sV <TARGET_IP>
```

**Options:**

- `-sC` – Runs default Nmap scripts.
- `-sV` – Detects service versions.

**Result:**

```text
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd
80/tcp open  http    Apache httpd 2.4.41
```

**Observation:**

Two open ports were identified:

- **Port 21 – FTP:** Used for transferring files between systems.
- **Port 80 – HTTP:** Hosts the target web application.

The Nmap scan also reveals that anonymous FTP login is allowed.

```text
ftp-anon: Anonymous FTP login allowed (FTP code 230)
```

This indicates that we can access the FTP server without valid user credentials.

---

## 2. 📂 FTP Enumeration

Since anonymous authentication is enabled, attempt to connect to the FTP server.

**Command:**

```bash
ftp <TARGET_IP>
```

Enter the following credentials when prompted:

```text
Username: anonymous
Password: anonymous
```

The server accepts the login successfully.

### Step 1: List Available Files

After connecting, use the following command to list the files available on the FTP server.

```ftp
dir
```

**Discovered Files:**

```text
allowed.userlist
allowed.userlist.passwd
```

These files appear to contain usernames and their associated passwords.

### Step 2: Download the Files

Use the `get` command to download both files.

```ftp
get allowed.userlist
get allowed.userlist.passwd
```

### Step 3: Exit FTP

```ftp
exit
```

### Step 4: Read the Downloaded Files

Check whether the files have been downloaded successfully.

```bash
ls
```

Read the username list:

```bash
cat allowed.userlist
```

Read the password list:

```bash
cat allowed.userlist.passwd
```

**Observation:**

We successfully retrieved a list of usernames and passwords from the FTP server.

These credentials may provide access to another service running on the target.

---

## 3. 🌐 Web Server Enumeration

The Nmap scan identified an HTTP service running on port 80.

Open the target IP address in a browser:

```text
http://<TARGET_IP>
```

The website displays a storefront for a server hosting company.

To identify the technologies used by the website, we can use the Wappalyzer browser extension.

### Wappalyzer

Wappalyzer helps identify:

- Web server technologies.
- Programming languages.
- JavaScript libraries.
- Content management systems.
- Other web technologies.

**Observation:**

The website uses PHP, but browsing the visible pages does not reveal an obvious administrative login panel.

Therefore, we move to directory enumeration.

---

## 4. 🔍 Directory Enumeration – Gobuster

Gobuster is used to discover hidden directories and files on a web server.

**Command:**

```bash
gobuster dir -u http://<TARGET_IP>/ -w /usr/share/wordlists/dirb/common.txt -x php,html
```

**Options:**

- `dir` – Directory and file enumeration mode.
- `-u` – Specifies the target URL.
- `-w` – Specifies the wordlist.
- `-x` – Searches for files with specified extensions.

### Important Discovery

Gobuster identifies an interesting file:

```text
/login.php
```

This appears to be an administrative login page.

Open the discovered page in your browser:

```text
http://<TARGET_IP>/login.php
```

The page displays a login form requesting a username and password.

---

## 5. 🚀 Foothold – Web Application Login

Now we can use the credentials discovered from the FTP server.

### Step 1: Use the Discovered Credentials

Username list:

```text
allowed.userlist
```

Password list:

```text
allowed.userlist.passwd
```

Test the available credential combinations against the discovered login page.

### Step 2: Successful Authentication

After identifying the correct username and password combination, we successfully authenticate to the web application.

**Result:**

We gain access to the Server Manager administrative panel.

The admin panel displays the flag at the top of the page.

---

## 6. 🏁 Flag Retrieval

After successfully logging in to the Server Manager panel, the flag is displayed.

**HTB Crocodile Flag:**

```text
c7110277ac44d78b6a9fff2232434d16
```

\<details> \<summary>Flag – Crocodile\</summary>

`c7110277ac44d78b6a9fff2232434d16`

\</details>

\<badge>Machine Completed ✅\</badge>

---

## 7. 📚 Key Learnings

Through this machine, I learned:

- How to perform network scanning using Nmap.
- How to identify FTP and HTTP services.
- How anonymous FTP authentication works.
- How to navigate FTP directories and download files.
- How to identify exposed username and password lists.
- How to enumerate web directories using Gobuster.
- How to discover hidden PHP login pages.
- How to use discovered credentials to authenticate to a web application.
- Why sensitive files should never be exposed through publicly accessible FTP services.

---

## 8. 🛠️ Tools Used

| Tool       | Purpose                                  |
| ---------- | ---------------------------------------- |
| Kali Linux | Penetration testing environment          |
| Nmap       | Network scanning and service enumeration |
| FTP        | Remote file access                       |
| Gobuster   | Directory and file enumeration           |
| Wappalyzer | Website technology identification        |
| Firefox    | Web application interaction              |

---

## 🏆 Achievement

**Machine:** Crocodile
**Platform:** Hack The Box
**Difficulty:** Easy
**Tier:** Starting Point – Tier 1
**Status:** Completed ✅

🔗 [View My HTB Crocodile Achievement](https://labs.hackthebox.com/achievement/machine/2309631/404)

---

<img width="1496" height="741" alt="image" src="https://github.com/user-attachments/assets/de494154-1d23-4eb7-b892-c87bacd45e65" />


<img width="1885" height="937" alt="image" src="https://github.com/user-attachments/assets/bf18a95b-444a-427d-9b16-b0a377259555" />

<img width="1907" height="717" alt="image" src="https://github.com/user-attachments/assets/8c7373f2-6535-4e82-9917-70ea76c0cf79" />



<img width="1877" height="967" alt="image" src="https://github.com/user-attachments/assets/c953d044-f456-4c77-8b30-713b7fb78e31" />


*This write-up is part of my hands-on cybersecurity learning journey through Hack The Box. Created for educational purposes.*
