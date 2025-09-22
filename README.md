# Task1
1st Repository 

IP - 192.168.***.250

After checking by nmap syn scanning 

- I got these ports , all of them are open 

->>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn                        ====== PORTS 
445/tcp  open  microsoft-ds?
2869/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)

----------------------------------------------------------------------------------------------------
6 . Research common services running on those ports , i got from scanning ->>>>>>>>>>>>>>>>>>>>>>

| Port     |          Protocol/Service                    |                      Usage                          |
| -------- | -------------------------------------------- | --------------------------------------------------- |
| 20/21    | FTP (File Transfer Protocol)                 | File transfer between systems                       |
| 22       | SSH (Secure Shell)                           | Secure remote login and file transfer               |
| 23       | Telnet                                       | Remote login (not secure, sends data in plain text) |
| 25       | SMTP (Simple Mail Transfer Protocol)         | Sending email                                       |
| 53       | DNS (Domain Name System)                     | Resolving domain names to IP addresses              |
| 67/68    | DHCP (Dynamic Host Configuration Protocol)   | Automatic IP configuration                          |
| 80       | HTTP (HyperText Transfer Protocol)           | Web traffic (insecure)                              |
| 110      | POP3 (Post Office Protocol v3)               | Email retrieval                                     |
| 143      | IMAP (Internet Message Access Protocol)      | Email access                                        |
| 161/162  | SNMP (Simple Network Management Protocol)    | Network device management                           |
| 389      | LDAP (Lightweight Directory Access Protocol) | Directory services (user authentication, etc.)      |
| 443      | HTTPS (HTTP Secure)                          | Encrypted web traffic                               |
| 445      | SMB (Server Message Block)                   | File/printer sharing on Windows                     |
| 3306     | MySQL Database                               | Database service                                    |
| 3389     | RDP (Remote Desktop Protocol)                | Windows remote desktop access                       |

-------------------------------------------------------------------------------------------------------------------
7 .potential security risks ->>>>>>>>>>>>

1. Unauthorized Access

Hackers can use open ports to gain access to services (e.g., SSH, RDP).

Weak or default passwords make it easier for brute force attacks.

2. Data Interception

Services like FTP, Telnet, POP3 transmit credentials and data in plain text, making them easy to sniff.

3. Exploitation of Vulnerabilities

Outdated services on open ports (e.g., SMB, HTTP servers) may contain known exploits that attackers can use.

4. Denial of Service (DoS/DDoS) Attacks

Open services like DNS or NTP can be abused for amplification attacks to overwhelm a system.

5. Information Disclosure

Some ports leak information (e.g., SNMP, SMTP banner grabbing) that attackers can use for reconnaissance.

6. Malware & Ransomware Spread

Open SMB (445) or RDP (3389) ports are commonly used to spread ransomware and worms (e.g., WannaCry).

7. Misuse of Open Relays / Proxies

SMTP (25) misconfiguration can allow spammers to send bulk email.

Open proxy ports may let attackers hide their identity.

