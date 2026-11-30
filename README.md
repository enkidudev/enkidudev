# hey, i'm enkidu.

> the wild man learned to enumerate.

**Offensive security · Penetration testing · Security research**

**HTB CPTS Certified · TCM PJPT Certified · Top 2% on TryHackMe**

I'm pursuing a **BCA in Cyber Security at Lovely Professional University** (graduating in 2028). Most of my time goes into breaking things, building labs, researching vulnerabilities, and writing tools that make security work a little less tedious.

I believe enumeration is an art form. Some people disagree. Those people probably haven't enumerated enough.

[Portfolio](https://enkidudev.github.io/) · [Security writeups](https://github.com/enkidudev/security-writeups) · [LinkedIn](https://www.linkedin.com/in/arman-cybersec/)

---

## what i work on

- **Web & API security:** Authentication and authorization flaws, injection, application testing, and vulnerability research.
- **Active Directory & Windows:** Domain enumeration, Kerberos and NTLM abuse, ACLs, AD CS, lateral movement, and privilege escalation.
- **Network security:** Service enumeration, exploitation, pivoting, and internal infrastructure assessments.
- **Security engineering:** Small tools, realistic attack labs, deception environments, and ways to collect useful evidence.

My approach is simple: enumerate thoroughly, understand the attack path, test the hypothesis, and document the result.

---

## things i've built

### [Shredder](https://github.com/enkidudev/shredder) — reconnaissance without the noise

An evidence-focused enumeration tool built during CPTS preparation. It uses Nmap for service discovery and follow-up checks, supports optional RustScan discovery, preserves scan artifacts, and prioritizes leads with a customizable rulebook.

### [INK](https://github.com/enkidudev/INK) — keep what the terminal forgets

A local-first credential and authentication-evidence notebook for assessments. Separate passphrase-encrypted SQLite notebooks track accounts, secrets, sources, validation notes, and investigation history, with standalone HTML reporting.

### [Houdini](https://github.com/enkidudev/Houdini) — SSH deception lab

A Python/Paramiko SSH honeypot with an interactive simulated Linux shell, session-isolated virtual filesystems, synthetic bait, and JSONL session telemetry. Packaged for controlled local use with Docker.

### [SCOPE](https://github.com/enkidudev/SCOPE) — security record preservation

**Security-Contracted Observability and Preservation.** A local workspace for importing security records, retaining investigation-relevant fields, and comparing full versus retained data sizes. Built with Python, SQLite, JSON, SHA-256, and zlib, with optional Zstandard benchmarks.

### [PhishGuard](https://github.com/enkidudev/PhishGuard) — phishing awareness through practice

An authorized phishing-simulation and awareness platform built for a hackathon. It uses consent-based campaigns, simulated inbox interactions, immediate coaching, baseline and follow-up quizzes, and privacy-conscious reporting. Built with Next.js, TypeScript, Prisma, and SQLite/PostgreSQL.

[Live PhishGuard demo](https://phishguard-quickhealctf.vercel.app/)

---

## labs & practical experience

### Active Directory

I've built and attacked custom Windows domain environments, working through enumeration, credential exposure, Kerberoasting, LLMNR poisoning, NTLM relay, lateral movement, and domain-level attack paths.

### Project Outer Heaven — current Active Directory homelab

My current red-team lab is built around **Outer Heaven**, a Windows Server 2025 Active Directory environment designed for realistic, multi-stage attack paths and focused defender telemetry.

- **Domain:** `corp.outerheaven.test`
- **Domain controller:** `OH-DC01` (`10.77.10.10`) — Active Directory Domain Services, DNS, organizational units, role-based groups, and delegated permissions.
- **Hardening:** SMB signing, enforced LDAP channel binding, a 14-character minimum password policy with account lockout, and logon, process creation, and PowerShell auditing.
- **Next build stage:** Configure and domain-join the Windows 11 workstation `OH-WS01` (planned IP `10.77.10.101`), then develop chained attack paths across the environment.

The aim is to practice **enumeration-first red teaming** against a believable domain, while retaining enough telemetry to understand what the defender would see.

### Hands-on practice

Hack The Box, TryHackMe, and self-built environments have been central to my learning.

Selected HTB machines: `Trick` · `Jeeves` · `Fluffy` · `Administrator` · `POV` · `TombWatcher` · `Authority` · `Redelegate` · `Snoopy` · `Ghost`

---

## CTFs, hackathons & challenge development

- **10 CTF victories**, including **5 national victories**.
- **Top 2% on TryHackMe**.
- **1st place overall** in a cybersecurity hackathon for **PhishGuard**.
- Competition wins include **ROOTBREACH**, **CYBERWAR**, **CYBERTHON**, and **Digital CyberHunt**.

I have also developed forensic challenges and boot2root machines across multiple difficulty levels for **GCS (Ginius Cyber Security Council)**, and received an appreciation letter for those contributions.

---

## independent security research

I work on independent vulnerability discovery and bug bounty research, including **two paid bounty outcomes** and additional reported findings. I care as much about the root cause and reproducibility of an issue as the exploit itself.

---

## certifications

| Certification | Verification |
| --- | --- |
| **Hack The Box Certified Penetration Testing Specialist (CPTS)** | [Credly badge](https://www.credly.com/badges/42d1f8ac-4481-4d7f-9eb0-e23ea241822c/public_url) |
| **Practical Junior Penetration Tester (PJPT)** | [TCM certificate](https://certified.tcm-sec.com/46c7b3fe-52e3-43b5-a6c5-ea89bf292ccb?key=fcabe8ae0bf92ca6dbe77dd2a6c43e98461ed0745e698c32e0cc78facbf94e60#acc.JEde5BY2) |

---

## toolbox

| Area | Tools & technologies |
| --- | --- |
| **Enumeration** | Nmap, RustScan, Masscan, ffuf, Feroxbuster, Gobuster, enum4linux-ng |
| **Web & API** | Burp Suite, SQLmap, Nuclei, Nikto |
| **Active Directory** | NetExec, BloodHound, Impacket, Certipy, Kerbrute, Responder, PowerShell |
| **Exploitation & pivoting** | Metasploit, Evil-WinRM, Ligolo-ng, Hashcat, John the Ripper |
| **Network analysis** | Wireshark, TCP/IP, DNS, SMB, LDAP, Kerberos |
| **Development** | Python, Bash, C, C++, SQL, JavaScript/TypeScript, Docker, SQLite, Git |

I use **C/C++** for DSA and programming practice, and **Python/Bash** for most security automation. I'm also learning **Go**.

---

## writing & what's next

I publish investigations, attack-path walkthroughs, project notes, and lessons learned through my [security writeups](https://github.com/enkidudev/security-writeups) and [portfolio](https://enkidudev.github.io/).

Right now I'm focusing on deeper Active Directory practice, vulnerability research, offensive tooling, and building a portfolio of work I can explain and defend.

The direction: **Red Team Operator first; security researcher in the long run.**

If it has an attack surface, I'll probably enumerate it.

---

## find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arman-cybersec/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white)](https://instagram.com/enkidu.dev)
[![Portfolio](https://img.shields.io/badge/Portfolio-1C8577?logo=githubpages&logoColor=white)](https://enkidudev.github.io/)

<details>
<summary>GitHub activity</summary>

![GitHub stats](https://github-readme-stats.shion.dev/api?username=enkidudev&theme=dark&hide_border=true)

![GitHub streak](https://streak-stats.demolab.com/?user=enkidudev&theme=dark&hide_border=true)

</details>

> still learning. still breaking things. still enumerating.
