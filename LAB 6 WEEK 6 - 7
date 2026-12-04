# LAB-6-VA-
## Lab Report
- The traffic consists only of ICMP ping requests/replies<br>
<img width="1278" height="900" alt="a packet with a data diferent than others" src="https://github.com/user-attachments/assets/a32262c3-c483-4c4f-9569-846c0855f164" /> <br><br>

<img width="1257" height="90" alt="image" src="https://github.com/user-attachments/assets/129bc396-d6a1-42ca-a61b-c6088bd970b2" />


- Most packets contained repeated data.
- Packet 37 contained a different payload. By examining its packet bytes, the hexadecimal data has ASCII string.
- Which would be a Base64 string of U1VDVEYyMDIze2FpX2lzX2Nvb2x9
- I use echo 'U1VDVEYyMDIze2FpX2lzX2Nvb2x9' | base64 -d to decipher.

<br>
<img width="497" height="113" alt="image" src="https://github.com/user-attachments/assets/79242d98-9584-4943-a177-91d41a567f48" />

When decoded:<br>
- Flag = SUCTF2023{ai_is_cool}<br>

## Question 2:
- Opening the file search for ftp -data <br>
  <img width="1919" height="709" alt="Screenshot 2026-05-05 103935" src="https://github.com/user-attachments/assets/aa2a6898-3c2e-42c0-96e6-cbee8eb31dcc" />

- contains a URL: https://tinyurl.com/yr5zprz4
- Opening the URL leads to a Google Doc called "Club Tux" containing symbol images
- It has a pigpen cipher and 
 <img width="1910" height="265" alt="image" src="https://github.com/user-attachments/assets/473e2452-7791-4066-9e9f-01918f70b493" />

I used https://www.boxentriq.com/alphabets/pigpen-cipher to decipher
 <img width="1412" height="877" alt="image" src="https://github.com/user-attachments/assets/a6defec4-25d3-41f4-a281-eff5b8a8cfb0" />

We got `EXMACHINAAVA`

---

## Question 3: NMAP OUTPUT ANALYSIS

1. Port & Service Functionality
  This contains what an attacker can achieve by interacting with the discovered open ports.

  | Port | Service | Potential Attacker Action |
  | :--- | :--- | :--- |
  | 21 | FTP (vsftpd) | Anonymous login, credential brute-forcing, or file theft/backdoor access. |
  | 22 | SSH (OpenSSH) | Remote command-line access via credential stuffing or exploiting weak keys. |
  | 80 | HTTP (Apache) | Information gathering, directory enumeration, and web attacks (SQLi, XSS). |
  | 139/445| netbios-ssn / SMB (Windows 7)| **Lateral Movement:** Stealing hashes, accessing sensitive shares, and remote code execution. |



2. Vulnerability Assessment (Version-Based)
Vulnerabilities that are likely present based on the version:

    - **vsftpd 2.3.4:** Famous for a built-in backdoor (**CVE-2011-2523**). Triggered by a username ending in `:)`, opening a shell on port 6200.
    - **Apache 2.2.8:** A legacy version susceptible to Denial of Service (DoS) and memory exhaustion.
    - **OpenSSH 5.3p1:** Supports outdated cryptography; vulnerable to user enumeration.
    - **SMB (Windows 7 SP1):** High probability of being vulnerable to **EternalBlue (CVE-2017-0144)**, allowing unauthenticated Remote Code Execution.



3. Risk Prioritization (Highest Risk)
  **Highest Risk:** **Port 445 (SMB)**
  **Reasoning:** Port 445 on an unpatched Windows 7 system allows for **Remote Code Execution (RCE)** with **SYSTEM-level privileges**. It also requires no user interaction and provides the attacker with "the keys to the kingdom," allowing them to control the OS and pivot to the rest of the network.

4. Predicted Attack Path
  An attacker would likely follow this logic:
    - **Reconnaissance:** Use HTTP (Port 80) to map the network and identify the OS.
    - **Initial Access:** Exploit the **vsftpd backdoor** or **EternalBlue (SMB)**.
    - **Persistence:** Establish a stable shell.
    - **Privilege Escalation:** Gain SYSTEM/Administrator rights (often automatic with EternalBlue).
    - **Exfiltration/Pivot:** Use SSH or SMB to move laterally to other servers.

5. Recommended Remediation Strategy

  | Priority | Action |
  |----------|--------|
  | 1 | Upgrade vsftpd to version 3.0.5+ or disable FTP completely |
  | 2 | Apply MS17-010 patch (KB4012212) on Windows 7 |
  | 3 | Disable FTP if not needed |
  | 4 | Upgrade Apache to version 2.4.x+ |
  | 5 | Upgrade OpenSSH to latest version |
  | 6 | Implement firewall rules to restrict access to sensitive ports |
  | 7 | Migrate from Windows 7 (EOL since Jan 2020) to Windows 10/11 |
  | 8 | Schedule regular vulnerability scans |

---
## Question 4: OS Fingerprinting (TTL)

### Image 1
<img width="632" height="222" alt="image" src="https://github.com/user-attachments/assets/ef5f1a31-f4c8-4479-bc0e-a7a428f7d842" />

| Field | Value |
|-------|-------|
| **TTL** | 64 |
| **OS** | Linux / macOS / Unix |
| **Reason** | Initial TTL = 64 (default for Linux kernel 2.6+, macOS, BSD). No hops were traversed (pinging localhost), so TTL remains at its default value. |

### Image 2
<img width="356" height="240" alt="image" src="https://github.com/user-attachments/assets/7e091fd1-1d20-4a25-8043-2edb3e6d2697" />

| Field | Value |
|-------|-------|
| **TTL** | 255 |
| **OS** | Cisco Router / Solaris / AIX / Network Device |
| **Reason** | Devices that use initial TTL of 255 include Cisco routers, Solaris operating systems, AIX, and other network infrastructure devices. This is the maximum possible TTL value. |

### Image 3
<img width="648" height="145" alt="image" src="https://github.com/user-attachments/assets/3f5c9429-6048-45bc-b15c-1c8af0d3b033" />

| Field | Value |
|-------|-------|
| **TTL** | 128 |
| **OS** | Windows (Windows 10/8/7/XP, Windows Server) |
| **Reason** | Initial TTL = 128 (default for Windows operating systems). The TTL remains at 128 because the destination is on the same local network with minimal or no router hops. |

---

# Question 5
1. **What is the affected Port number**<br>
    8009 / tcp / ajp13
   
2. **What is the Affected protocol**<br>
    AJP (Apache JServ Protocol)

4. **What is the CVSS Score of vulnerability found**<br>
    **9.8 (Critical)** - CVSS v3.0 Base Score
   
5. **Can you find any exploit related to this vulnerability?**<br>
    **Yes** - "Exploit Available: true", "Exploits are available", "Exploited by Nessus: true"
   
6. **Find CVE for this vulnerability.**<br>
    CVE-2020-1938

<img width="1833" height="515" alt="image" src="https://github.com/user-attachments/assets/e0f44b03-a602-43b7-849d-589606d50553" />

<img width="1881" height="850" alt="Screenshot 2026-12-04 104743" src="https://github.com/user-attachments/assets/dc1eb7a2-17bd-41d3-85ee-f84e2d5dbea2" />

<img width="1915" height="841" alt="Screenshot 2026-12-04 105029" src="https://github.com/user-attachments/assets/85303f77-97fd-472d-b4a8-4cc97d19bb2c" />














 
