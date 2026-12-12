<img width="1716" height="957" alt="image" src="https://github.com/user-attachments/assets/adb6a086-a81e-48ee-80c4-b8acec50650c" />
<img width="1237" height="807" alt="image" src="https://github.com/user-attachments/assets/4425917e-9a9c-46b5-9b90-3779a8adeea2" />
<img width="1667" height="926" alt="image" src="https://github.com/user-attachments/assets/9c508d63-f47d-485f-9e20-b84abdf3f9fb" />
<img width="1676" height="1040" alt="image" src="https://github.com/user-attachments/assets/1cc18499-aba9-4736-9761-07dd6c819f0a" />
# Hack The Box – Fawn Writeup

**Platform:** Hack The Box  
**Machine:** Fawn  
**Difficulty:** Very Easy  
**Operating System:** Linux  
**Category:** FTP  
**Status:** Pwned ✅

## 1. Introduction

Fawn is a beginner-friendly Hack The Box machine that introduces the File Transfer Protocol (FTP).

The objective is to identify the FTP service, access it using anonymous authentication, find the flag, and download it.

## 2. Connect to Hack The Box VPN

First, download the OpenVPN configuration file from Hack The Box.

Connect using Kali Linux:

```bash
sudo openvpn yourfile.ovpn
```

Check connectivity with:

```bash
ping <TARGET_IP>
```

## 3. Enumeration

Scan the target to identify open ports and running services.

```bash
nmap -sV <TARGET_IP>
```

**Finding:**
- Port 21 – FTP (File Transfer Protocol)

FTP is used to transfer files between a client and a server.

## 4. FTP Access

Connect to the FTP service:

```bash
ftp <TARGET_IP>
```

When prompted for a username, enter:

```text
Name: anonymous
Password: anonymous
```

Anonymous authentication allows access without a normal user account when enabled by the server.

## 5. Enumerate FTP Files

After successful login, list the available files:

```bash
ls
```

Navigate directories if necessary:

```bash
cd <directory>
```

The directory listing reveals:

```text
flag.txt
```

## 6. Download the Flag

Download the flag file using:

```bash
get flag.txt
```

Exit the FTP session:

```bash
bye
```

Read the downloaded file:

```bash
cat flag.txt
```

The flag is displayed in the terminal.

## 7. Conclusion

Successfully completed the Fawn machine on Hack The Box!

**What I learned:**
- Connecting to Hack The Box using OpenVPN.
- Network enumeration using Nmap.
- Identifying FTP services on port 21.
- Understanding anonymous FTP authentication.
- Enumerating remote directories.
- Downloading files using FTP commands.
- Retrieving and submitting the HTB flag.

## 8. Achievement

Successfully pwned the Fawn machine.

[View My Hack The Box Achievement](https://labs.hackthebox.com/achievement/machine/2309631/393)

---

**Tools Used:** 
- Kali Linux
- OpenVPN
- Nmap
- FTP

**Author:** 4o4Aj4y

#HackTheBox #HTB #CyberSecurity #Fawn #Linux #Nmap #FTP #PenetrationTesting
