<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff1a1a,50:8b0000,100:000000&height=160&section=header&text=VAPT%20Full%20Working%20Project&fontSize=36&fontColor=ffffff&fontAlignY=38&desc=Enterprise%20Vulnerability%20Assessment%20%26%20Penetration%20Testing%20Report&descAlignY=62&animation=fadeIn" alt="Header" />

![Nmap](https://img.shields.io/badge/Nmap-C1121F?style=for-the-badge&logo=nmap&logoColor=white)
![Nessus](https://img.shields.io/badge/Nessus-1A1A1A?style=for-the-badge)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-00549E?style=for-the-badge&logo=zap&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4?style=for-the-badge&logo=windows&logoColor=white)

</div>

---

## 📡 About

A complete, self-contained HTML report documenting a full **Vulnerability Assessment & Penetration Testing** engagement against a simulated enterprise environment — Windows Server 2008 R2, Windows Server 2019, Windows 10, and DVWA — following the **PTES** methodology from reconnaissance through remediation.

> ⚠️ **Authorized lab engagement only.** All testing was performed in an isolated, self-owned lab environment for training and portfolio purposes. No production systems were involved.

## 🎯 Engagement Scope

| Phase | What Was Done |
|---|---|
| 🔍 **Reconnaissance** | Host discovery & service enumeration with Nmap |
| 🛡️ **Vulnerability Scanning** | CVSS-scored findings via Nessus Professional |
| ⚔️ **Exploitation** | SMB exploitation (`psexec`) on Windows Server 2008 R2 → SYSTEM-level Meterpreter session |
| 🔑 **Post-Exploitation** | Privilege escalation, credential harvesting (Mimikatz/Kiwi), NTLM hash extraction |
| 🌐 **Web App Testing** | SQL Injection & XSS on DVWA using Burp Suite and OWASP ZAP |
| 📄 **Reporting** | Full findings mapped to severity, impact, and remediation guidance |

## 📖 Full Report

The report itself — `Yaman RedTeam updated_VAPT_HCLTech_Report.html` — is a standalone, styled HTML document (no external dependencies). Download and open it directly in a browser to view the complete write-up with embedded screenshots.

---

<div align="center">

*Also featured live at [yaman-redteam.netlify.app](https://yaman-redteam.netlify.app)*

</div>
