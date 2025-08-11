\# Nmap Scan Report – SGTC-HP9.sgtu.local (10.20.18.112)



This document explains the results of an Nmap scan performed on the host \*\*SGTC-HP9.sgtu.local\*\* (`10.20.18.112`). The goal was to discover open ports, running services, OS details, and other network information for security assessment.



---



\## 📌 Scan Overview



\- \*\*Host:\*\* SGTC-HP9.sgtu.local  

\- \*\*IP Address:\*\* 10.20.18.112  

\- \*\*Status:\*\* Host is up (0.0070s latency)  

\- \*\*Network Distance:\*\* 2 hops  

\- \*\*Operating System:\*\* Microsoft Windows (exact version could not be determined)  

\- \*\*Uptime Guess:\*\* ~4.13 days (since Thu Aug 7 2025)  

\- \*\*MAC Address:\*\* `9c:7b:ef:35:88:09` (Hewlett Packard device)  



---



\## 🔍 Open Ports and Services



| Port   | State | Service          | Version / Details |

|--------|-------|------------------|-------------------|

| 135/tcp | open | msrpc            | Microsoft Windows RPC |

| 139/tcp | open | netbios-ssn      | Microsoft Windows NetBIOS session service |

| 445/tcp | open | microsoft-ds?    | Likely SMB file sharing service |

| 3389/tcp| open | ms-wbt-server    | Remote Desktop Protocol (RDP) |

| 5900/tcp| open | vnc              | RealVNC Enterprise (Protocol 4.1) |

| 8083/tcp| open | http             | Jetty 12.0.12 web server |



---



\## 🖥️ Service Details



\### 1. \*\*Microsoft Windows RPC (Port 135)\*\*

\- Used for \*\*Remote Procedure Calls\*\* between Windows services.

\- Commonly found in Windows environments; sometimes targeted for lateral movement in a network.



\### 2. \*\*NetBIOS Session Service (Port 139)\*\*

\- Used for \*\*file and printer sharing\*\* in older Windows networking.

\- May reveal information about network shares and user accounts.



\### 3. \*\*SMB Service (Port 445)\*\*

\- Provides file sharing and network access to resources.

\- SMB version not fully determined; security mode indicates message signing is enabled but \*\*not required\*\* (possible vulnerability).



\### 4. \*\*Remote Desktop Protocol – RDP (Port 3389)\*\*

\- Allows remote login to Windows systems.

\- Detected info:

&nbsp; - \*\*Domain:\*\* SGTU

&nbsp; - \*\*Computer Name:\*\* SGTE-LABPY04

&nbsp; - \*\*Product Version:\*\* 10.0.26100

&nbsp; - \*\*System Time:\*\* 2025-08-11T06:36:57Z



\### 5. \*\*VNC – RealVNC Enterprise (Port 5900)\*\*

\- Provides \*\*remote desktop access\*\*.

\- Protocol version: 004.001  

\- Uses VNC authentication.



\### 6. \*\*Jetty HTTP Server (Port 8083)\*\*

\- Version: 12.0.12  

\- No site title, charset: UTF-8.  

\- `robots.txt` present – disallows `/` (entire site).  

\- Unknown favicon MD5: `23E8C7BD78E8CD826C5A6073B15068B1`



---



\## 🌐 Network Information



\- \*\*Traceroute:\*\*

&nbsp; 1. 10.20.32.1 – 8ms  

&nbsp; 2. SGTC-HP9.sgtu.local (10.20.18.112) – 9ms  



\- \*\*NetBIOS Names:\*\*

&nbsp; - SGTE-LABPY04 (unique \& active)

&nbsp; - SGTU (group \& active)



---



\## ⚠️ Errors \& Limitations



\- Multiple attempts at OS detection failed to give an exact match.

\- NSE script execution aborted due to \*\*nsock\_loop error 10022\*\*.

\- One service (Port 3389) returned unknown fingerprint – could not be fully recognized.



---



\## 📌 Security Notes



\- \*\*SMB signing\*\* not enforced – this can make SMB vulnerable to relay attacks.

\- Multiple remote access services (RDP + VNC) open – increases the attack surface.

\- HTTP Jetty server exposed on a non-standard port – should be checked for misconfigurations.

\- Outdated or unpatched versions of services may be exploitable.



---



\## ✅ Recommendations



1\. \*\*Restrict Access\*\*  

&nbsp;  - Limit RDP, VNC, and SMB to trusted IPs only.

&nbsp;  

2\. \*\*Enforce Strong Authentication\*\*  

&nbsp;  - Enable MFA for RDP/VNC logins.

&nbsp;  

3\. \*\*Update Services\*\*  

&nbsp;  - Patch Jetty, VNC, and Windows services to the latest versions.

&nbsp;  

4\. \*\*Enable SMB Signing\*\*  

&nbsp;  - Enforce signing to prevent man-in-the-middle attacks.



5\. \*\*Monitor Logs\*\*  

&nbsp;  - Watch for suspicious login attempts on RDP and SMB.



---



\## 📅 Scan Metadata



\- \*\*Date of Scan:\*\* 2025-08-11  

\- \*\*Nmap Version:\*\* 7.97  

\- \*\*Command Used:\*\* (Likely) `nmap -Pn -sS -sV -O -p- <target>`  

\- \*\*Scan Duration:\*\* ~66 seconds  

\- \*\*Packets Sent:\*\* 1106 (52.458 KB)  

\- \*\*Packets Received:\*\* 1173 (51.814 KB)  



---



\*This report is meant for internal security auditing purposes only. Unauthorized use of this information is strictly prohibited.\*



