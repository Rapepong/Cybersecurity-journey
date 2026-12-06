# เครื่องมือ (Tools) ทั้งหมด Cyber Security

รวมตาราง Tools จากไฟล์สรุป 01–08 ทุกไฟล์ (เครื่องมือด้าน security ที่อยู่ในเนื้อหา/แล็บ)

รวมทั้งหมด 279 รายการ เรียงตามตัวอักษร (คำเดียวกันอาจมีหลายแถวถ้ามาจากหลายไฟล์ เพราะแต่ละบทอธิบายต่างมุมกัน)


## A

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| AAA | ระบบ access control (Authentication, Authorization, Accounting) | ตัวอย่างใบแจ้งยอดบัตรเครดิต (หน้า 31) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Access control, Data classification | ปกป้อง C และ I | หน้า 4–5 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| ACL | กรอง traffic ตามกฎ | Standard / Extended | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| AIS | แชร์ threat indicators อัตโนมัติ | (หน้า 9, 38) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| AlienVault USM | HIDS product (หน้า 32) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| AlienVault USM | ผลิตภัณฑ์ SIEM | โลโก้ (หน้า 23) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| Antimalware (signature-based) | ตรวจจับมัลแวร์ ต้องอัปเดต signature | หน้า 38 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| Antivirus | ซอฟต์แวร์ในรายการ Equipment–Software (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| Antivirus | ใช้ signature-based (ต้องอัพเดทบ่อย) | IDS modes | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Antivirus | อยู่ในรายการ software forensics | Examination | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Antivirus/antimalware, host-based firewall, IDP/IPS | ป้องกัน VM | (หน้า 50) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| Antivirus software | ป้องกันอุปกรณ์ BYOD (หน้า 28) | ไม่มีคำสั่ง | [3. Module11 — Module 11: Understanding Defense](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| ANY.RUN | online interactive sandbox (หน้า 38) | upload malware sample, ได้ screenshots และ report | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| AppLocker | จำกัดโปรแกรมที่รันได้ (หน้า 80) | ใน Local Security Policy | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Automated scanner | ตรวจ configuration ในทุก environment (หน้า 31) | — | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| AV-TEST | รีวิว/ทดสอบ security products (หน้า 24) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| AWS: EC2, AWS Firewall, WAF, Firewall Manager, CloudTrail, CloudWatch, VPC, Transit Gateway, ELB | บริการ compute/security/management/platform (จากภาพ) | (หน้า 25) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| AWS, Google Cloud | ตัวอย่าง public cloud | Module 17 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Azure: Virtual Machine, Azure Firewall, Firewall Manager, Network Watcher, VNet, Load Balancer | เช่นเดียวกัน (จากภาพ) | (หน้า 25) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |

## B

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Biometrics, CCTV, Locks, Fencing, Lighting, Motion detector, Security guards | Physical/technical controls | หน้า 13, 15–16 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| BitLocker | FDE ใน Windows (หน้า 12) | ต้องเปิด TPM ใน BIOS | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| BitLocker To Go | เข้ารหัส removable drives (หน้า 12) | ไม่ใช้ TPM ใช้ password | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |

## C

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| CERT, NCSC | แหล่ง threat intelligence ภาครัฐ | (หน้า 33) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| CERT, SANS, MITRE (และ FIRST, InfoSysSec, (ISC)2, MS-ISAC) | network intelligence communities | (หน้า 34) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| ChatGPT | ช่วยตีความ CMap/Braille mapping | — | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| chkrootkit | ตรวจหาและลบ rootkit บน Linux | (หน้า 42) ไม่มีตัวอย่างคำสั่ง | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| CI/CD tools | แจ้งเตือน component ที่ล้าสมัย (หน้า 34) | — | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| CISA AIS (Automated Indicator Sharing) | แบ่งปัน attack indicators รัฐ–เอกชน ฟรี | หน้า 17 | [Module 02: Securing Networks](01_Security-Fundamentals_Risk-Management.md) |
| CISA, NCSA, NCASM | ติดตามข่าว/แผนด้าน security | Cybersecurity Tasks | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Cisco AMP | endpoint malware protection / HIDS product (หน้า 25, 32) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Cisco AMP / WSA / ESA | ป้องกัน malware / web / email (หน้า 21) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Cisco ASA | L7 firewall + inline IPS (หน้า 4, 13) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Cisco Cybersecurity Report | รายงานประจำปีด้าน security | (หน้า 35) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Cisco ESA | กรอง spam/malicious email (หน้า 25) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Cisco IOS IPS | IPS software บน router (หน้า 13) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Cisco PSIRT | ทีม/แหล่งข้อมูลตอบสนองเหตุความปลอดภัยผลิตภัณฑ์ | หน้า 5 | [Module 02: Securing Networks](01_Security-Fundamentals_Risk-Management.md) |
| Cisco Talos | threat intelligence (หน้า 4, 21) | — | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Cisco Talos | threat intelligence service แชร์ vulnerabilities, IOC | (หน้า 36) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Cisco Talos Intelligence Group website | ช่วยพัฒนาและใช้เทคนิคลดภัยคุกคาม (threat intelligence) | หน้า 5 | [Module 02: Securing Networks](01_Security-Fundamentals_Risk-Management.md) |
| Cloud RADIUS + IdP (Okta, Azure, Google Workspace, Active Directory) | AAA ผ่าน cloud (หน้า 38) | ภาพประกอบเท่านั้น | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| cmd.exe (Command Prompt) | CLI รันโปรแกรม/จัดการไฟล์ (หน้า 5, 49) | พิมพ์ `cmd` ใน Windows Search; คำสั่ง `dir`, `cd`, `cd ..`, `cd \`, `copy`, `del`, `find`, `mkdir`, `ren`, `help`, `help command` (หน้า 6) | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| CrypTool – RSA step-by-step | เดินขั้นตอน RSA (p,q,n,φ,e,d, encrypt) | (เว็บ) `rsa-step-by-step` | [RSA DemonstrationLab](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| CrypTool – Web OpenSSL | ทำ hash/เข้ารหัส (shell จำลอง) | `openssl dgst -sha1`, `-md5`, `-sha256` | [RSA DemonstrationLab](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| Cuckoo Sandbox | malware analysis sandbox ฟรี (หน้า 37) | github.com/cuckoosandbox | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| CVE | ฐานข้อมูลช่องโหว่แบบตั้งชื่อมาตรฐาน | (หน้า 39) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| CyberChef | ถอด cipher หลายชั้น (Challenge 1) | Recipe: From Base64 → From Decimal → From Base64 → From Binary | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| CyberChef | เครื่องมือหลักทั้งแล็บ | ROT13, XOR, To/From Base64, Fork, Remove null bytes, AES Decrypt, Generate PGP Key Pair, PGP Encrypt, PGP Decrypt | [Cryptography Lab](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| Cybersecurity checklist (2FA, strong passwords, pen test, backup ฯลฯ) | งาน cybersecurity ที่องค์กรควรทำ | หน้า 15 | [Module 02: Securing Networks](01_Security-Fundamentals_Risk-Management.md) |

## D

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| dig | query ข้อมูล DNS | ระบุชื่อเครื่องมือ (หน้า 18) ไม่มีตัวอย่างคำสั่ง | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Disk Cloning/Imaging Tool (Hardware) | ทำสำเนาพยานหลักฐาน (หน้า 19) | — (ภาพอุปกรณ์) | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| Disk Cloning/Imaging Tool, Write blocker, Mobile Forensics Tool Kit | hardware สำหรับ forensics | Examination – Readiness | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Docker | สร้าง/ส่งซอฟต์แวร์เป็น container (OS-level virtualization) | (หน้า 6) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| Docker (container) | รัน app แบบ container | Module 17 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |

## E

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| `echo` / `more` / `dir /r` | สร้าง/อ่าน/แสดง ADS (หน้า 23) | `echo "Alternate Data Here" > Testfile.txt:ADS`, `more < Testfile.txt:ADS`, `dir /r` | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| EFS | เข้ารหัสไฟล์/โฟลเดอร์/drive (หน้า 12) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Elasticsearch (Elastic) | ผลิตภัณฑ์ที่ใช้เป็น SIEM | โลโก้ (หน้า 23) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| EnCase | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| Encryption | เข้ารหัสข้อมูล | หน้า 15, 33 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| Encryption (file/container/database/partition/disk level) | ปกป้อง Confidentiality / Data at rest | หน้า 4, 18 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| Event Viewer | ดู log application/security/system (หน้า 74-75) | Windows Logs, Application and Services Logs | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Event Viewer | ดู log (ID 4624 สำเร็จ, 4625 ล้มเหลว) | Windows | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |

## F

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| `file` | เช็คชนิดไฟล์ | `file secret-meeting-notes.pdf` | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| file / cat / xdg-open | ดูชนิด/เนื้อหาไฟล์ | `file id_rsa`, `cat flag.txt` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| File Explorer + UNC | เชื่อมต่อ SMB share (หน้า 66-67) | `\\servername\sharename\file` | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| FileVault / Apple Data Protection | เข้ารหัส storage บน Apple (หน้า 14) | ใช้ hardware AES engine | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| "Find my Device" | ระบุตำแหน่ง + remote wipe (หน้า 28) | ไม่มีคำสั่ง | [3. Module11 — Module 11: Understanding Defense](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Find My Mac | ตามหา, ล็อก, ลบเครื่อง Mac (หน้า 15) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| FireEye, Recorded Future, CrowdStrike | commercial threat intelligence feeds | (หน้า 33, 37) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Firewall | กรองทราฟฟิกเครือข่าย | หน้า 15 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| Firewall, IDS, Authentication | Technical controls (IDS = detective) | หน้า 13, 15 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| Firewall / IDS / IPS | กรองและตรวจจับ pkt จากภายนอก | ใช้ใน Defending Against Atks | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Firewall / IDS / IPS / ACL / VPN (IPsec) | อุปกรณ์และบริการความปลอดภัยเครือข่าย | (หน้า 44-48) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| Firewalls / IDS | ตรวจจับการโจมตี ICMP และแจ้งเตือน | หน้า 11 | [Module 03: Attacking the Foundation](01_Security-Fundamentals_Risk-Management.md) |
| Firewalls, malware scanners, IDS, data encryption, integrity auditing | ชั้นการป้องกันใน Defense-in-Depth | (หน้า 25) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Firewalls (Stateless, Stateful, App Gateway, NGFW, Host-based, Transparent, Hybrid, ZPF) | ควบคุม traffic ระหว่างเครือข่าย | Module 6 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Flow logs | monitor traffic ที่ network interface | (หน้า 29) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| Frameworks: NIST SP 800-39, 800-30, 800-34, 800-111, FRAP, OCTAVE, ISO/IEC 27005, 27031, ISO 22301 | กรอบ/มาตรฐานบริหารความเสี่ยงและ BCP | หน้า 18, 25–26, 35, 67–70 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| FTK | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| FTK, FTK Imager, EnCase, X-Ways Forensics, MacQuisition, IEF | software สำหรับ forensics | Examination – Readiness | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| FTK Imager | ซอฟต์แวร์ forensic ที่อยู่ในรายการ Equipment–Software (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น (อธิบายเพิ่ม: ใช้ทำ imaging) | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |

## G

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Gatekeeper | ตรวจ software signed/notarized (หน้า 15) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Google Cloud: Compute Instance, Cloud Armor, GCP Firewall, DLP, Load Balancer, VPC | เช่นเดียวกัน (จากภาพ) | (หน้า 25) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| Google Phishing Quiz | ทดสอบความตระหนักเรื่อง phishing | phishingquiz.withgoogle.com (หน้า 42) | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| Google search | หาข้อมูลเริ่มต้นของเป้าหมาย (recon) | ขั้น information query (หน้า 18) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Google search operator `site:` | ค้นหาเฉพาะโดเมน (ใช้ในกรณีศึกษาลิงก์พนันบน .go.th) | `site:go.th` + คำค้นพนันออนไลน์ (หน้า 22) | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| GPUs | ใช้ crack hash จากฟังก์ชันที่ง่ายหรือเร็วเกินไป (หน้า 21) | — | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |

## H

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Hard Disk, Flash Drive, Workstation | เก็บสำเนาและใช้ประมวลผล (หน้า 17) | ตั้ง Power Option ไม่ให้ Workstation เข้า Sleep (หน้า 30) | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| Hash functions (MD5, SHA-1, SHA-256, SHA-512) | ตรวจ integrity | (หน้า 40) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| HashiCorp Vault | secrets management: เก็บ tokens, passwords, certificates, keys; encryption as a service (หน้า 33, โน้ตในสไลด์) | ไม่มีคำสั่ง | [4. Module13 — Module 13: Access Control](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| hash-id.py | ระบุชนิดของ hash | `python hash-id.py` | [Introduction to John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| hash-id.py | ระบุชนิด hash | `python hash-id.py` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| Hash, MAC, Digital signature | ตรวจสอบ Integrity | หน้า 5 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| HIDS / HIPS / EDR / DLP / NGFW | ป้องกัน endpoint และ nw | Module 9 | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Honeypot | ถูกประเมินประสิทธิภาพในตัวอย่าง qualitative analysis | หน้า 48 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| Host-based firewall, IDS/IPS, antimalware | ป้องกัน VM | Protecting VMs | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Hypervisor | รันหลาย OS บนเครื่องเดียว | Type 1 / Type 2 (หน้า 4) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| Hypervisor (Type I / II) | สร้าง VM | Module 17 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |

## I

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| IAM services | จัดการ credential, authentication, authorization | (หน้า 29) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| IAM, VPC | ควบคุมตัวตน / แยกเครือข่ายบน cloud | Module 17 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| IBM QRadar SIEM | ผลิตภัณฑ์ SIEM | โลโก้ (หน้า 23) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| ICMP ACL filtering | กรอง ICMP ที่ network edge กัน probing จากอินเทอร์เน็ต | หน้า 11 | [Module 03: Attacking the Foundation](01_Security-Fundamentals_Risk-Management.md) |
| IEF | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| Inventory checklist | กันอุปกรณ์ที่เปิดทิ้งไว้แล้วลืม | Threats to Devices | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| IPinfo.io | หา geolocation ของ IP | — | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| IPS (Intrusion Prevention System) | ป้องกันการบุกรุก | หน้า 15 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| iptables | Linux firewall (Netfilter) (หน้า 29) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| iptables / nftables | firewall ของ Linux | nftables เป็น version ใหม่กว่า | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |

## J

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Java Serial Killer | เครื่องมือที่ผู้โจมตีใช้ทำ RCE ผ่าน insecure deserialization (หน้า 39) | ผู้โจมตีเห็น signature "r00" (base64) แล้วใช้เครื่องมือนี้ | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| John the Ripper | crack password | `john --wordlist=... hash.txt`, `john --show`, `john --list=formats`, `john --restore` | [Introduction to John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| John the Ripper | crack ทุก hash | `john --format=... --wordlist=... file`, `john --single`, `john --show` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |

## K

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Kali Linux | ระบบที่ใช้ทำ Challenge 2 | — | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| Kali Linux | Linux distribution ที่รวม penetration testing tools | (หน้า 33) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| Kaspersky Cyberthreat Real-Time Map | แสดงการโจมตีเครือข่ายปัจจุบันแบบ interactive | ค้นหา "cyber threat maps" (หน้า 4) | [Module 02: Securing Networks](01_Security-Fundamentals_Risk-Management.md) |
| Kibana, Elasticsearch | เครื่องมือวิเคราะห์ใน Security Onion (หน้า 18) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Kubernetes | จัดการ containers | (หน้า 6) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |

## L

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Load balancer | กระจาย workload ป้องกัน DoS | มี server > 1 | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Local Security Policy | ตั้ง policy เครื่อง stand-alone (หน้า 79-80) | Account Lockout Policy, Export Policy, User Rights, Firewall Rules | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Low Orbit Ion Cannon | เครื่องมือทำ UDP flood | หน้า 25 | [Module 03: Attacking the Foundation](01_Security-Fundamentals_Risk-Management.md) |

## M

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| MacQuisition | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น (อธิบายเพิ่ม: ใช้เก็บข้อมูลจากเครื่อง Mac) | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| ManageEngine EventLog Analyzer | ผลิตภัณฑ์ SIEM/log analysis | โลโก้ (หน้า 23) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| Management software / monitoring software | ตรวจจับ rogue AP, เฝ้าดู radio spectrum (หน้า 19, 21) | ไม่ระบุชื่อผลิตภัณฑ์/คำสั่ง | [1. Module05 — Module 5: Wireless Network Communication](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Mantrap | กัน Piggybacking | physical control | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| McAfee, Symantec, Kaspersky | malware protection ของบริษัท security (หน้า 82) | — | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| MD5 checksum (Cisco.com) | ตรวจ integrity ของ software image ที่ดาวน์โหลด (หน้า 35) | ไม่มีคำสั่ง | [4. Module13 — Module 13: Access Control](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| MD5 (hash) | ยืนยันความถูกต้องของสำเนา (หน้า 28) | `MD5: f55573e2a21c4161d1eb45c014646956` | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| MDM software | บังคับ security settings บนอุปกรณ์ BYOD (หน้า 28) | ไม่มีคำสั่ง | [3. Module11 — Module 11: Understanding Defense](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Metasploit | ใช้ exploit จาก CVE ของ DB version ที่รู้ | SQLi | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| MFA | ยืนยันตัวตนหลายปัจจัย | หน้า 15 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| MISP, ThreatConnect | community threat intelligence feeds | (หน้า 33) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Mobile Digital Forensics Lab | รถแล็บเคลื่อนที่สำหรับตรวจ ณ ที่เกิดเหตุ (หน้า 22) | — (ภาพประกอบ) | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| Mobile Forensics Tool Kit | ดึงและวิเคราะห์ข้อมูลจากมือถือ แท็บเล็ต ซิมการ์ด เมมโมรี่การ์ด (หน้า 20) | — | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| MRT (Malware Removal Tool) | ลบ malware บน macOS (หน้า 15) | monitor ตอน restart และ login | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Msconfig (System Configuration) | ตั้งค่า startup/boot/services (หน้า 30-34) | tabs: General, Boot, Services, Startup, Tools | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |

## N

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| NAC | ควบคุมการเข้าเครือข่าย (หน้า 25) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| NAC system | บังคับ policy/ประเมิน compliance อุปกรณ์ (หน้า 24–25) | ไม่มีคำสั่ง | [4. Module13 — Module 13: Access Control](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| `net` | บริหาร OS/network services (หน้า 54-55) | `net accounts`, `net session`, `net share`, `net start`, `net stop`, `net use`, `net view` | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| net command | ตรวจสอบเครื่อง Windows | Config and Monitoring | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| NetFlow | เก็บสถิติ flow | ใช้ 5 feature | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| NetFlow, SNMP NMS, Syslog server, NTP server | monitoring/logging/time services (หน้า 27–35) | พอร์ต: Syslog UDP 514, NTP UDP 123 | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| `netstat` | ดู active TCP connections/ports, ผูกกับ process (หน้า 72-73) | `netstat`, `netstat -abno` (ต้องเปิด cmd แบบ admin) | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| netstat -abno | ดู active TCP connection ทั้งหมด | Windows | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Network and Sharing Center | ตั้งค่า/ทดสอบเครือข่าย (หน้า 61-64) | Change adapter settings → Properties → TCP/IPv4 หรือ TCP/IPv6 | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| nftables | Linux firewall (simple VM ใน kernel) (หน้า 29) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Nmap, SuperScan, Angry IP Scanner, NetScan Tools | port scanning หา port/service ที่เปิด | (หน้า 18) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| notepad | เปิดดู ADS (หน้า 23) | `notepad testfile.text:ADS:$DATA` | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| npm / Maven | ตัวจัดการ dependencies ที่ต้องดึงจาก trusted repositories (หน้า 41) | — | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| `nslookup` | ทดสอบ DNS (หน้า 65) | `nslookup cisco.com` | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| nslookup | query ข้อมูล DNS | (หน้า 18) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| NTP server | ซิงค์เวลาทั้งองค์กร | port 123 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |

## O

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| OpenSSL | hash ข้อความ | `echo '...' \ | [RSA DemonstrationLab](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| OSSEC | open source HIDS (หน้า 32) | central manager server + agents, รับ alerts ผ่าน syslog | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| OSSEC | HIDS/SIEM: log inspection, FIM, rootkit detection (หน้า 18) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| OSSEC | Open Source HIDS/IPS | Module 6 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| OWASP Juice Shop | เว็บที่มีช่องโหว่ไว้ฝึก security training, awareness demos, CTF (หน้า 12) | — | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| OWASP Juice Shop | เว็บที่มีช่องโหว่ไว้ฝึกโจมตี | OWASP Tool Project | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| OWASP Top Ten / WSTG / ASVS | เอกสารอ้างอิงด้านความเสี่ยง การทดสอบ และการ verify (หน้า 12, 15) | — | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| OWASP Web Security Testing Guide | แนวทางทำ testing (ไม่ใช่ standard) | Documentation Project | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| OWASP ZAP (Zap Attack Proxy) | scan และ attack web app | OWASP Tool Project | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| OWASP ZAP (Zed Attack Proxy) | เครื่องมือ security testing ฟรี สำหรับ pen-testers, devs, QA และ CI/CD integration (หน้า 12) | — (แนะนำชื่อเท่านั้น) | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |

## P

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Packet generators / Port scanners / Proof-of-concept exploits | เครื่องมือ penetration testing ประเภทต่างๆ | (หน้า 33) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| Password vault | เก็บ credentials ด้วยรหัสหลักเดียว (หน้า 33) | ไม่มีคำสั่ง | [4. Module13 — Module 13: Access Control](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Password vault, SSO, OAuth | จัดการ authentication | Module 13 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Patch Management | อัปเดตแพตช์ปิดช่องโหว่ (countermeasure) | หน้า 15, 38 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| Patch management tool / Automated patch service | จัดการ patch ในองค์กร (หน้า 5-6) | admin approve/decline, force update, reports, local server | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| `pdf-parser` / `pdf-parser.py` | แยกดู object/stream ใน PDF | `pdf-parser -f -o 39 secret-meeting-notes.pdf` | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| `pdftotext` | แปลง PDF เป็น text | `pdftotext secret-meeting-notes.pdf pdftotext.txt` | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| ping | ทดสอบ reachability ของ host ด้วย ICMP | ส่ง ICMP แล้วรอ reply (หน้า 29) | [Module12 — Module 12: System and Network Defense](05_System-Network-Defense_Cloud-Security.md) |
| `ping` (ICMP echo request) | ตรวจ connectivity; ผู้โจมตีใช้ค้นหา host/subnet, ทำ ICMP flood | หน้า 9–10 | [Module 03: Attacking the Foundation](01_Security-Fundamentals_Risk-Management.md) |
| ping, nmap | Reconnaissance / สร้าง nw map | Cyber-Ops Part 2 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Ping sweep | หา IP ที่ active สร้าง logical topology | (หน้า 18) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Port scanner | ตรวจหา port ที่เปิดและ service ไม่ปลอดภัย | ส่งข้อความไปแต่ละ port แล้วรอคำตอบ (หน้า 26) — ไม่ระบุชื่อโปรแกรม | [Module12 — Module 12: System and Network Defense](05_System-Network-Defense_Cloud-Security.md) |
| PowerShell | script อัตโนมัติ, cmdlets (หน้า 50-51, 69) | ไฟล์ `.ps1`; `get-help PS command [-examples] / [-detailed] / [-full]` | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| PowerShell (.ps1) | เขียน script ได้ (CMD ทำไม่ได้) | ตามที่ชีทเขียน | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Process Explorer | ติดตาม process (หน้า 39) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Process Explorer (SysInternals Suite) | สำรวจ processes, threads, handles (หน้า 43) | Lab หน้า 43 | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Process Monitor | จับและกรอง events (หน้า 39) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Protocol / Packet analyzer (packet sniffer) | ดักจับ บันทึก วิเคราะห์ traffic ทั้ง wired/wireless (หน้า 22) | ไม่ระบุชื่อโปรแกรม/คำสั่ง | [3. Module11 — Module 11: Understanding Defense](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Python / Bash / VBA | scripting languages ที่ใช้สร้าง malware ได้ (หน้า 4) | VBA ใช้ใน Microsoft macros | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |

## R

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| RADIUS server | AAA สำหรับ Enterprise mode (หน้า 29, 31) | UDP 1812/1813 (หรือ 1645/1646) | [1. Module05 — Module 5: Wireless Network Communication](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| RADIUS server | ทำ AAA กลางสำหรับ Wi-Fi Enterprise | UDP 1812/1813 (หรือ 1645/1646) | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| RADIUS / TACACS+ / Kerberos server | authentication servers (หน้า 37) | ไม่มีคำสั่ง | [4. Module13 — Module 13: Access Control](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| RAID | สำรองข้อมูลในดิสก์ | Redundancy | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Rainbow table | ใช้ crack hash ที่ไม่มี salt (หน้า 21) | — | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| RAMMap (Sysinternals) | ดูการจัดสรร memory (หน้า 39) | learn.microsoft.com/en-us/sysinternals/downloads/rammap | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| rar2john | แปลง rar → hash | `rar2john secure.rar > rar_hash.txt` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| Raspberry Pi, Arduino | ตัวอย่าง SoC/SFF | (หน้า 75) | [Module12 — Module 12: System and Network Defense](05_System-Network-Defense_Cloud-Security.md) |
| regedit.exe | แก้ไข registry (หน้า 41-42) | แผงซ้ายนำทาง hive, แผงขวาแสดงค่า | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Registry | เก็บ config ของ Windows | HKCU/HKU/HKCR/HKLM/HKCC | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Remote Desktop Connection | RDP เข้าเครื่อง remote (หน้า 67) | ค้นหา remote desktop | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Resource Monitor | ข้อมูลทรัพยากรละเอียด, TCP connections, listening ports (หน้า 59-60) | tabs: Overview, CPU, Memory, Disk, Network | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| RockYou.txt | wordlist สำหรับ dictionary attack | `/usr/share/wordlists/rockyou.txt` | [Introduction to John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| Router/switch rate limiting, Block malicious IP, CDN | ป้องกัน DoS/DDoS | หน้า 40 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| Run as Administrator | รันด้วยสิทธิ์ admin (หน้า 46-47) | คลิกขวาใน File Explorer → Run as Administrator | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |

## S

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Sandbox / VM | วิเคราะห์ sw ที่น่าสงสัย | System-Based Sandboxing | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| SDN firewalls / Security groups / Virtual firewalls | กรอง traffic ใน cloud (deny/allow rules) | (หน้า 24, 29) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| Security Logs | ฟังก์ชัน control (ข้อ 2.2) | หน้า 20 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| Security Onion | Linux distro รวม Snort, Suricata, Zeek, Kibana, Elasticsearch (หน้า 18) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Security Onion | Open Source NIDS/IPS (ในรายการ tools) | อย่าสับสนกับโมเดล "Security Onion" (ชั้นป้องกัน) ใน Module 11 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Self-service portal | ทำ provisioning/deprovisioning อัตโนมัติ | (หน้า 14) | [Module12 — Module 12: System and Network Defense](05_System-Network-Defense_Cloud-Security.md) |
| Server images, Data backup, Offsite facility | Corrective/Recovery controls | หน้า 15–16 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| Services console | จัดการ services (หน้า 58) | ปุ่มใน Task Manager → Services tab | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Shodan | IoT scanner ตรวจอุปกรณ์ home automation ว่ามีช่องโหว่ | (หน้า 77) | [Module12 — Module 12: System and Network Defense](05_System-Network-Defense_Cloud-Security.md) |
| Shodan.io | search engine ค้นหาอุปกรณ์ที่ต่ออินเทอร์เน็ต (IoT, webcam ฯลฯ) | "If it has a web interface, Shodan can find it!" (หน้า 15) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| `shutdown` | ปิดเครื่องจาก command line (หน้า 35) | `shutdown`; หรือ Ctrl+Alt+Delete → power icon | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| SIEM | รวบรวม/วิเคราะห์ log (passive) | SOC | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| SIEM (ทั่วไป) | เก็บ กรอง correlate aggregate log ตรวจจับ/วิเคราะห์ภัย | แผนภาพ SOC Monitoring System (หน้า 23) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| SNMP (manager/agent, MIB) | monitor และ manage อุปกรณ์เครือข่าย | Module 6 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Snort | open-source IDS (หน้า 8) | พัฒนาปี 1998 | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Snort | NIDS/NIPS signature-based ใช้มากที่สุด (หน้า 18) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Snort | Open Source NIDS/IPS | Module 6 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| SOAR | ตอบสนองอัตโนมัติ | SOC | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| SOAR: Resilient (IBM), Phantom, Swimlane, Demisto (Palo Alto Networks) | แพลตฟอร์ม orchestration/automation/response | โลโก้ (หน้า 24) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| SolarWinds Security Event Manager | ผลิตภัณฑ์ SIEM | โลโก้ (หน้า 23) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| Spam filter | กรองอีเมลสแปม | หน้า 38 | [01_IntroductionToCyberecurity](01_Security-Fundamentals_Risk-Management.md) |
| SPAN port / Network TAP | สำเนา traffic ให้ IDS | Port Mirroring | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| SQL payloads | คำสั่ง/อินพุตที่ใช้ทดสอบ SQLi ในไฟล์ (หน้า 24, 51–64) | `' or '1'='1`, `Gifts'--`, `admin'--`, `' OR 1=1--`, `Wiley' UNION SELECT username,password,uid FROM users--`, `' UNION SELECT NULL--`, `' UNION SELECT @@version--`, `SELECT * FROM v$version`, `SELECT version()`, `information_schema.tables/columns`, `SELECT * FROM Users; DROP TABLE Suppliers` | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| ssh2john | แปลง id_rsa → hash | `ssh2john id_rsa > id_rsa.hash` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| SSH / SCP | remote management แบบเข้ารหัส / copy ไฟล์ปลอดภัย | SSH TCP 22, SCP ใช้ SSH (หน้า 32) | [Module12 — Module 12: System and Network Defense](05_System-Network-Defense_Cloud-Security.md) |
| SSH, SCP | ใช้แทน Telnet ("Telnet ✗ No!") | NW hardening | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| SSRF request | ตัวอย่าง forged request (หน้า 46) | `GET /index.php?url=http://192.0.2.100/admin/ HTTP/1.1` / `Host: example.com` | [2. web security and OWAPS_2022](07_Digital-Forensics_Web-Security_OWASP.md) |
| STIX / TAXII | มาตรฐานรูปแบบข้อมูล / โปรโตคอลส่ง CTI ผ่าน HTTPS | (หน้า 40) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| STIX / TAXII | มาตรฐานแลกเปลี่ยน CTI | Communication Standards | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| `strings` + `grep` | หาคำที่ซ่อนในไฟล์ | `strings ... \ | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| Suricata | NIDS/NIPS multi-threading เร็วกว่า Snort (หน้า 18) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| Suricata | Open Source NIDS/IPS | Module 6 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Syslog server | เก็บ log ส่วนกลาง | UDP 514 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |

## T

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Task Manager | ดู/จัดการ processes, performance, startup, users, details, services (หน้า 36, 56-58, 72-73) | คลิกขวาหัวตาราง → เลือก PID; Startup → Disable; Options → Show history for all processes | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| TCP Wrapper | ควบคุม access แบบ rule-based บน Linux | Host-based | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| TCP Wrappers | access control + logging บน Linux (หน้า 29) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| TLS, IPSec, VPN | เข้ารหัส Data in transit; TLS ใช้เป็น compensating control แทน VPN | หน้า 16, 18 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| Tripwire | HIDS product (หน้า 32) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |

## U

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| UDP Unicorn | เครื่องมือทำ UDP flood | หน้า 25 | [Module 03: Attacking the Foundation](01_Security-Fundamentals_Risk-Management.md) |
| unshadow | รวม passwd+shadow | `unshadow local_passwd local_shadow > unshadowed.txt` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| unzip / unrar | แตกไฟล์หลังได้ password | `unzip secure.zip`, `unrar x secure.rar` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| UPS | สำรองไฟ | Power | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| US-CERT, THAI-CERT, CVE, AIS (STIX/TAXII) | แหล่ง Threat Intelligence | Module 1 | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |

## V

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| VA scan tool | หาช่องโหว่ของ hw/OS | Module 11 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| VERIS / VCDB | schema และฐานข้อมูลบันทึกและแชร์ incident | (หน้า 56-58, 66) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| Version control | ปกป้อง Integrity | หน้า 5 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| Version control software | ติดตาม/จัดการการเปลี่ยนแปลงโค้ด | (หน้า 13, 21) | [Module12 — Module 12: System and Network Defense](05_System-Network-Defense_Cloud-Security.md) |
| Virtual appliances / software agents | เครื่องมือ security ใน virtual environment | อาจเกิด bottleneck (หน้า 24) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| Virtual machines / network services simulator / DNS redirector | ใช้ในการรัน malware ใน sandbox (หน้า 39) | Video objectives | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Virus scanners, Patch management, Rule-based access control, Account management, DMZ, VPN | ชั้นใน Defense in depth | หน้า 11 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
| VirusTotal | เช็คประวัติอันตรายของ IP | — | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| VirusTotal, Abuse.ch, AlienVault OTX | แหล่ง OSINT threat intelligence | (หน้า 33) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| VirusTotal, Abuse.ch, AlienVault OTX, CrowdStrike, CERT, NCSC | แหล่ง Threat Intelligence | Protecting the NW | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| VLAN | แบ่ง segment เครือข่าย | NW hardening | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| VMware | ซอฟต์แวร์ในรายการ Equipment–Software (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| VMware | ใช้ใน forensics lab / virtualization | อยู่ในรายการ software forensics | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| VPN | remote access และ site-to-site | (หน้า 29) | [Module17 — Module 17: Cloud Security](05_System-Network-Defense_Cloud-Security.md) |
| VPN (split / full tunnel) | เชื่อมต่อแบบเข้ารหัส | Module 6 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| VPN / TLS | ใช้ TLS แทน VPN เป็น compensating control | Control Functionalities | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |

## W

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| WHOIS | หาเจ้าของ IP | — | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |
| whois | ดูข้อมูลการจดทะเบียนโดเมนจาก DNS registries | (หน้า 18) | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| WiFi-Pumpkin | Framework ทำ Rogue Access Point เพื่อ MitM และดักขโมย Username/Password | ตัวอย่างใน War Story "Hijacked People" (หน้า 7) ไม่มีคำสั่ง | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| Wikipedia ICMP (อ้างอิง) | แหล่งข้อมูลเพิ่มเติมเรื่อง ICMP | en.wikipedia.org/wiki/Internet_Control_Message_Protocol (หน้า 11) | [Module 03: Attacking the Foundation](01_Security-Fundamentals_Risk-Management.md) |
| Window Defender / Window defender firewall | Malware protection / host-based firewall | Module 7, 9 | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Windows Defender | antivirus/antispyware ในตัว เปิดโดย default (หน้า 12, 82) | — | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Windows Defender Firewall | host firewall ของ Windows (หน้า 12, 83-84) | Allow an app or feature through Windows Defender Firewall; Turn Windows Firewall on or off; Advanced settings | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Windows Defender Firewall | host-based firewall แบบ profile-based (หน้า 29) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Windows Local Group Policy Editor | ตั้ง application block list / allow list (หน้า 35) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Windows PowerShell | ถูกใช้ใน fileless attacks (หน้า 4) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Windows Update | ติดตั้ง updates/patches (หน้า 77) | Update status → check updates, update history | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| Wireshark | ตรวจ network traffic ของ malware (หน้า 39) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| Wireshark | Packet Capture ใน Linux distribution สำหรับ SOC | ระบุใน "Linux in the SOC" (หน้า 32) | [CyOps_PartI](06_Cyber-Operations_SOC_Incident-Response.md) |
| WLC | ควบคุม AP หลายตัวจากจุดเดียว, ตรวจจับ Rogue AP | Module 5 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| WLC (rogue AP policies) | ตั้ง policy ป้องกัน rogue AP (หน้า 21) | ไม่มีคำสั่ง | [1. Module05 — Module 5: Wireless Network Communication](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| WMI Control (Computer Management) | จัดการเครื่อง remote (หน้า 52-53) | Control Panel → Administrative Tools → Computer Management → Services and Applications → WMI Control → Properties | [Module07 The Windows Operating System](02_Windows-OS_Endpoint-Protection.md) |
| WordPress (ตัวอย่าง) | ตัวอย่างระบบเก่าที่ไปหา CVE มาโจมตี | Security Mindset | [Cheat-Sheet_Part1.pdf](08_Cheat-Sheets.md) |
| Write Blocker (Hardware) | เชื่อมพยานหลักฐานเข้ากับคอมพิวเตอร์โดยป้องกันการเขียนข้อมูลลงไป (หน้า 18) | — (ภาพอุปกรณ์) | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| WSA | กรองเว็บ, blocklisting (หน้า 25) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |

## X

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| XProtect | antimalware แบบ signature บน macOS (หน้า 15) | — | [Module09 System and Endpoint Protection](02_Windows-OS_Endpoint-Protection.md) |
| X-Ways Forensics | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น | [1. Digital_Forensics_v2](07_Digital-Forensics_Web-Security_OWASP.md) |
| `xxd` | ดู hex dump ต้นไฟล์ | `xxd secret-meeting-notes.pdf \ | [Challenge](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |

## Z

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| Zeek | Open Source NIDS/IPS | Module 6 | [Cheat-Sheet_Part2.pdf](08_Cheat-Sheets.md) |
| Zeek (Bro) | NIDS / network analysis framework (หน้า 18) | ไม่มีคำสั่ง | [2. Module06 — Module 6: Network Security Infrastructure](04_Wireless_Network-Infrastructure_Defense_Access-Control.md) |
| zip2john | แปลง zip → hash | `zip2john secure.zip > zip_hash.txt` | [Lab_John](03_Labs_Cryptography_John-the-Ripper_RSA_CTF.md) |

## ก-ฮ

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่าง/หมายเหตุ | ที่มา |
|---|---|---|---|
| ประเภทเครื่องมือ pentest 13 ประเภท | password crackers, wireless hacking, network scanning, packet crafting, packet sniffers, rootkit detectors, fuzzers, forensic, debuggers, hacking OS, encryption, vulnerability exploitation, vulnerability scanners | (หน้า 10) ไม่ระบุชื่อผลิตภัณฑ์ | [CyOps_PartII](06_Cyber-Operations_SOC_Incident-Response.md) |
| สูตรคำนวณ | SLE = AV×EF, ALE = SLE×ARO, Control Value | หน้า 38–41, 51–52 | [02_SecurityAndRiskmanagement](01_Security-Fundamentals_Risk-Management.md) |
