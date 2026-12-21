# Security+ SY0-801 Ports & Protocols Cheat Sheet

[← Back to README](README.md)

The ports most often tested on CompTIA Security+, with the transport, purpose, and the security note or secure alternative the exam likes to ask about.

| Port(s) | Protocol | Transport | Purpose | Security note / secure alternative |
| --- | --- | --- | --- | --- |
| 20 / 21 | FTP | TCP | File transfer (20 data, 21 control) | Cleartext credentials. Use **SFTP (22)** or **FTPS (989/990)** |
| 22 | SSH / SFTP / SCP | TCP | Encrypted remote shell and file transfer | Secure replacement for Telnet and FTP. Prefer key-based auth |
| 23 | Telnet | TCP | Remote terminal | Cleartext. Replace with **SSH (22)** |
| 25 | SMTP | TCP | Server-to-server mail relay | Can be cleartext. Use STARTTLS, and restrict open relays |
| 53 | DNS | UDP / TCP | Name resolution (TCP for zone transfers and large responses) | Cleartext. Secure with **DNSSEC**, **DoT (853)**, or **DoH (443)** |
| 67 / 68 | DHCP | UDP | IP address assignment (67 server, 68 client) | Watch for rogue DHCP servers and DHCP snooping |
| 69 | TFTP | UDP | Trivial file transfer (PXE boot, device configs) | No authentication or encryption. Restrict to management networks |
| 80 | HTTP | TCP | Web traffic | Cleartext. Use **HTTPS (443)** |
| 88 | Kerberos | TCP / UDP | Ticket-based authentication (Active Directory) | Protect against Kerberoasting and pass-the-ticket. Keep time synced with NTP |
| 110 | POP3 | TCP | Download email | Cleartext. Use **POP3S (995)** |
| 123 | NTP | UDP | Time synchronization | Time drift breaks Kerberos and log correlation. Protect against NTP amplification |
| 137–139 | NetBIOS | UDP / TCP | Legacy Windows name service and sessions | Disable where not needed. Targeted by reconnaissance |
| 143 | IMAP | TCP | Server-side email access | Cleartext. Use **IMAPS (993)** |
| 161 / 162 | SNMP | UDP | Device monitoring (161 queries, 162 traps) | Use **SNMPv3** (auth + encryption). Avoid default community strings such as `public` |
| 389 | LDAP | TCP / UDP | Directory services | Cleartext or STARTTLS. Use **LDAPS (636)** |
| 443 | HTTPS | TCP | Web over TLS | Encrypted. Also carries **DoH**. Inspect with TLS proxies where policy requires |
| 445 | SMB | TCP | Windows file and printer sharing | Target of EternalBlue/WannaCry. Block at the perimeter and disable SMBv1 |
| 465 | SMTPS | TCP | SMTP over implicit TLS | Secure mail submission/relay |
| 500 / 4500 | IKE / IPsec NAT-T | UDP | IPsec VPN key exchange | Used by site-to-site and remote-access VPNs |
| 514 | Syslog | UDP | Log forwarding | Cleartext and unauthenticated. Use **Syslog over TLS (6514)** |
| 587 | SMTP submission | TCP | Client mail submission | Use STARTTLS with authentication |
| 636 | LDAPS | TCP | LDAP over TLS | Secure alternative to 389 |
| 853 | DNS over TLS (DoT) | TCP | Encrypted DNS | Hides queries from on-path observers |
| 989 / 990 | FTPS | TCP | FTP over TLS | Secure alternative to FTP |
| 993 | IMAPS | TCP | IMAP over TLS | Secure alternative to 143 |
| 995 | POP3S | TCP | POP3 over TLS | Secure alternative to 110 |
| 1433 | Microsoft SQL Server | TCP | Database connections | Never expose to the internet. Restrict to app tiers |
| 1701 | L2TP | UDP | VPN tunneling | Usually paired with IPsec (L2TP/IPsec) |
| 1723 | PPTP | TCP | Legacy VPN | Weak encryption (MS-CHAPv2). Deprecated |
| 1812 / 1813 | RADIUS | UDP | AAA authentication (1812) and accounting (1813) | Shared secret protects the exchange. Consider RadSec (TLS) |
| 3306 | MySQL | TCP | Database connections | Restrict with firewall rules and segmentation |
| 3389 | RDP | TCP / UDP | Remote desktop | Frequent brute-force and ransomware entry point. Put behind VPN/jump host with MFA |
| 5060 / 5061 | SIP / SIP-TLS | TCP / UDP | VoIP signaling | Use TLS (5061) to protect signaling |
| 6514 | Syslog over TLS | TCP | Encrypted log forwarding | Secure alternative to 514 |

## Quick memory tips

- **Cleartext → secure pairs:** 21→22, 23→22, 80→443, 110→995, 143→993, 389→636, 514→6514.
- **Email:** send with 25/465/587, receive with 110/995 (POP3) or 143/993 (IMAP).
- **Directory and identity:** 88 Kerberos, 389/636 LDAP/S, 1812/1813 RADIUS.
- **UDP-heavy services:** 53 (mostly), 67/68, 69, 123, 161/162, 514.

Practice: [Ports Speed Quiz](https://certsimlab.com/sy0-801-ports-quiz) (free, built by this repo's maintainer).
