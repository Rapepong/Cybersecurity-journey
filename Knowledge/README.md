# Knowledge: Cyber Security สรุปความรู้

สรุปเนื้อหาด้าน Cyber Security เป็นภาษาไทย (ศัพท์เทคนิคใช้ภาษาอังกฤษ) จากสไลด์ Cybersecurity Essentials 3.0, Cybersecurity Operations, Digital Forensics, Web Security/OWASP และรายงานแล็บ ใช้สำหรับทบทวนความรู้

## รูปแบบของแต่ละไฟล์
ทุกหัวข้อมีส่วนเหมือนกัน 5 ส่วน: **ภาพรวม**, **เนื้อหาละเอียด** (มีเลขหน้าสไลด์อ้างอิง), **คำศัพท์สำคัญ**, **เครื่องมือ (Tools)** และ **จุดสำคัญ**

- ข้อความที่ติดป้าย "(อธิบายเพิ่ม)" เป็นคำอธิบายที่เพิ่มเข้ามา ไม่ได้มาจากสไลด์ต้นฉบับ
- `(?)` คือจุดที่ถอดความไม่แน่ใจ ส่วน `[อ่านไม่ออก]` คือจุดที่อ่านไม่ได้ (ส่วนใหญ่อยู่ในชีทลายมือ)

## รวมทุกหัวข้อ
| ไฟล์ | เนื้อหา |
|---|---|
| [Glossary.md](Glossary.md) | คำศัพท์ 1,167 รายการ เรียงตามตัวอักษร และบอกว่าแต่ละคำมาจากหัวข้อไหน |
| [Tools.md](Tools.md) | เครื่องมือ 279 รายการ พร้อมคำสั่งตัวอย่าง |

## Part 1: พื้นฐาน, Windows และ Labs
| ไฟล์ | หัวข้อหลัก |
|---|---|
| [01_Security-Fundamentals_Risk-Management.md](01_Security-Fundamentals_Risk-Management.md) | CIA Triad, ประเภทผู้โจมตี, Risk Management (ALE/SLE/ARO, Qualitative/Quantitative), Security Controls, Securing Networks, Attacking the Foundation (IP/TCP/UDP) |
| [02_Windows-OS_Endpoint-Protection.md](02_Windows-OS_Endpoint-Protection.md) | Windows architecture, Boot process (POST, BIOS/UEFI, MBR), Registry, Processes/Services, CLI/PowerShell, NTFS/ADS, Antimalware, HIDS/HIPS, EDR, DLP, NGFW, Hardening |
| [03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) | CTF (CyberChef, PDF forensics, OSINT), Cryptography (ROT13, XOR, Base64, AES, PGP), John the Ripper (NT, shadow, zip, rar, ssh), RSA step-by-step, OpenSSL hashing |

## Part 2: Network Defense, SOC, Forensics และ Web Security
| ไฟล์ | หัวข้อหลัก |
|---|---|
| [04_Wireless_Network-Infrastructure_Defense_Access-Control.md](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) | 802.11, WLAN threats, WPA2/WPA3, Firewall, IDS/IPS, ACL, AAA (TACACS+ vs RADIUS), Defense-in-depth, Security policy, BYOD, DAC/MAC/RBAC/ABAC |
| [05_System-Network-Defense_Cloud-Security.md](05_System-Network-Defense_Cloud-Security.md) | Physical security, Biometrics (Type I/II error, CER), Application security, Network hardening, IaaS/PaaS/SaaS, Shared Responsibility, CSA domains |
| [06_Cyber-Operations_SOC_Incident-Response.md](06_Cyber-Operations_SOC_Incident-Response.md) | SOC tiers, SIEM/SOAR, Network monitoring, IDS/IPS, Cyber Kill Chain, Diamond Model, VERIS, NIST Incident Response |
| [07_Digital-Forensics_Web-Security_OWASP.md](07_Digital-Forensics_Web-Security_OWASP.md) | Digital Forensics process, Digital evidence, Forensic tools (FTK Imager, EnCase ฯลฯ), OWASP Top 10 (2021), SQL Injection |

## Cheat Sheets
| ไฟล์ | หัวข้อหลัก |
|---|---|
| [08_Cheat-Sheets.md](08_Cheat-Sheets.md) | ถอดความชีทสรุปลายมือ: Part 1 ครอบคลุม Intro, Attacks, Crypto, Risk, Windows, Endpoint และ Part 2 ครอบคลุม Wireless, Network Security, Defense, Access Control, Cloud, CyberOps, Forensics, OWASP/SQLi |

## หมายเหตุ
- Flag ของโจทย์ในแล็บ (THM / CTF) ปิดไว้เป็น `{•••}` เพื่อไม่ให้เป็นการเฉลยโจทย์
- สไลด์ต้นฉบับมีจุดที่ผิดอยู่บ้าง ในสรุปเขียนตามสไลด์และใส่หมายเหตุกำกับไว้ ตัวอย่างเช่น
  - REG_DWORD ที่สไลด์เขียนว่า "> 32 bits" ค่าที่ถูกคือ 32-bit
  - "Reputation" ควรเป็น Replication
  - "DPL" ควรเป็น DLP
  - "OWAPS" ควรเป็น OWASP
