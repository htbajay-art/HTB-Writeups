# 🐱 Hack The Box – Meow Machine Writeup

## 📌 Machine Information

| Details | Information |
|---|---|
| Platform | Hack The Box |
| Machine | Meow |
| Difficulty | Very Easy |
| Operating System | Linux |
| Protocol | Telnet |
| Port | 23 |
| Access | Root |
| Status | Completed ✅ |

## 1. 🔗 Connect to Hack The Box VPN

First, I downloaded the OpenVPN configuration file from Hack The Box.

Then, I connected my Kali Linux machine to the HTB VPN using:

```bash
sudo openvpn <your-downloaded-file>.ovpn
```

After successfully connecting, I started the Meow machine and obtained its target IP address.

## 2. 🔍 Network Scanning

I performed an Nmap scan to identify open ports and services.

```bash
nmap -sC -sV <TARGET_IP>
```

**Observation:**
- Discovered an open Telnet service.
- Telnet was running on port 23.

## 3. 🌐 Telnet Connection

After identifying Telnet, I connected to the target machine using:

```bash
telnet <TARGET_IP>
```

The Meow challenge allowed root login through Telnet.

## 4. 🔑 Root Access

I successfully logged in as the root user.

To verify the access:

```bash
whoami
```

**Output:**

```text
root
```

## 5. 📂 Finding the Flag

After gaining root access, I listed the files in the current directory.

```bash
ls
```

The output showed:

```text
flag.txt
```

## 6. 🚩 Capturing the Flag

I used the `cat` command to read the flag file.

```bash
cat flag.txt
```

**Flag:**

```text
b40abdfe23665f766f9c61ecba8a4c19
```

<escape> </escape>
## 🧠 Key Learnings

- Connecting to Hack The Box using OpenVPN.
- Using Kali Linux for penetration testing.
- Network scanning with Nmap.
- Identifying open ports and services.
- Understanding the Telnet protocol.
- Gaining root access in a vulnerable lab environment.
- Navigating the Linux filesystem.
- Capturing flags in Capture The Flag (CTF) challenges.

## 🏁 Conclusion

Successfully completed the **Meow machine** on Hack The Box!

This was a great beginner-level hands-on experience that helped me understand VPN connectivity, network enumeration, Telnet services, Linux commands, and basic penetration testing methodology.

One more machine completed in my cybersecurity journey! 🚀

## 🔗 Achievement

https://labs.hackthebox.com/achievement/machine/2309631/394

## ⚠️ Disclaimer

This writeup is for educational purposes only. All activities were performed within the authorized Hack The Box environment.

#HackTheBox #HTB #Meow #CyberSecurity #KaliLinux #Nmap #Telnet #Linux #CTF #EthicalHacking
