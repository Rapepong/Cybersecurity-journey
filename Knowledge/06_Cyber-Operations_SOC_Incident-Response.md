# Cybersecurity Operations: SOC & Incident Response (CyOps Part I–II)

> วิชา Cyber Security สรุปจากสไลด์ `CyOps_PartI.pdf` (52 หน้า) และ `CyOps_PartII.pdf` (67 หน้า) ซึ่งดัดแปลงมาจาก Cisco Cybersecurity Operations v1.1
>
> **เรื่องเลขหน้า:** "(หน้า N)" ในสรุปนี้คือ**เลขหน้าของไฟล์ PDF** (เลขที่เห็นในโปรแกรมเปิด PDF)
> - Part I: ตั้งแต่หน้า 23 ของ PDF เป็นต้นไป เลขสไลด์ที่พิมพ์มุมขวาล่างจะ**มากกว่าเลขหน้า PDF อยู่ 1** (สไลด์หมายเลข 23 ไม่มีในไฟล์ เช่น หน้า PDF 23 พิมพ์ว่าสไลด์ 24) หน้า 52 เป็นหน้าปิดโลโก้ Cisco
> - Part II: เลขหน้า PDF ตรงกับเลขสไลด์ หน้า 67 เป็นหน้าปิด
>
> ทั้งสองไฟล์ใช้ Outline เดียวกัน 6 หัวข้อ (Part I หน้า 2, Part II หน้า 2): (1) Cybersecurity and the SOC (2) Securing endpoints: Windows, Linux (3) Network Security Infrastructure (4) Principles of Network Security (5) Protecting the Network (6) Incident Response and Handling **Part I มีเนื้อหาหัวข้อ 1-3 ส่วน Part II มีหัวข้อ 4-6**

---

## CyOps_PartI

### ภาพรวม
Part I แนะนำ Cybersecurity และ Security Operations Center (SOC) โดยเริ่มจากตัวอย่างการโจมตีจริง (War Stories) ประเภทของ Threat Actors และผลกระทบ (PII/PHI, ความได้เปรียบทางการแข่งขัน, ความมั่นคงของชาติ) จากนั้นอธิบายองค์ประกอบของ SOC (People, Processes, Technology) ระดับ Tier ของบุคลากร และเทคโนโลยี SIEM/SOAR ต่อด้วยการรักษาความปลอดภัย endpoint บน Windows และ Linux (พอร์ตบริการ, hardening, log, rootkit) และปิดท้ายด้วยโครงสร้างพื้นฐานความปลอดภัยเครือข่าย ได้แก่ Firewall ประเภทต่างๆ, IDS/IPS, ACL, VPN และสถาปัตยกรรม DMZ / Zone-based firewall

### เนื้อหาละเอียด

#### 1. Cybersecurity and the Security Operations Center (หน้า 3-26)

**What Is Cybersecurity? (หน้า 4)**
- Cybersecurity คือการปฏิบัติเพื่อปกป้องระบบ เครือข่าย และโปรแกรมจากการโจมตีทางดิจิทัล
- การโจมตีมักมุ่งเป้า: เข้าถึง/เปลี่ยนแปลง/ทำลายข้อมูลสำคัญ, รีดไถเงินจากผู้ใช้ (extorting money), หรือขัดขวางกระบวนการทางธุรกิจปกติ
- ทำได้ยากในปัจจุบันเพราะ "มีอุปกรณ์มากกว่าคน" และผู้โจมตีมีความคิดสร้างสรรค์มากขึ้น

**What Is a SOC? (หน้า 5)**
- SOC คือหน่วยงานแบบรวมศูนย์ (centralized function) ภายในองค์กร ที่ใช้ **people, processes, and technology** เพื่อเฝ้าระวังและปรับปรุง security posture ขององค์กร**อย่างต่อเนื่อง** พร้อมทั้ง **preventing, detecting, analyzing, and responding** ต่อ cybersecurity incidents

**1.1 The Danger: War Stories (หน้า 6-9)**

| เรื่อง | รายละเอียดในสไลด์ |
|---|---|
| **Hijacked People** (หน้า 7) | Hacker ตั้ง open "rogue" wireless hotspot ปลอมเป็นเครือข่ายจริง -> ลูกค้าล็อกอินเว็บธนาคาร -> hacker hijack session -> เข้าถึงบัญชีธนาคารได้ สไลด์ยกตัวอย่างเครื่องมือ **WiFi-Pumpkin** ว่าเป็น Framework สำหรับทำ Rogue Access Point เพื่อโจมตีแบบ Man-in-the-Middle และโจมตีระบบ Wi-Fi แบบอื่น เช่น ดักจับทราฟฟิกเพื่อขโมย Username/Password ของผู้ใช้ |
| **Ransomed Companies** (หน้า 8) | พนักงานได้อีเมลจาก "CEO" แนบไฟล์ PDF -> Ransomware ถูกติดตั้ง -> รวบรวมและเข้ารหัส (encrypt) ข้อมูลบริษัท -> ผู้โจมตีเรียกค่าไถ่จนกว่าจะได้เงิน ตัวอย่าง Ransomware: RAGNAROK (2020), AKO (2020), EKANS/SNAKE (2020), SNATCH (2019) |
| **Targeted Nations: Stuxnet Worm** (หน้า 9) | สร้างโดยสหรัฐฯ และอิสราเอล เพื่อบ่อนทำลายโครงการนิวเคลียร์ของอิหร่าน; แทรกซึม Windows OS; มุ่งเป้าซอฟต์แวร์ **Step 7** ที่ควบคุม **PLCs** (programmable logic controllers) เพื่อทำลายเครื่องหมุนเหวี่ยง (centrifuges) ในโรงงานนิวเคลียร์; แพร่จาก **USB drive ที่ติดเชื้อ** เข้าสู่ PLC ("Stuxnet: A Blueprint for Future Cyber Weapons") |

**Threat Actors (หน้า 10-14)**
1. **Amateurs** (หน้า 10) หรือ **script kiddies**: ทักษะน้อยหรือไม่มี ใช้เครื่องมือ/คำแนะนำที่มีอยู่แล้วบนอินเทอร์เน็ต
2. **Hacktivists** (หน้า 11): ประท้วงองค์กรหรือรัฐบาล โดยโพสต์บทความ/วิดีโอ, leak ข้อมูล, ทำ DDoS ให้เว็บบริการล่ม
3. **Financial Gain** (หน้า 12): แฮกเพื่อเงินเป็นส่วนใหญ่ Cybercriminals ต้องการ cash flow จากบัญชีธนาคาร, ข้อมูลส่วนบุคคล, หรืออะไรก็ได้ที่ใช้ประโยชน์ได้
4. **Trade Secrets and Global Politics** (หน้า 13): Nation states ใช้ไซเบอร์ในการแฮกประเทศอื่น, แทรกแซงการเมืองภายใน, จารกรรมทางอุตสาหกรรม (industrial espionage), สร้างความได้เปรียบทางการค้าระหว่างประเทศ
5. **How Secure is the IoT** (หน้า 14): IoT คือสิ่งของที่เชื่อมต่อเพื่อคุณภาพชีวิต (เช่น fitness trackers) ประเด็นความปลอดภัย: firmware, security flaws, อัปเดต patch ได้หรือไม่; ตัวอย่าง **DDoS ต่อผู้ให้บริการ DNS "Dyn"** ทำให้หลายเว็บล่ม โดย webcam, DVR, router และ IoT ที่ถูกเจาะรวมกันเป็น **botnet** ซึ่ง hacker ควบคุมเพื่อทำ DDoS

**Shodan.io and IoT Security (หน้า 15)**
- Shodan คือ "search engine for everything on the internet" ขณะที่ Google index แค่เว็บ Shodan index อุปกรณ์อื่นแทบทั้งหมด เช่น web cams, ระบบบำบัดน้ำ, เรือยอชต์, อุปกรณ์การแพทย์, ไฟจราจร, กังหันลม, เครื่องอ่านป้ายทะเบียน, smart TV, ตู้เย็น
- "If it has a web interface, Shodan can find it!"

**Threat Impact (หน้า 16-18)**
- **PII and PHI** (หน้า 16)
  - **PII (Personally Identifiable Information)**: ข้อมูลใดๆ ที่ใช้ระบุตัวบุคคลได้ เช่น ชื่อ, Social security number, วันเกิด, เลขบัตรเครดิต, เลขบัญชีธนาคาร, บัตรที่รัฐออกให้, ที่อยู่ (ถนน, อีเมล, เบอร์โทร) ถูกขายบน dark web และนำไปสร้างบัญชีปลอม เช่น บัตรเครดิต, เงินกู้ระยะสั้น
  - **PHI (Protected Health Information)**: เป็น **subset ของ PII** เกี่ยวกับเวชระเบียนอิเล็กทรอนิกส์ (EMRs) ถูกควบคุมโดยกฎหมาย **HIPAA** (Health Insurance Portability and Accountability Act)
- **Lost Competitive Advantage** (หน้า 17): จารกรรมองค์กรในไซเบอร์ และการสูญเสียความเชื่อมั่นเมื่อบริษัทปกป้องข้อมูลลูกค้าไม่ได้
- **Political and National Security** (หน้า 18): ปี 2016 hacker เผยแพร่ PII ของพนักงาน FBI 20,000 คน และ DHS 9,000 คน; Stuxnet ถูกออกแบบมาเพื่อขัดขวางการเสริมสมรรถนะยูเรเนียมของอิหร่าน (ตัวอย่างการโจมตีด้วยเหตุผลความมั่นคง); cyber warfare เป็นไปได้จริง; การหยุดชะงักของอินเทอร์เน็ตทำลายเศรษฐกิจและความปลอดภัยของประชาชนได้

**1.2 Fighters in the War Against Cybercrime: The Modern SOC (หน้า 19-26)**
- **Elements of a SOC** (หน้า 20)
  - บริการ: Monitoring, Management, Comprehensive threat solutions, Hosted security
  - รูปแบบ: In-house (องค์กรเป็นเจ้าของและดำเนินการเอง) หรือจ้างบางส่วนให้ security vendors
  - องค์ประกอบหลัก 3 อย่าง: **People, Processes, Technology**
- **People in the SOC** (หน้า 21-22): SANS Institute (บริษัทเอกชนแสวงกำไรของสหรัฐฯ ด้านฝึกอบรม security และขาย certificate) แบ่งบทบาทเป็น 4 ตำแหน่ง

| ตำแหน่ง | หน้าที่ (ตามสไลด์) |
|---|---|
| **Tier 1 Alert Analyst** | เฝ้าดู alert ที่เข้ามา, ยืนยันว่าเกิด incident จริง (true incident), ส่ง ticket ต่อให้ Tier 2 ถ้าจำเป็น อยู่ "Frontlines" |
| **Tier 2 Incident Responder** | สืบสวน incident เชิงลึก (deep investigation) และแนะนำการแก้ไข (remediation) หรือ action ที่ควรทำ |
| **Tier 3 Subject Matter Expert (SME)/Hunter** | ทักษะระดับผู้เชี่ยวชาญด้าน network, endpoint, threat intelligence, malware reverse engineering; ติดตามกระบวนการของ malware เพื่อหาผลกระทบและวิธีกำจัด; ล่าภัยคุกคาม (threat hunting) และติดตั้งเครื่องมือตรวจจับ |
| **SOC Manager** | บริหารทรัพยากรทั้งหมดของ SOC และเป็นผู้ประสานงานกับองค์กรใหญ่หรือลูกค้า |

  - แผนภาพ (หน้า 22): Tier 1 Alert Analyst หลายคน (Frontlines) -> Level 1 -> Tier 2 Incident Responder -> Level 2 -> SME/Hunter แยก 4 ด้าน: **Threat Intel, Network, Malware RE, Endpoint** (Level 3) -> SOC Manager อยู่ล่างสุด
- **Technologies in the SOC: SIEM** (หน้า 23)
  - SIEM (Security Information and Event Management) ทำหน้าที่: Collect and filter data, Detect and classify threats, Analyze and investigate threats, Implement preventive measures, Address future threats
  - "SIEM involves in **collection, correlation and aggregation** of security logs and data from the various log sources integrated into the SIEM solution."
  - แผนภาพ "SOC Monitoring System": แหล่งข้อมูลที่ไหลเข้า SIEM (รูปกรวย) ได้แก่ Network Traffic, Network Flows, System Logs, Endpoint Data, Intel Threat Feeds, Security Events, Identify Asset Context
  - ตัวอย่างผลิตภัณฑ์: SolarWinds Security Event Manager, ManageEngine EventLog Analyzer, Elastic (Elasticsearch), AlienVault USM, IBM QRadar SIEM
- **Technologies in the SOC: SOAR** (หน้า 24)
  - SOAR = Security Orchestration, Automation and Response
  - แผนภาพแบ่งเป็น Security / **Orchestration** (สร้างแพลตฟอร์มที่รวมและประสานเครื่องมือ security หลายตัว) / **Automation** (ทำกระบวนการ security โดยใช้คนน้อยที่สุด ช่วยแก้ปัญหาขาดแคลนนักวิเคราะห์และเพิ่มประสิทธิภาพ) / **Response** (กำหนดและดำเนินขั้นตอนตอบสนองต่อ security events เช่น security runbooks ที่เป็น rule-based automated responses)
  - SIEM กับ SOAR มักใช้คู่กันเพราะเสริมกัน; SOAR ไปไกลกว่า SIEM โดย**รวม threat intelligence และทำ incident investigation/response workflow อัตโนมัติ**
  - สูตรในสไลด์: SIEM + Threat Intelligence (IoC's, AI ฯลฯ), Vulnerability and Threat Management (Analysis, Reporting, Management views, Dashboards, real-time analysis), Automation and orchestration for incident response
  - ตัวอย่างผลิตภัณฑ์ (โลโก้): Resilient (an IBM Company), Phantom, Swimlane, Demisto (a Palo Alto Networks Company)
- **Enterprise and Managed Security** (หน้า 25): SOC ระดับองค์กรอาจเป็น in-house ทั้งหมด หรือ outsource บางส่วนให้ security solutions provider
- **Security vs. Availability** (หน้า 26): เครือข่ายองค์กรต้องทำงานตลอดเวลา; uptime วัดเป็นจำนวนนาทีที่ล่มต่อปี; **"five nines" = up 99.999%** (ล่มไม่เกิน 5 นาที/ปี); ต้องแลกเปลี่ยน (trade off) ระหว่าง security ที่เข้มแข็งกับการให้ธุรกิจทำงานได้

#### 2. Securing Endpoints: Windows, Linux (หน้า 27-42)

**Windows: Operating System Vulnerabilities (หน้า 28)**
- ผู้โจมตีต้องใช้เทคนิคหรือเครื่องมือเพื่อ exploit ช่องโหว่ของ OS
- **Common Windows OS Security Recommendations:**
  1. ติดตั้ง virus/malware protection
  2. ไม่อนุญาต service ที่ไม่รู้จัก/ไม่ได้จัดการ
  3. ใช้ encryption
  4. มี security policy ที่เข้มแข็ง
  5. ตรวจ firewall settings เป็นระยะ
  6. ตั้ง File and Share permissions ให้ถูกต้อง
  7. ใช้ strong passwords
  8. Login เป็น Administrator เฉพาะเมื่อจำเป็น

**2.2 Linux Operating System (หน้า 29-42)**
- **What is Linux?** (หน้า 30): OS แบบ Open Source สร้างปี 1991 ดูแลโดยชุมชนโปรแกรมเมอร์; Open Source = ซอร์สโค้ด (kernel, shell, applications) ดาวน์โหลด ดู และแก้ไขได้; ออกแบบเป็น network OS ใช้แพร่หลายรวมถึง embedded systems; มีหลาย **distribution** (กำหนดโดย kernel, โปรแกรม และ software packaging); ฟรี เช่น CentOS, Fedora; เสียเงิน เช่น RedHat Enterprise Server (มี support)
- **The Value of Linux** (หน้า 31): เป็น OS ที่นิยมใน SOC เพราะ
  - Open source -> ปรับแต่ง OS ได้เอง
  - CLI ทรงพลัง -> ทำงานโดยตรงหรือระยะไกลผ่าน terminal ได้
  - ผู้ใช้ควบคุม OS ได้มากกว่า -> **root user / superuser** มีอำนาจเด็ดขาด แก้ไขได้ทุกส่วน
  - ควบคุมการสื่อสารเครือข่ายได้ดีกว่า -> เหมาะสร้าง network application
- **Linux in the SOC** (หน้า 32): สร้าง custom security distribution ที่มีเฉพาะเครื่องมือที่ต้องใช้ ได้แก่ Packet Capture (**Wireshark**), Malware Analysis Tools, IDSs, Firewalls, Log Managers, SIEM, Ticketing Systems
- **Linux Tools** (หน้า 33): Penetration testing tools (กระบวนการค้นหาช่องโหว่) ตัวอย่าง: Packet generators, Port scanners, Proof-of-concept exploits; **Kali Linux** รวม penetration tools ไว้มากมาย
- **Client-Server Communications** (หน้า 34): Server คือคอมพิวเตอร์ที่มีซอฟต์แวร์ให้บริการแก่ client; เก็บทรัพยากร (ไฟล์, อีเมล, เว็บเพจ); ให้บริการเช่น log management, memory management, disk scanning; client software ออกแบบมาเพื่อคุยกับ server
- **Servers, Services, and Their Ports** (หน้า 35): port คือ network resource ที่สงวนไว้ให้ service; admin กำหนด port เองหรือใช้ default ได้

| Default Port | Service |
|---|---|
| 21 | File Transfer Protocol (FTP) |
| 22 | Secure Shell (SSH) |
| 23 | Telnet remote login service |
| 25 | Simple Mail Transfer Protocol (SMTP) |
| 53 | Domain Name System (DNS) |
| 80 | Hypertext Transfer Protocol (HTTP) |
| 110 | Post Office Protocol version 3 (POP3) |
| 123 | Network Time Protocol (NTP) |
| 143 | Internet Message Access Protocol (IMAP) |
| 161/162 | Simple Network Management Protocol (SNMP) |
| 443 | HTTP Secure (HTTPS) |

- **Clients** (หน้า 36): โปรแกรมที่ออกแบบมาคุยกับ server เฉพาะ ใช้ protocol ที่กำหนดชัด เช่น FTP, HTTP
- **Service Configuration Files** (หน้า 37): Linux server ตั้งค่าด้วยไฟล์ข้อความ (text-based); กำหนด port, ตำแหน่งทรัพยากร, การอนุญาต client; อยู่ในรูปตัวแปร **key=value**; บรรทัดที่ขึ้นต้นด้วย **#** เป็น comment ซึ่งซอฟต์แวร์จะข้าม
- **Hardening Devices** (หน้า 38):
  - Ensure physical security
  - Minimize installed packages
  - Disable unused services
  - Use SSH and **disable the root account login over SSH**
  - Keep the system updated
  - Disable USB auto-detection
  - Enforce strong passwords
  - Force periodic password changes
  - Keep users from re-using old passwords
  - Review logs regularly
- **Systems Hardening** (หน้า 39): ชุดเครื่องมือ เทคนิค และ best practices เพื่อลดช่องโหว่ใน application, system, infrastructure, firmware ฯลฯ; **เป้าหมาย: ลดความเสี่ยงโดยกำจัด attack vectors และลด attack surface** (เอาโปรแกรม บัญชี ฟังก์ชัน แอป พอร์ต สิทธิ์ ที่ไม่จำเป็นออก); ต้องทำอย่างเป็นระบบ (audit, identify, close, control)
  - ประเภท: Application hardening, Operating system hardening, Server hardening, Database hardening, Network hardening
- **Monitoring Service Logs** (หน้า 40): Log files คือบันทึกเหตุการณ์สำคัญ; ประเภท log ของ Linux: Application Logs, Event Logs, Service Logs, System Logs

| Log | Purpose |
|---|---|
| /var/log/messages | ข้อความระบบทั่วไปที่ไม่ critical (informational and non-critical) |
| /var/log/auth.log | เหตุการณ์ที่เกี่ยวกับ authentication ทั้งหมด |
| /var/log/secure | ใช้ใน RedHat/CentOS ติดตาม sudo logins, SSH logins และ error จาก SSSD |
| /var/log/boot.log | ข้อความตอน boot/startup |
| /var/log/dmesg | kernel ring buffer messages (สไลด์พิมพ์ว่า "bugger") |
| /var/log/kern.log | ข้อมูลที่ kernel บันทึก |
| /var/log/cron | service สำหรับตั้งเวลางานอัตโนมัติ |
| /var/log/mysqld.log หรือ /var/log/mysql.log | debug/failure/success ของ mysql process และ mysqld_safe daemon |

- **Malware on a Linux Host** (หน้า 41): Linux ทนทานต่อ malware มากกว่า แต่**ไม่ได้ immune**; Linux server ปลอดภัยเท่ากับโปรแกรมของ service/application ที่รันอยู่
- **Rootkit Check** (หน้า 42):
  - Rootkit ติดตั้งใน **kernel** ของ OS มักใช้สร้าง **hidden backdoors**
  - **chkrootkit** เป็นโปรแกรมตรวจหาและลบ rootkit
  - การลบ rootkit ซับซ้อนหรือทำไม่ได้ โดยเฉพาะเมื่ออยู่ใน kernel -> **ติดตั้ง OS ใหม่มักเป็นทางแก้จริงเพียงทางเดียว**
  - Rootkit คือชุดเครื่องมือโจมตีที่ติดตั้งหลังผู้บุกรุกเข้าถึงระบบแล้ว: Log cleaners, File/process/user hiding tools, Network sniffers, Backdoor programs

#### 3. Network Security Infrastructure (หน้า 43-51)

**Firewalls (หน้า 44)**
- คุณสมบัติ: ทนต่อการโจมตีเครือข่าย, **ทราฟฟิกทั้งหมดต้องผ่าน firewall**, บังคับใช้ access control policy
- ประโยชน์: ป้องกันไม่ให้ host/ทรัพยากร/แอปสำคัญถูกเปิดเผยต่อผู้ใช้ที่ไม่น่าเชื่อถือ, sanitize protocol flow, บล็อกข้อมูลอันตรายจาก server/client, ลดความซับซ้อนของการจัดการ security
- ข้อจำกัด: firewall ที่ตั้งค่าผิดส่งผลร้ายแรง, ข้อมูลของหลายแอปส่งผ่าน firewall อย่างปลอดภัยไม่ได้, ผู้ใช้หาทางเลี่ยง firewall, เครือข่ายช้าลง, **ทราฟฟิกที่ไม่ได้รับอนุญาตอาจถูก tunnel ปลอมเป็นทราฟฟิกปกติ**

**Firewall Type Descriptions (หน้า 45)**

| ประเภท | คำอธิบาย (ตามสไลด์) |
|---|---|
| **Packet filtering (Stateless)** | มักเป็นส่วนหนึ่งของ router firewall อนุญาต/ปฏิเสธตามข้อมูล **Layer 3 และ Layer 4** |
| **Stateful** | พบบ่อยและยืดหยุ่นที่สุด; ใช้ข้อมูลการเชื่อมต่อใน **state table**; อนุญาต/บล็อกตาม state, port, protocol (OSI **Layer 4 และ 5**); เฝ้าดูตั้งแต่เปิดจนปิด connection |
| **Application gateway (Proxy firewall)** | กรองข้อมูลที่ **Layer 3, 4, 5 และ 7** |
| **Host-based (server and personal)** | PC หรือ server ที่รันซอฟต์แวร์ firewall |
| **Transparent** | กรอง IP traffic ระหว่างคู่ bridged interfaces |
| **Hybrid** | รวมหลายประเภทเข้าด้วยกัน |

**Advantages and Disadvantages of IDS and IPS (หน้า 46)**

| | Advantages | Disadvantages |
|---|---|---|
| **IDS** | ไม่กระทบเครือข่าย (latency, jitter); ไม่กระทบเครือข่ายถ้า sensor เสีย; ไม่กระทบเครือข่ายถ้า sensor overload | การตอบสนอง**หยุด trigger packets ไม่ได้**; ต้อง tuning ให้ถูกต้องสำหรับ response actions; เสี่ยงต่อเทคนิค network security evasion มากกว่า |
| **IPS** | **หยุด trigger packets ได้**; ใช้ stream normalization techniques ได้ | ปัญหาของ sensor อาจกระทบทราฟฟิก; sensor overload กระทบเครือข่าย; กระทบเครือข่ายบ้าง (latency, jitter) |

- แผนภาพ: IDS ต่อผ่าน **TAP** (รับสำเนาทราฟฟิก, ส่ง reset ไปยัง switch/firewall ได้) ส่วน IPS วาง **inline** ระหว่าง switch/firewall กับ host (อธิบายเพิ่ม: IDS ดูแบบ out-of-band จึงไม่หน่วงเครือข่าย แต่บล็อก packet แรกไม่ได้)

**Traffic Control with ACLs (หน้า 47)**
- ACL (Access Control List) คือชุดคำสั่งที่ควบคุมว่าอุปกรณ์จะ forward หรือ drop packet ตามข้อมูลใน packet header ใช้เพื่อ: จำกัดทราฟฟิกเพื่อเพิ่มประสิทธิภาพ, ควบคุม traffic flow, ให้ security ระดับพื้นฐาน, กรองตามประเภททราฟฟิก, คัดกรอง host ให้เข้าถึง/ไม่ให้เข้าถึง service

**VPN (หน้า 48)**
- เครือข่ายส่วนตัวที่สร้างบนเครือข่ายสาธารณะ; "private" เพราะทราฟฟิกถูก **encrypt** เพื่อรักษา confidentiality ระหว่างส่งผ่านเครือข่ายสาธารณะ
- **IPsec** ให้บริการ authentication, integrity, access control, confidentiality (แผนภาพ IPsec VPN)

**Common Security Architectures (หน้า 49-51)**
- **Firewall 2 interfaces (inside/outside)** (หน้า 49): การออกแบบ firewall คือการอนุญาต/ปฏิเสธตาม source, destination, ประเภททราฟฟิก
  - ทราฟฟิกจาก private -> public: อนุญาตและตรวจสอบ (inspected); ทราฟฟิกตอบกลับที่สัมพันธ์กันได้รับอนุญาต
  - ทราฟฟิกจาก public -> private: โดยทั่วไป**ถูกบล็อก**
- **DMZ (demilitarized zone)** (หน้า 50): มี inside interface (private), outside interface (public) และ DMZ interface

| ทิศทางทราฟฟิก | นโยบาย |
|---|---|
| Private -> Public หรือ DMZ | ตรวจสอบ, อนุญาตแทบไม่จำกัด, return traffic มักได้รับอนุญาต |
| DMZ -> Private | มัก**ถูกบล็อก** |
| DMZ -> Public | อนุญาตแบบเลือก (selectively) ตามความต้องการของ service |
| Public -> DMZ | อนุญาตแบบเลือกและตรวจสอบ, return traffic อนุญาตแบบ dynamic |
| Public -> Private | **ถูกบล็อก** |

- **Zone-based policy firewalls (ZPFs)** (หน้า 51): ใช้แนวคิด **zone** เพื่อความยืดหยุ่น; zone คือ**กลุ่มของ interface หนึ่งตัวหรือมากกว่าที่มีหน้าที่/คุณสมบัติคล้ายกัน** (แผนภาพ: Private LAN 1 และ Private LAN 2 เป็น "Members of the same zone", มี DMZ และ Public/Internet)

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Cybersecurity | การปกป้องระบบ เครือข่าย โปรแกรม จากการโจมตีดิจิทัล (หน้า 4) | Protecting systems, networks, and programs from digital attacks |
| Security Operations Center (SOC) | ศูนย์ปฏิบัติการความปลอดภัยแบบรวมศูนย์ ใช้คน กระบวนการ เทคโนโลยี เฝ้าระวังต่อเนื่อง (หน้า 5) | Centralized function using people, processes, technology to monitor and respond to incidents |
| Security posture | สถานะ/ระดับความปลอดภัยโดยรวมขององค์กร (หน้า 5) | Organization's overall security status |
| Rogue wireless hotspot / Rogue AP | จุดปล่อย Wi-Fi ปลอมที่ทำทีเป็นเครือข่ายจริง (หน้า 7) | Fake open hotspot posing as legitimate network |
| Session hijacking | การยึด session ของผู้ใช้ที่ล็อกอินอยู่ (หน้า 7) | Taking over a user's authenticated session |
| Man-in-the-Middle (MitM) | ผู้โจมตีแทรกกลางการสื่อสารเพื่อดักข้อมูล (หน้า 7) | Attacker positioned between communicating parties |
| Ransomware | มัลแวร์เข้ารหัสข้อมูลแล้วเรียกค่าไถ่ (หน้า 8) | Malware that encrypts data and demands ransom |
| Stuxnet | เวิร์มที่โจมตี PLC ผ่านซอฟต์แวร์ Step 7 เพื่อทำลาย centrifuge ของอิหร่าน (หน้า 9) | Worm targeting Step 7/PLCs in Iranian nuclear facilities |
| PLC | ตัวควบคุมเชิงโปรแกรมในระบบอุตสาหกรรม (หน้า 9) | Programmable logic controller |
| Script kiddies (Amateurs) | ผู้โจมตีทักษะต่ำ ใช้เครื่องมือสำเร็จรูป (หน้า 10) | Low-skill attackers using existing tools |
| Hacktivists | แฮกเกอร์ที่โจมตีเพื่อประท้วงทางการเมือง/สังคม (หน้า 11) | Hackers protesting against organizations or governments |
| Nation states | รัฐที่ใช้ไซเบอร์จารกรรม/แทรกแซงการเมือง (หน้า 13) | State actors using cyberspace for espionage/politics |
| Industrial espionage | การจารกรรมทางอุตสาหกรรม (หน้า 13) | Stealing trade secrets |
| Internet of Things (IoT) | อุปกรณ์ทั่วไปที่เชื่อมต่ออินเทอร์เน็ต (หน้า 14) | Connected everyday devices |
| Botnet | กลุ่มอุปกรณ์ที่ถูกเจาะและถูกควบคุมร่วมกัน (หน้า 14) | Network of compromised devices controlled by attacker |
| DDoS | การโจมตีให้บริการล่มจากหลายแหล่งพร้อมกัน (หน้า 11, 14) | Distributed Denial of Service |
| Shodan | search engine ที่ index อุปกรณ์ทุกชนิดที่ต่ออินเทอร์เน็ต (หน้า 15) | Search engine for internet-connected devices |
| PII | ข้อมูลที่ระบุตัวบุคคลได้ (หน้า 16) | Personally identifiable information |
| PHI | ข้อมูลสุขภาพที่ได้รับการคุ้มครอง เป็น subset ของ PII (หน้า 16) | Protected Health Information |
| EMR | เวชระเบียนอิเล็กทรอนิกส์ (หน้า 16) | Electronic medical records |
| HIPAA | กฎหมายสหรัฐฯ ที่ควบคุม PHI (หน้า 16) | Health Insurance Portability and Accountability Act |
| Dark web | ตลาดใต้ดินที่ขาย PII (หน้า 16) | Hidden part of internet where stolen data is sold |
| Cyber warfare | สงครามไซเบอร์ระหว่างประเทศ (หน้า 18) | Nation-level cyber conflict |
| SANS Institute | บริษัทเอกชนสหรัฐฯ ด้านฝึกอบรม security ผู้แบ่ง role ใน SOC (หน้า 21) | US company for security training/certification |
| Tier 1 Alert Analyst | นักวิเคราะห์ด่านหน้า ตรวจ alert ยืนยัน incident ส่งต่อ Tier 2 (หน้า 21) | Monitors alerts, verifies incidents, forwards tickets |
| Tier 2 Incident Responder | ผู้สืบสวน incident เชิงลึกและแนะนำการแก้ไข (หน้า 21) | Deep investigation and remediation advice |
| Tier 3 SME/Hunter | ผู้เชี่ยวชาญ network/endpoint/threat intel/malware RE และล่าภัยคุกคาม (หน้า 21) | Expert-level analyst and threat hunter |
| SOC Manager | ผู้บริหารทรัพยากร SOC และเป็นจุดติดต่อ (หน้า 21) | Manages SOC resources, point of contact |
| Threat hunting | การค้นหาภัยคุกคามเชิงรุก (หน้า 21) | Proactively searching for threats |
| Malware reverse engineering (Malware RE) | การถอดวิเคราะห์มัลแวร์ (หน้า 21-22) | Analyzing malware internals |
| SIEM | ระบบเก็บ กรอง correlate และ aggregate log/event เพื่อตรวจจับภัย (หน้า 23) | Security Information and Event Management |
| Correlation / Aggregation | การเชื่อมโยง / รวบรวม log จากหลายแหล่ง (หน้า 23) | Linking / combining logs from multiple sources |
| SOAR | SIEM + threat intelligence + การตอบสนองแบบอัตโนมัติ (หน้า 24) | Security Orchestration, Automation and Response |
| Orchestration | การประสานเครื่องมือ security หลายตัวในแพลตฟอร์มเดียว (หน้า 24) | Integrating and coordinating security tools |
| Security runbook | ชุดขั้นตอนตอบสนองอัตโนมัติแบบ rule-based (หน้า 24) | Rule-based automated response procedures |
| IoC (Indicators of Compromise) | ตัวบ่งชี้ว่าระบบถูกเจาะ (หน้า 24) | Evidence that a system has been compromised |
| Managed security / Outsourced SOC | การจ้างผู้ให้บริการทำ SOC บางส่วน (หน้า 25) | SOC operations contracted to a provider |
| Five nines | uptime 99.999% ล่มไม่เกิน 5 นาที/ปี (หน้า 26) | 99.999% availability |
| Linux distribution | รุ่น Linux ที่กำหนดโดย kernel โปรแกรม และ packaging (หน้า 30) | Linux variant defined by kernel and packages |
| Open Source | ซอร์สโค้ดเปิดให้ดู ดาวน์โหลด แก้ไข (หน้า 30) | Source code available to view and modify |
| Root / superuser | ผู้ใช้ที่มีอำนาจสูงสุดใน Linux (หน้า 31) | User with absolute control |
| CLI | ส่วนติดต่อแบบพิมพ์คำสั่ง (หน้า 31) | Command Line Interface |
| Penetration testing | การทดสอบเจาะระบบเพื่อหาช่องโหว่ (หน้า 33) | Process of looking for vulnerabilities |
| Port | ทรัพยากรเครือข่ายที่สงวนให้ service (หน้า 35) | Reserved network resource used by a service |
| Configuration file (key=value) | ไฟล์ตั้งค่า service แบบข้อความ; # คือ comment (หน้า 37) | Text file of service settings |
| Hardening | การลดช่องโหว่โดยปิด/ลบสิ่งที่ไม่จำเป็น (หน้า 38-39) | Reducing vulnerabilities and attack surface |
| Attack surface | จุดทั้งหมดที่ผู้โจมตีอาจเข้ามาได้ (หน้า 39) | All points an attacker could target |
| Attack vector | ช่องทาง/วิธีที่ใช้โจมตี (หน้า 39) | Path or means of attack |
| Log file | บันทึกเหตุการณ์สำคัญของคอมพิวเตอร์ (หน้า 40) | Record of important computer events |
| Rootkit | ชุดเครื่องมือโจมตีที่ฝังใน kernel ซ่อนตัวและเปิด backdoor (หน้า 42) | Kernel-level attack tools hiding intrusion |
| Backdoor | ทางเข้าลับสำหรับเข้าระบบภายหลัง (หน้า 42) | Hidden access method |
| Firewall | อุปกรณ์/ซอฟต์แวร์บังคับใช้ access control policy ทราฟฟิกต้องผ่าน (หน้า 44) | Device enforcing access control policy |
| Stateless (packet filtering) firewall | กรองตาม L3/L4 ไม่จำสถานะ (หน้า 45) | Filters on Layer 3/4 info |
| Stateful firewall | กรองตาม state table (L4/L5) (หน้า 45) | Uses connection state table |
| Application gateway (Proxy) firewall | กรองถึง Layer 7 (หน้า 45) | Filters at Layers 3, 4, 5, 7 |
| Host-based firewall | firewall ที่เป็นซอฟต์แวร์บนเครื่อง (หน้า 45) | Firewall software on a PC/server |
| Transparent firewall | กรองระหว่าง bridged interfaces (หน้า 45) | Filters between bridged interfaces |
| Hybrid firewall | ผสมหลายประเภท (หน้า 45) | Combination of firewall types |
| IDS | ระบบตรวจจับการบุกรุก ไม่ inline (หน้า 46) | Intrusion Detection System |
| IPS | ระบบป้องกันการบุกรุก วาง inline หยุด packet ได้ (หน้า 46) | Intrusion Prevention System |
| TAP | อุปกรณ์สำเนาทราฟฟิกให้ IDS (หน้า 46) | Test access point copying traffic |
| Latency / Jitter | ความหน่วง / ความแปรปรวนของความหน่วง (หน้า 46) | Delay / variation in delay |
| ACL | รายการคำสั่งควบคุมการ forward/drop packet (หน้า 47) | Access Control List |
| VPN | เครือข่ายส่วนตัวที่เข้ารหัสบนเครือข่ายสาธารณะ (หน้า 48) | Virtual Private Network |
| IPsec | ชุดโปรโตคอลให้ authentication, integrity, access control, confidentiality (หน้า 48) | IP security framework for VPN |
| DMZ | โซนกลางระหว่าง private กับ public สำหรับ server สาธารณะ (หน้า 50) | Demilitarized zone |
| Zone-based policy firewall (ZPF) | firewall ที่ใช้ zone (กลุ่ม interface) กำหนดนโยบาย (หน้า 51) | Firewall using zones of interfaces |

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| WiFi-Pumpkin | Framework ทำ Rogue Access Point เพื่อ MitM และดักขโมย Username/Password | ตัวอย่างใน War Story "Hijacked People" (หน้า 7) ไม่มีคำสั่ง |
| Shodan.io | search engine ค้นหาอุปกรณ์ที่ต่ออินเทอร์เน็ต (IoT, webcam ฯลฯ) | "If it has a web interface, Shodan can find it!" (หน้า 15) |
| SIEM (ทั่วไป) | เก็บ กรอง correlate aggregate log ตรวจจับ/วิเคราะห์ภัย | แผนภาพ SOC Monitoring System (หน้า 23) |
| SolarWinds Security Event Manager | ผลิตภัณฑ์ SIEM | โลโก้ (หน้า 23) |
| ManageEngine EventLog Analyzer | ผลิตภัณฑ์ SIEM/log analysis | โลโก้ (หน้า 23) |
| Elasticsearch (Elastic) | ผลิตภัณฑ์ที่ใช้เป็น SIEM | โลโก้ (หน้า 23) |
| AlienVault USM | ผลิตภัณฑ์ SIEM | โลโก้ (หน้า 23) |
| IBM QRadar SIEM | ผลิตภัณฑ์ SIEM | โลโก้ (หน้า 23) |
| SOAR: Resilient (IBM), Phantom, Swimlane, Demisto (Palo Alto Networks) | แพลตฟอร์ม orchestration/automation/response | โลโก้ (หน้า 24) |
| Wireshark | Packet Capture ใน Linux distribution สำหรับ SOC | ระบุใน "Linux in the SOC" (หน้า 32) |
| Kali Linux | Linux distribution ที่รวม penetration testing tools | (หน้า 33) |
| Packet generators / Port scanners / Proof-of-concept exploits | เครื่องมือ penetration testing ประเภทต่างๆ | (หน้า 33) |
| chkrootkit | ตรวจหาและลบ rootkit บน Linux | (หน้า 42) ไม่มีตัวอย่างคำสั่ง |
| Firewall / IDS / IPS / ACL / VPN (IPsec) | อุปกรณ์และบริการความปลอดภัยเครือข่าย | (หน้า 44-48) |

### จุดที่น่าจะออกสอบ
- นิยาม SOC และองค์ประกอบหลัก 3 อย่าง **People, Processes, Technology** (หน้า 5, 20)
- **SOC Tiers ตาม SANS**: Tier 1 Alert Analyst / Tier 2 Incident Responder / Tier 3 SME/Hunter / SOC Manager ใครทำอะไร (เช่น ใครยืนยัน incident และส่ง ticket, ใครทำ malware reverse engineering และ threat hunting) (หน้า 21-22)
- หน้าที่ 5 ข้อของ SIEM และคำสำคัญ **collection, correlation, aggregation** (หน้า 23)
- ความต่าง SIEM vs SOAR: SOAR = SIEM + threat intelligence + automation ของ incident response (หน้า 24)
- "Five nines" = 99.999% (ล่มไม่เกิน ~5 นาที/ปี) และ trade-off security vs availability (หน้า 26)
- PII vs PHI (PHI เป็น subset ของ PII, ควบคุมโดย HIPAA) (หน้า 16)
- ประเภท Threat Actors (script kiddies, hacktivists, financial gain, nation states) และตัวอย่าง Stuxnet (Step 7, PLC, USB) / Dyn DDoS ด้วย IoT botnet (หน้า 9-14)
- ตาราง **default port numbers** (21, 22, 23, 25, 53, 80, 110, 123, 143, 161/162, 443) (หน้า 35)
- ไฟล์ log ของ Linux โดยเฉพาะ /var/log/auth.log, /var/log/secure, /var/log/messages, /var/log/kern.log (หน้า 40)
- ขั้นตอน hardening (เช่น ปิด root login ผ่าน SSH, ปิด USB auto-detection) และเป้าหมายของ systems hardening = ลด attack surface (หน้า 38-39)
- Rootkit อยู่ใน kernel, ใช้ chkrootkit, ทางแก้จริงมักคือ reinstall OS (หน้า 42)
- ประเภท firewall กับ OSI layer: Stateless L3-4, Stateful L4-5 (state table), Proxy L3,4,5,7 (หน้า 45)
- ตารางข้อดี/ข้อเสีย **IDS vs IPS** (IDS ไม่กระทบเครือข่ายแต่หยุด trigger packet ไม่ได้; IPS หยุดได้แต่กระทบ latency/jitter) (หน้า 46)
- นโยบายทราฟฟิกของ **DMZ** ทั้ง 5 ทิศทาง (หน้า 50) และนิยาม zone ใน ZPF (หน้า 51)

---

## CyOps_PartII

### ภาพรวม
Part II ครอบคลุมหัวข้อ 4-6 ของ outline: (4) Principles of Network Security ว่าด้วย threat/vulnerability/exploit/risk ประเภทแฮกเกอร์และ threat actor เครื่องมือของผู้โจมตี มัลแวร์ และการโจมตีเครือข่าย 3 กลุ่ม (Reconnaissance, Access, DoS/DDoS) (5) Protecting the Network ว่าด้วย Defense-in-Depth, security policy, access control models, AAA และ Threat Intelligence (แหล่งข้อมูล, AIS, CVE, STIX/TAXII) (6) Incident Response and Handling ว่าด้วยนิยาม incident/event, Cyber Kill Chain, Diamond Model, VERIS, CSIRT/CERT และ NIST 800-61r2 Incident Response Life Cycle

### เนื้อหาละเอียด

#### 4. Principles of Network Security (หน้า 3-22)

**4.1 Attackers and Their Tools (หน้า 4-11)**

**Threat, Vulnerability, and Risk (หน้า 5)**
- **Threat**: อันตรายที่อาจเกิดกับ asset เช่น ข้อมูลหรือเครือข่าย
- **Vulnerability and Attack Surface**: Vulnerability = จุดอ่อนในระบบหรือการออกแบบที่ threat อาจใช้ประโยชน์ได้; Attack surface = จุดต่างๆ ที่ผู้โจมตีอาจเข้าระบบและไปถึงข้อมูลได้ (ตัวอย่าง: OS ที่ไม่ได้ลง security patch)
- **Exploit**: กลไกที่ใช้ประโยชน์จาก vulnerability เพื่อเจาะ asset แบ่งเป็น **Remote** (ทำงานผ่านเครือข่าย) และ **Local** (threat actor มีสิทธิ์ user หรือ admin บนเครื่องอยู่แล้ว)
- **Risk**: **ความเป็นไปได้ (likelihood)** ที่ threat จะ exploit vulnerability ของ asset แล้วเกิดผลไม่พึงประสงค์

**Hacker vs. Threat Actor (หน้า 6)**

| ประเภท | ลักษณะ |
|---|---|
| **White Hat** | Ethical hackers ใช้ทักษะเพื่อจุดประสงค์ดี ถูกจริยธรรมและกฎหมาย; ทำ penetration tests หาช่องโหว่แล้วรายงานให้นักพัฒนาก่อนถูก exploit |
| **Grey Hat** | ทำผิดกฎหมาย/ผิดจริยธรรม แต่ไม่ใช่เพื่อประโยชน์ส่วนตัวหรือสร้างความเสียหาย; อาจเจาะเครือข่ายแล้วเปิดเผยปัญหาให้องค์กรแก้ |
| **Black Hat** | อาชญากรผิดจริยธรรม ละเมิด security เพื่อประโยชน์ส่วนตัวหรือเจตนาร้าย |

- **Note: "Threat actors" ใช้เรียก grey hat และ black hat hackers**

**Evolution of Threat Actors (หน้า 7)**
- **Script Kiddies**: แฮกเกอร์ไม่มีประสบการณ์ ใช้เครื่องมือ/exploit ที่มีอยู่ สร้างความเสียหายแต่มักไม่หวังกำไร
- **State-Sponsored**: white หรือ black hat ที่ขโมยความลับรัฐบาล รวบรวมข่าวกรอง ก่อวินาศกรรมเครือข่าย เป้าหมาย: รัฐบาลต่างชาติ กลุ่มก่อการร้าย บริษัท
- **Cybercriminals**: black hats ขโมยเงินหลายพันล้านจากผู้บริโภคและธุรกิจ (ตั้งแต่ธุรกิจเล็กถึงองค์กรใหญ่)
- **Hacktivists**: grey hats ที่รวมตัวประท้วงแนวคิดทางการเมือง/สังคม โพสต์บทความ วิดีโอ leak ข้อมูล
- **Vulnerability Broker**: ค้นหา exploit แล้วรายงานให้ vendor บางครั้งได้รางวัล ("Bug bounty program")

**Cybersecurity Tasks (หน้า 8)**: สร้าง cybersecurity awareness, รายงาน cybercrime ต่อเจ้าหน้าที่, ระวังภัยในอีเมลและเว็บ, ปกป้องข้อมูลสำคัญ, องค์กรต้องปกป้อง assets ผู้ใช้ และลูกค้า, กำหนด cybersecurity tasks และทำซ้ำเป็นประจำ

**Cyber Threat Indicators (หน้า 9)**
- การโจมตีแต่ละครั้งมีคุณลักษณะเฉพาะที่ระบุได้ เรียกว่า **cyber threat indicators** หรือ **attack indicators**
- DHS และ **US-CERT** ใช้ระบบ **Automated Indicator Sharing (AIS)** เพื่อแชร์ attack indicators ที่ยืนยันแล้วกับภาครัฐและเอกชน
- ภาพประกอบ: อีเมล "You Won!!! Click Here!" -> "Clicking on the link in the email results in an attack."; มีภาพ National Cyber Security Awareness Month (October)

**Evolution of Security Tools: Common Penetration Testing Tools (หน้า 10)**

| ประเภทเครื่องมือ | หน้าที่ |
|---|---|
| Password crackers | เดารหัสผ่านเพื่อเข้าระบบ |
| Wireless hacking tools | เจาะ wireless network เพื่อหาช่องโหว่ |
| Network scanning and hacking tools | probe อุปกรณ์เครือข่าย server host หา open ports |
| Packet crafting tools | ทดสอบความแข็งแรงของ firewall ด้วย packet ปลอมที่สร้างขึ้นเฉพาะ |
| Packet sniffers | ดักจับและวิเคราะห์ packet ใน Ethernet LAN หรือ WLAN |
| Rootkit detectors | ตรวจความสมบูรณ์ของไดเรกทอรี/ไฟล์ ใช้โดย white hats เพื่อหา rootkit |
| Fuzzers | พยายามค้นหาช่องโหว่ของระบบคอมพิวเตอร์ |
| Forensic tools | ค้นหาร่องรอยหลักฐานในระบบคอมพิวเตอร์ |
| Debugger tools | reverse engineer ไฟล์ binary เพื่อเขียน exploit หรือวิเคราะห์ malware |
| Hacking operating systems | OS ที่ติดตั้งเครื่องมือแฮกมาให้พร้อม |
| Encryption tools | ใช้อัลกอริทึมเข้ารหัสข้อมูลป้องกันการเข้าถึงโดยไม่ได้รับอนุญาต |
| Vulnerability exploitation tools | ตรวจว่า remote host เสี่ยงต่อการโจมตีหรือไม่ |
| Vulnerability scanners | สแกนเครือข่ายหรือระบบเพื่อหา open ports |

**Categories of Attacks: Common Categories of Network Attacks (หน้า 11)**
- **Eavesdropping**: ดักจับและฟังทราฟฟิกเครือข่าย
- **Sniffer**: แอปหรืออุปกรณ์ที่อ่าน เฝ้าดู และดักจับการแลกเปลี่ยนข้อมูลและ packet
- **Data modification**: แก้ไขข้อมูลใน packet ที่ดักได้โดยผู้ส่ง/ผู้รับไม่รู้
- **IP address spoofing**: สร้าง IP packet ที่ดูเหมือนมาจาก address ที่ถูกต้องภายใน intranet ขององค์กร
- **Password-based**: ใช้บัญชีที่ขโมยมาเพื่อหารายชื่อผู้ใช้อื่นและข้อมูลเครือข่าย
- **Denial-of-Service**: ทำให้ผู้ใช้ที่ถูกต้องใช้คอมพิวเตอร์/เครือข่ายตามปกติไม่ได้
- **Man-in-the-Middle**: แทรกตัวระหว่างต้นทางและปลายทางเพื่อเฝ้าดู ดักจับ และควบคุมการสื่อสาร
- **Compromised-Key**: ได้ secret key มาแล้วเข้าถึงการสื่อสารที่ปลอดภัยโดยผู้ส่ง/ผู้รับไม่รู้

**4.2 Common Threats and Attacks (หน้า 12-22)**

**Types of Malware (หน้า 13)**: Malware ย่อมาจาก malicious software/code ออกแบบมาเพื่อทำลาย รบกวน ขโมย หรือกระทำการไม่ชอบด้วยกฎหมายต่อข้อมูล host หรือเครือข่าย (ภาพประกอบแสดง Trojan, Spyware, Rootkit, Worm, Ransomware, Virus)

**Other Malware: Modern Malware (หน้า 14)**
- **Spyware**: รวบรวมข้อมูลผู้ใช้แล้วส่งให้ผู้อื่นโดยไม่ได้รับความยินยอม อาจเป็น system monitor, Trojan horse, Adware, tracking cookies, key loggers
- **Adware**: แสดง pop-up น่ารำคาญเพื่อสร้างรายได้ อาจติดตามเว็บที่เข้าเพื่อแสดงโฆษณาที่เกี่ยวข้อง
- **Scareware**: ซอฟต์แวร์หลอกลวงที่ใช้ social engineering ทำให้ตกใจ/กังวลว่ามีภัย แล้วชักจูงให้ผู้ใช้ทำให้เครื่องติดเชื้อเพื่อ "แก้" ภัยปลอม
- **Phishing**: พยายามหลอกให้เปิดเผยข้อมูลสำคัญ เช่น อีเมลจาก "ธนาคาร" ขอเลขบัญชีและ PIN
- **Rootkits**: ติดตั้งบนระบบที่ถูกเจาะแล้ว ซ่อนการบุกรุกและให้สิทธิ์ระดับสูง (privileged access) แก่ threat actor

**Common Malware Behaviors (หน้า 15)**: ไฟล์/โปรแกรม/ไอคอนแปลกๆ; antivirus และ firewall ถูกปิดหรือเปลี่ยนการตั้งค่า; หน้าจอค้าง/ระบบ crash; อีเมลถูกส่งไปยังรายชื่อผู้ติดต่อเองโดยไม่รู้; ไฟล์ถูกแก้ไข/ลบ; CPU และ/หรือ memory สูงขึ้น; เชื่อมต่อเครือข่ายมีปัญหา; คอมพิวเตอร์/เบราว์เซอร์ช้า; process หรือ service ที่ไม่รู้จักทำงาน; TCP/UDP ports ที่ไม่รู้จักเปิดอยู่; มีการเชื่อมต่อไป host บนอินเทอร์เน็ตโดยผู้ใช้ไม่ได้ทำ; พฤติกรรมแปลกๆ

**Types of Network Attacks (หน้า 16)**: แบ่งเป็น 3 กลุ่มหลัก **Reconnaissance, Access, Denial of Service** การจัดกลุ่มช่วยให้รับมือกับ "ประเภท" ของการโจมตีแทนการรับมือทีละการโจมตี (มีลายมือภาษาไทยข้าง Reconnaissance ทำนอง "รู้จักเป้าหมายให้ดี" อ่านได้ไม่ชัดเจน)

**Reconnaissance Attacks (หน้า 17)**
- หรือ **information gathering**: การค้นหาและทำแผนที่ระบบ บริการ หรือช่องโหว่โดยไม่ได้รับอนุญาต
- เปรียบเหมือนขโมยสำรวจละแวกบ้านโดยเดินเคาะประตูทำทีเป็นขายของ
- เรียกว่า **host profiling** เมื่อมุ่งเป้าที่ endpoint
- Recon มัก**เกิดก่อน** access attacks หรือ DoS และใช้เครื่องมือที่หาได้ทั่วไป

**Sample Reconnaissance Attacks (หน้า 18)** (ลำดับขั้นตอน)
1. **Perform an information query of a target**: หาข้อมูลเริ่มต้นของเป้าหมาย ด้วย Google search, ข้อมูลสาธารณะจาก DNS registries โดยใช้ **dig, nslookup, whois**
2. **Initiate a ping sweep of the target networks**: ping sweep เครือข่ายที่ได้จาก DNS query เพื่อหาว่า IP ไหน active และสร้าง logical topology
3. **Initiate a port scan of active IP addresses**: สแกน port ของ host ที่พบจาก ping sweep เพื่อหา port/service ที่เปิด เครื่องมือ: **Nmap, SuperScan, Angry IP Scanner, NetScan Tools**

**Access Attacks (หน้า 19)**: exploit ช่องโหว่ใน authentication services, FTP services, web services เหตุผล 3 ข้อ: **retrieve data, gain access to systems, escalate access privileges**

**Types of Access Attacks (หน้า 20)**
- **Password attack**: หารหัสผ่านสำคัญด้วย phishing, dictionary attacks, brute-force attacks, network sniffing หรือ social engineering
- **Pass-the-hash**: เข้าถึงเครื่องผู้ใช้แล้วใช้ malware ดึง password hashes ที่เก็บไว้ จากนั้นใช้ hash นั้น authenticate กับ server/อุปกรณ์อื่นระยะไกล
- **Trust exploitation**: ใช้ host ที่ได้รับความไว้วางใจเพื่อเข้าถึงทรัพยากรเครือข่าย
- **Port redirection**: ใช้ระบบที่ถูกเจาะเป็นฐานโจมตีเป้าหมายอื่น
- **Man-in-the-middle attack**: อยู่ระหว่างสองฝ่ายเพื่ออ่าน แก้ไข หรือ redirect ข้อมูล
- **IP, MAC, DHCP Spoofing**: อุปกรณ์หนึ่งปลอมเป็นอีกอุปกรณ์โดยปลอมข้อมูล address

**Denial of Service Attacks (หน้า 21)**: ทำให้บริการแก่ผู้ใช้ อุปกรณ์ หรือแอปหยุดชะงัก โดย (1) ส่งทราฟฟิกปริมาณมหาศาลท่วมเป้าหมาย หรือ (2) ใช้ packet ที่จัดรูปแบบผิด (maliciously formatted) เช่น packet ที่มี error ซึ่งแอประบุไม่ได้

**DDoS Attacks (หน้า 22)**: เจาะ host จำนวนมาก โจมตีจากหลายแหล่งที่ประสานกัน

| คำศัพท์ DDoS | ความหมาย |
|---|---|
| **Zombies** | กลุ่ม host ที่ถูกเจาะ (agents) ที่รันโค้ดอันตรายเรียกว่า robots (bots) |
| **Bots** | malware ที่ติด host แล้วสื่อสารกับ handler; ยังบันทึก keystrokes เก็บรหัสผ่าน ดักจับ packet ได้ |
| **Botnet** | กลุ่ม zombies ที่ติดเชื้อผ่าน self-propagating malware (bots) และถูกควบคุมโดย handlers |
| **Handlers** | master **command-and-control** server ที่ควบคุมกลุ่ม zombies ผู้สร้าง botnet ควบคุม zombies ระยะไกลได้ |
| **Botmaster** | threat actor ที่ควบคุม botnet และ handlers |

- แผนภาพ "Components of a DDoS Attack": Client/Attacker -> Handlers -> Agents/Zombies -> Victim ("Attacker uses many intermediate hosts, called zombies, to launch the attack")

#### 5. Protecting the Network (หน้า 23-40)

**5.1 Understanding Defense (หน้า 24-28)**

**Defense-in-Depth (หน้า 25)**
- หรือ **Castle Approach**: วาง security controls หลายชั้นทั่วระบบ IT
- ไม่มีองค์กรใดได้รับการปกป้องเต็มที่ด้วย security ชั้นเดียว
- ใช้หลายการป้องกันร่วมกัน เช่น firewalls, malware scanners, IDS, data encryption, integrity auditing
- หลายชั้นช่วยปิดช่องว่างที่เกิดจากการพึ่งโซลูชันเดียว
- หลักการ**ตรงข้าม**: **simplicity-in-security** คือมาตรการมากเกินไปอาจสร้างปัญหาหรือช่องว่างที่ผู้โจมตีใช้ได้

**Assets, Vulnerabilities, Threats (หน้า 26)**: Cybersecurity risk ประกอบด้วย
- **Assets**: สิ่งมีค่าที่ต้องปกป้อง เช่น servers, infrastructure devices, end devices และ asset ที่สำคัญที่สุดคือ **data**
- **Vulnerabilities**: จุดอ่อนในระบบหรือการออกแบบ
- **Threats**: อันตรายที่อาจเกิดกับ asset

**Identify Assets (หน้า 27)**: หลายองค์กรรู้แค่คร่าวๆ ว่าต้องปกป้องอะไร; อุปกรณ์และข้อมูลทั้งหมดที่องค์กรเป็นเจ้าของ/ดูแลคือ assets; **assets คือ attack surface**; Asset management = ทำ inventory ทุก asset + สร้างและใช้ policy/procedure ปกป้อง; ระบุว่า critical information เก็บที่ไหนและเข้าถึงอย่างไร

**Security Policy (หน้า 28)**
- ประโยชน์: แสดงความมุ่งมั่นด้าน security, กำหนดกฎพฤติกรรมที่คาดหวัง, สร้างความสม่ำเสมอในการดำเนินงาน/จัดซื้อ/บำรุงรักษา, กำหนดผลทางกฎหมายเมื่อละเมิด, ให้ทีม security ได้รับการสนับสนุนจากผู้บริหาร
- รายการ policy ในภาพ: (1) Identification and Authentication Policies (2) Password Policies (3) Acceptable Use Policies (4) Remote Access Policies (5) Network Maintenance Policies (6) Incident Handling Policies
- **Acceptable Use Policy (AUP)**: พบบ่อยที่สุด กำหนดว่าผู้ใช้ทำอะไรได้/ไม่ได้บนระบบ

**5.2 Access Control (หน้า 29-31)**

**Access Control Models (หน้า 30)**

| Model | หลักการ |
|---|---|
| **Mandatory access control (MAC)** | เข้มงวดที่สุด ให้สิทธิ์ตาม **security clearance** |
| **Discretionary access control (DAC)** | ผู้ใช้ควบคุมการเข้าถึงข้อมูลของตนเองในฐานะ **เจ้าของ** |
| **Non-Discretionary access control (RBAC)** | ให้สิทธิ์ตาม **role และหน้าที่ความรับผิดชอบ** หรือ role-based access control |
| **Attribute-based access control (ABAC)** | ให้สิทธิ์ตาม **attributes** ของทรัพยากร ผู้ใช้ และสภาพแวดล้อม เช่น ช่วงเวลาของวัน |

- **Principle of least privilege**: ผู้ใช้ควรได้รับสิทธิ์**น้อยที่สุดเท่าที่จำเป็น**ต่อการทำงาน

**AAA Operation (หน้า 31)**: Authentication, Authorization, and Accounting เป็นระบบ access control ที่ scalable
- **Authentication**: พิสูจน์ว่าเป็นคนที่อ้างจริง ("Who are you?")
- **Authorization**: กำหนดว่าเข้าถึงทรัพยากรใดและทำ operation ใดได้ ("How much can you spend?")
- **Accounting**: บันทึกว่าผู้ใช้ทำอะไรและเมื่อไร ("What did you spend it on?")
- (ภาพประกอบเปรียบเทียบกับใบแจ้งยอดบัตรเครดิต)

**5.3 Threat Intelligence (หน้า 32-40)**

**What is Threat Intelligence? (หน้า 33)**
- ข้อมูลที่**ผ่านการวิเคราะห์**เกี่ยวกับการโจมตีที่อาจเกิดหรือกำลังเกิด ช่วยองค์กรเข้าใจ ตรวจจับ และตอบสนองภัยไซเบอร์
- Benefits: ตรวจจับการโจมตีก่อนเกิด, เข้าใจว่าใครโจมตีและทำไม, เพิ่มประสิทธิภาพ incident response และ mitigation, **ลด false positives** ในเครื่องมือ security, สนับสนุนการวางแผนเชิงกลยุทธ์
- Sources:

| ประเภทแหล่ง | ตัวอย่าง |
|---|---|
| OSINT (Open Source Intelligence) | VirusTotal, Abuse.ch, AlienVault OTX |
| Commercial Feeds | FireEye, Recorded Future, CrowdStrike |
| Community Feeds | MISP, ThreatConnect |
| Government Sources | CERT, NCSC |

**Network Intelligence Communities (หน้า 34)**: องค์กร threat intelligence เช่น **CERT, SANS, MITRE** ให้ข้อมูลภัยคุกคามละเอียด (ภาพโลโก้เพิ่ม: FIRST, InfoSysSec, (ISC)2, MS-ISAC Multi-State Information Sharing & Analysis Center)

**Cisco Cybersecurity Reports (หน้า 35)**: รายงานประจำปีของ Cisco อัปเดตสถานะความพร้อมด้าน security, วิเคราะห์ช่องโหว่สำคัญ, ปัจจัยการโจมตีด้วย adware และ spam

**Cisco Talos (หน้า 36)**: Threat intelligence services ช่วยแลกเปลี่ยนข้อมูลภัย เช่น vulnerabilities, **indicators of compromise (IOC)**, เทคนิค mitigation/detection; Talos รวบรวมข้อมูลภัยที่ active, existing, emerging แล้วให้การปกป้องแก่สมาชิก

**FireEye (หน้า 37)**: บริษัท security ที่ให้ข้อมูลภัยใหม่และรายงาน threat intelligence

**Automated Indicator Sharing (AIS) (หน้า 38)**: โปรแกรมให้รัฐบาลกลางสหรัฐฯ กับภาคเอกชนแชร์ threat indicators; สร้าง ecosystem ที่เมื่อพบภัย จะแชร์ให้ชุมชนทันที

**Common Vulnerabilities and Exposures (CVE) (หน้า 39)**: ฐานข้อมูลช่องโหว่ที่ใช้ **standardized naming scheme** เพื่อให้แชร์ threat intelligence ง่าย

**Threat Intelligence Communication Standards (หน้า 40)**: มาตรฐาน CTI (Cyber Threat Intelligence) กำหนดโครงสร้างข้อมูลและโปรโตคอลสื่อสาร
- **STIX (Structured Threat Information Expression)**: ข้อกำหนดสำหรับแลกเปลี่ยนข้อมูลภัยไซเบอร์ระหว่างองค์กร
- **TAXII (Trusted Automated Exchange of Indicator Information)**: ข้อกำหนด application layer protocol สำหรับสื่อสาร CTI ผ่าน **HTTPS**; ออกแบบมา**เพื่อรองรับ STIX**

#### 6. Incident Response and Handling (หน้า 41-66)

**What is incident? (หน้า 42)** นิยาม 3 แหล่ง
- **Wikipedia**: event ที่อาจนำไปสู่การสูญเสียหรือหยุดชะงักของการดำเนินงาน บริการ หรือฟังก์ชันขององค์กร
- **ITIL** (Information Technology Infrastructure Library): event ใดๆ ที่ไม่ใช่ส่วนของการทำงานปกติของบริการ และทำให้หรืออาจทำให้บริการหยุดชะงักหรือคุณภาพลดลง
- **ISO27001**: information security events ที่ไม่ต้องการหรือไม่คาดคิด หนึ่งครั้งหรือหลายครั้ง ที่มีความเป็นไปได้สูงจะกระทบการดำเนินธุรกิจและคุกคาม information security

**What is Event? (หน้า 43)**: "event" คือเหตุการณ์ใดๆ ที่สังเกตได้ในระบบและ/หรือเครือข่าย; **ไม่ใช่ทุก event เป็น incident แต่ทุก incident เป็น event**

**Incident Response vs. Incident Handling (หน้า 44)** (อ้างอิง isc.sans.org)
- **Incident Response**: องค์ประกอบ**ทางเทคนิค**ทั้งหมดที่ต้องใช้วิเคราะห์และกักกัน (contain) incident ต้องมีทักษะ networking, log analysis, forensics
- **Incident Handling**: งาน**โลจิสติกส์ การสื่อสาร การประสานงาน และการวางแผน** เพื่อแก้ incident อย่างสงบและมีประสิทธิภาพ

**6.1 Incident Response Models - Threat Hunting (หน้า 45-58)**

**The Cyber Kill Chain (หน้า 46-53)**
- พัฒนาโดย **Lockheed Martin** เพื่อระบุและป้องกัน cyber intrusions
- ช่วยนักวิเคราะห์เข้าใจ techniques, tools, procedures ของ threat actors; ยิ่งผ่านขั้นมาก ผู้โจมตียิ่งเข้าถึงมาก; **เป้าหมายคือหยุดให้เร็วที่สุด**เพื่อลดความเสียหาย
- (หน้า 46 มีลายมือภาษาไทยด้านบน อ่านได้ไม่ชัด)

| ขั้น | ชื่อ | คำอธิบาย (ตามสไลด์) |
|---|---|---|
| 1 | **Reconnaissance**: Identify the Targets (หน้า 47) | ผู้โจมตีค้นคว้า รวบรวมข่าวกรอง เลือกเป้าหมาย; องค์กรอาจเปิดเผยข้อมูลผ่านเว็บไซต์ อุปกรณ์ที่เปิดสู่สาธารณะ ข่าว งานประชุม social media (ภาพ: "Researching target information") |
| 2 | **Weaponization**: Prepare the Operation (หน้า 48) | ใช้ข้อมูลช่องโหว่จาก recon เพื่อพัฒนาอาวุธต่อระบบเป้าหมาย (ภาพ: "Pairing remote malware with backdoor to create a payload") |
| 3 | **Delivery**: Launch the Operation (หน้า 49) | ส่งอาวุธผ่านเว็บไซต์, USB, หรือไฟล์แนบอีเมล |
| 4 | **Exploitation**: Gain Access to Victim (หน้า 50) | trigger อาวุธเพื่อ exploit ช่องโหว่และควบคุมเป้าหมาย (ภาพ: "Execute code on vulnerable system by triggering the code") |
| 5 | **Installation**: Establish Beachhead at the Victim (หน้า 51) | ติดตั้ง **back door** เพื่อเข้าถึงต่อเนื่อง |
| 6 | **Command and Control (CnC / C2)**: Remotely Control the Implants (หน้า 52) | ใช้ช่องทาง server ภายนอกส่งคำสั่งไปยังซอฟต์แวร์ที่ติดตั้งบนเป้าหมาย |
| 7 | **Actions on Objectives**: Achieve the Mission's Goal (หน้า 53) | ขั้นสุดท้าย บรรลุเป้าหมาย เช่น ขโมยข้อมูล, ทำ DDoS, ใช้เครือข่ายส่ง spam; ผู้โจมตีฝังรากลึกและอาจกำจัดยากมาก (ภาพ: Attacker uses "Hands on Keyboard" access) |

**The Diamond Model of Intrusion (หน้า 54-55)**
- ระบุ **4 ส่วน**ของ security incident:
  - **Adversary**: ผู้รับผิดชอบการบุกรุก
  - **Capability**: เครื่องมือหรือเทคนิคที่ใช้
  - **Infrastructure**: เส้นทางเครือข่ายที่ใช้สร้างและรักษา command and control
  - **Victim**: เป้าหมายของการโจมตี ซึ่งอาจถูกใช้เป็นส่วนหนึ่งของ infrastructure โจมตีรายอื่นต่อ
- "The **adversary** uses **capabilities** over **infrastructure** to attack the **victim**." แต่ละเส้นในโมเดลแสดงว่าแต่ละส่วนเชื่อมถึงกันอย่างไร
- **Meta-features** ขยายโมเดลด้วยองค์ประกอบสำคัญ (จากภาพ): Timestamp, Phase, Result, Direction, Methodology, Resources
- **Pivoting Across the Diamond Model** (หน้า 55): เหมาะแสดงการ pivot จาก event หนึ่งไปอีก event ตัวอย่าง 5 ขั้น:
  1. พนักงานแจ้งว่าเครื่องผิดปกติ สแกนพบ malware (Victim discovers malware)
  2. วิเคราะห์ malware พบรายชื่อ CnC domain names (Capability)
  3. domain names resolve เป็นรายการ IP addresses (Infrastructure)
  4. ใช้ IP ตรวจ log (firewall logs) หาเหยื่อรายอื่นในองค์กรที่ใช้ CnC channel
  5. ใช้ IP (ข้อมูลเจ้าของ IP) ระบุตัว adversary

**The VERIS Schema (หน้า 56-58)**
- **VERIS (Vocabulary for Event Recording and Incident Sharing)**: ชุด metrics สำหรับอธิบาย security incidents อย่างมีโครงสร้าง
- Risk ใน VERIS = **จุดตัดของ 4 landscapes: Threat, Asset, Impact, Control**; ข้อมูลแต่ละ landscape ช่วยเข้าใจระดับความเสี่ยง; VERIS ใช้ incident จริงช่วยประเมิน risk management
- **Create a VERIS Record** (หน้า 57): เริ่มจากข้อเท็จจริงพื้นฐานและใช้ VERIS elements ของชุมชน; field ที่จำเป็นมีเฉพาะที่ attribute นั้นมีอยู่; เพิ่มข้อมูลได้เมื่อรู้มากขึ้น; บันทึกเพิ่มด้วย VERIS labels
- **VERIS Community Database (VCDB)** (หน้า 58): ฐานข้อมูลแชร์ที่องค์กรส่งรายละเอียด incident ได้; ยิ่งใหญ่ยิ่งมีประโยชน์ต่อ prevention, detection, remediation และ risk management ประหยัดข้อมูล เวลา แรง และเงิน

**6.2 Incident Handling (หน้า 59-66)**

**CSIRT Overview (หน้า 60)**: **Computer Security Incident Response Team** (อ่านว่า "see-sert") กลุ่มในองค์กรที่ให้บริการปกป้อง asset; **ตอบสนอง incident ที่เกิดแล้ว** และให้บริการเชิงรุก (proactive) เช่น penetration testing, intrusion detection, security awareness training (prevent and resolve incidents)

**Types of CSIRTs (หน้า 61)**

| ประเภท | หน้าที่ |
|---|---|
| Internal | ใช้ในธนาคาร โรงพยาบาล มหาวิทยาลัย ฯลฯ |
| National | จัดการ incident ระดับประเทศ |
| Coordination center | ประสาน incident ข้ามหลาย CSIRT |
| Analysis centers | ใช้ข้อมูลจากหลายแหล่งหาแนวโน้ม (trends) |
| Vendor teams | แก้ไขช่องโหว่ใน hardware/software |
| Managed security service providers | บริการแบบเสียค่าธรรมเนียม (fee-based) |

**CERT (หน้า 62)**: **Computer Emergency Response Team** เป็นตัวย่อเครื่องหมายการค้าของ **Carnegie Mellon University**; ให้ security awareness, best practices, ข้อมูลช่องโหว่ แต่**ไม่ตอบสนองต่อ security incidents**; ประเทศอื่นต้องขออนุญาตใช้ชื่อ CERT

**NIST 800-61r2 (หน้า 63-66)**
- **Establishing an Incident Response Capability** (หน้า 63): NIST "Computer Security Incident Handling Guide" SP 800-61 rev 2 ให้แนวทาง: Incident handling, วิเคราะห์ข้อมูลที่เกี่ยวกับ incident, กำหนดการตอบสนองที่เหมาะสม; แนะนำให้ตั้ง **CSIRC** (computer security incident response capability) และสร้าง **Incident Response Policies, Plans, Procedures**
- **Incident Response Stakeholders** (หน้า 64): Management, Information Assurance, IT Support, Legal Department, Public Affairs and Media Relations, Human Resources, Business Continuity Planning, Physical Security and Facilities Management; ต้องได้ความร่วมมือ**ก่อน**เกิด incident เพื่อให้ CSIRT จัดการได้รวดเร็วและถูกต้อง
- **NIST Incident Response Life Cycle** (หน้า 65) 4 ขั้น:

| ขั้น | คำอธิบาย |
|---|---|
| 1. **Preparation** | สมาชิก CSIRT ได้รับการฝึกวิธีตอบสนอง incident |
| 2. **Detection and Analysis** | ผ่านการ**เฝ้าระวังต่อเนื่อง** CSIRT ระบุ วิเคราะห์ และยืนยัน incident อย่างรวดเร็ว |
| 3. **Containment, Eradication, and Recovery** | ดำเนินขั้นตอนกักกันภัย กำจัดผลกระทบต่อ asset และใช้ backup กู้คืนข้อมูลและซอฟต์แวร์ |
| 4. **Post-Incident Activities** | บันทึกว่าจัดการอย่างไร แนะนำการเปลี่ยนแปลงสำหรับอนาคต และระบุวิธีป้องกันการเกิดซ้ำ |

  - แผนภาพวงจร: Preparation -> Detection & Analysis <-> Containment, Eradication, and Recovery -> Post-Incident Activity -> วนกลับไป Preparation (มีลายมือภาษาไทยในสไลด์ เช่น บันทึกว่าหลังจบควรอัปเดต procedure และแชร์ข้อมูล incident ให้ CERT อ่านได้ไม่ชัดทั้งหมด)
- **Reporting Requirements and Information Sharing** (หน้า 66): องค์กรอาจมีข้อกำหนดรายงานตามกฎหมาย และผู้บริหารต้องรายงานต่อ stakeholders ลูกค้า vendor partners; NIST แนะนำให้แชร์ข้อมูล incident ด้วย **VERIS** โดย:
  - วางแผนประสานงานกับภายนอก**ก่อน**เกิด incident
  - ปรึกษาฝ่ายกฎหมายก่อนเริ่มประสานงาน
  - แชร์ข้อมูลตลอด incident response life cycle
  - ทำให้การแชร์เป็นอัตโนมัติให้มากที่สุด
  - ชั่งน้ำหนักประโยชน์ของการแชร์กับข้อเสียของการแชร์ข้อมูลอ่อนไหว
  - แชร์ข้อมูลที่เหมาะสมให้มากที่สุดกับองค์กรอื่น

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Threat | อันตรายที่อาจเกิดกับ asset (หน้า 5, 26) | Potential danger to an asset |
| Vulnerability | จุดอ่อนในระบบ/การออกแบบที่ถูกใช้ประโยชน์ได้ (หน้า 5, 26) | Weakness that could be exploited |
| Attack surface | จุดต่างๆ ที่ผู้โจมตีเข้าระบบได้ (หน้า 5, 27) | Points where an attacker could get in |
| Exploit (Remote / Local) | กลไกใช้ประโยชน์จากช่องโหว่ ผ่านเครือข่าย / มีสิทธิ์บนเครื่องแล้ว (หน้า 5) | Mechanism to leverage a vulnerability |
| Risk | ความเป็นไปได้ที่ threat จะ exploit vulnerability แล้วเกิดผลเสีย (หน้า 5) | Likelihood of undesirable consequence |
| Asset | สิ่งมีค่าขององค์กรที่ต้องปกป้อง สำคัญสุดคือ data (หน้า 26) | Anything of value to an organization |
| White / Grey / Black Hat | แฮกเกอร์สายดี / กึ่งกลาง / สายร้าย (หน้า 6) | Ethical / in-between / malicious hackers |
| Threat actor | คำเรียก grey hat และ black hat (หน้า 6) | Grey and black hat hackers |
| State-Sponsored | แฮกเกอร์ที่รัฐสนับสนุน (หน้า 7) | Government-backed attackers |
| Vulnerability Broker | ผู้หา exploit แล้วรายงาน vendor เพื่อรางวัล (หน้า 7) | Reports exploits to vendors for rewards |
| Bug bounty program | โปรแกรมให้รางวัลผู้พบช่องโหว่ (หน้า 7) | Reward program for reporting bugs |
| Cyber threat indicators / Attack indicators | คุณลักษณะเฉพาะที่ระบุการโจมตีได้ (หน้า 9) | Unique identifiable attributes of attacks |
| US-CERT | ทีมตอบสนองเหตุฉุกเฉินคอมพิวเตอร์ของสหรัฐฯ (หน้า 9) | United States Computer Emergency Readiness Team |
| Automated Indicator Sharing (AIS) | ระบบแชร์ threat indicators ระหว่างรัฐบาลสหรัฐฯ กับเอกชน (หน้า 9, 38) | US program to share threat indicators |
| Password cracker | เครื่องมือเดารหัสผ่าน (หน้า 10) | Tool to guess passwords |
| Packet crafting tool | สร้าง packet ปลอมทดสอบ firewall (หน้า 10) | Creates forged packets to test firewalls |
| Packet sniffer | ดักจับวิเคราะห์ packet (หน้า 10) | Captures and analyzes packets |
| Fuzzer | เครื่องมือค้นหาช่องโหว่ (หน้า 10) | Discovers security vulnerabilities |
| Debugger | reverse engineer binary (หน้า 10) | Reverse engineers binaries |
| Eavesdropping | การดักฟังทราฟฟิก (หน้า 11) | Capturing and listening to traffic |
| Data modification | แก้ข้อมูลใน packet โดยไม่ให้รู้ (หน้า 11) | Altering captured packet data |
| IP address spoofing | ปลอม IP ต้นทางให้ดูเหมือนภายใน (หน้า 11) | Forging packet source address |
| Compromised-Key attack | ได้ secret key แล้วเข้าถึงการสื่อสาร (หน้า 11) | Access via obtained secret key |
| Malware | ซอฟต์แวร์ประสงค์ร้าย (หน้า 13) | Malicious software |
| Spyware | สอดแนมผู้ใช้แล้วส่งข้อมูลออก (หน้า 14) | Gathers user info without consent |
| Adware | แสดงโฆษณา pop-up สร้างรายได้ (หน้า 14) | Displays ads for revenue |
| Scareware | หลอกให้กลัวแล้วทำให้เครื่องติดเชื้อ (หน้า 14) | Scam software inducing fear |
| Phishing | หลอกให้เปิดเผยข้อมูลสำคัญ (หน้า 14) | Tricking people into disclosing info |
| Rootkit | ซ่อนการบุกรุกและให้สิทธิ์สูง (หน้า 14) | Hides intrusion, gives privileged access |
| Key logger | บันทึกการกดแป้นพิมพ์ (หน้า 14) | Records keystrokes |
| Reconnaissance attack | การสอดแนม/รวบรวมข้อมูลเป้าหมาย (หน้า 17) | Unauthorized discovery and mapping |
| Host profiling | recon ที่มุ่งเป้า endpoint (หน้า 17) | Reconnaissance against an endpoint |
| Ping sweep | ping ทั้งช่วง IP หา host ที่ active (หน้า 18) | Finding live IP addresses |
| Port scan | สแกนหา port/service ที่เปิด (หน้า 18) | Finding open ports/services |
| Access attack | โจมตีเพื่อเอาข้อมูล เข้าระบบ หรือยกระดับสิทธิ์ (หน้า 19) | Retrieve data, gain access, escalate privileges |
| Privilege escalation | การยกระดับสิทธิ์ (หน้า 19) | Gaining higher access rights |
| Dictionary / Brute-force attack | เดารหัสจากพจนานุกรม / ลองทุกค่า (หน้า 20) | Password guessing methods |
| Pass-the-hash | ใช้ password hash ที่ขโมยมา authenticate (หน้า 20) | Authenticating with stolen hashes |
| Trust exploitation | ใช้ host ที่ได้รับความไว้วางใจ (หน้า 20) | Using a trusted host to gain access |
| Port redirection | ใช้เครื่องที่ถูกเจาะเป็นฐานโจมตีต่อ (หน้า 20) | Using compromised system to attack others |
| IP/MAC/DHCP Spoofing | ปลอม address เพื่อเป็นอุปกรณ์อื่น (หน้า 20) | Falsifying address data |
| Denial of Service (DoS) | ทำให้บริการหยุดชะงัก (หน้า 21) | Interrupting service availability |
| Zombies / Bots / Botnet | เครื่องถูกเจาะ / malware ควบคุม / กลุ่ม zombies (หน้า 22) | Compromised hosts / malware / group |
| Handlers | C2 server ควบคุม zombies (หน้า 22) | Master command-and-control servers |
| Botmaster | ผู้ควบคุม botnet และ handlers (หน้า 22) | Threat actor controlling the botnet |
| Defense-in-Depth (Castle Approach) | ป้องกันหลายชั้น (หน้า 25) | Multiple layers of security controls |
| Simplicity-in-security | หลักตรงข้าม: มาตรการมากไปก่อช่องว่าง (หน้า 25) | Opposing principle to defense in depth |
| Asset management | การทำ inventory และ policy ปกป้อง asset (หน้า 27) | Inventorying and protecting assets |
| Security policy | นโยบายความปลอดภัยขององค์กร (หน้า 28) | Organization's security rules |
| Acceptable Use Policy (AUP) | นโยบายการใช้งานที่ยอมรับได้ (หน้า 28) | What users may/may not do |
| MAC | ควบคุมตาม security clearance เข้มที่สุด (หน้า 30) | Mandatory access control |
| DAC | เจ้าของข้อมูลกำหนดสิทธิ์เอง (หน้า 30) | Discretionary access control |
| RBAC (Non-Discretionary) | ควบคุมตาม role (หน้า 30) | Role-based access control |
| ABAC | ควบคุมตาม attributes เช่นเวลา (หน้า 30) | Attribute-based access control |
| Principle of least privilege | ให้สิทธิ์น้อยที่สุดที่จำเป็น (หน้า 30) | Minimum access required |
| AAA | Authentication, Authorization, Accounting (หน้า 31) | Scalable access control framework |
| Threat Intelligence | ข้อมูลภัยคุกคามที่ผ่านการวิเคราะห์ (หน้า 33) | Analyzed info about attacks |
| OSINT | ข่าวกรองจากแหล่งเปิด (หน้า 33) | Open Source Intelligence |
| False positive | การแจ้งเตือนผิดพลาด (หน้า 33) | Incorrect alert |
| IOC | ตัวบ่งชี้การถูกเจาะ (หน้า 36) | Indicators of compromise |
| Cisco Talos | บริการ threat intelligence ของ Cisco (หน้า 36) | Cisco's threat intelligence group |
| CVE | ฐานข้อมูลช่องโหว่ที่ตั้งชื่อเป็นมาตรฐาน (หน้า 39) | Common Vulnerabilities and Exposures |
| CTI | ข่าวกรองภัยไซเบอร์ (หน้า 40) | Cyber Threat Intelligence |
| STIX | รูปแบบโครงสร้างข้อมูลภัยไซเบอร์ (หน้า 40) | Structured Threat Information Expression |
| TAXII | โปรโตคอลส่ง CTI ผ่าน HTTPS รองรับ STIX (หน้า 40) | Trusted Automated Exchange of Indicator Information |
| Incident | เหตุการณ์ที่กระทบ/อาจกระทบการดำเนินงานหรือ security (หน้า 42) | Event disrupting or threatening operations |
| ITIL | กรอบแนวปฏิบัติการจัดการบริการ IT (หน้า 42) | Information Technology Infrastructure Library |
| Event | เหตุการณ์ที่สังเกตได้ในระบบ/เครือข่าย (หน้า 43) | Any observable occurrence |
| Incident Response | ส่วนเทคนิคของการวิเคราะห์และ contain incident (หน้า 44) | Technical components to analyze/contain |
| Incident Handling | ส่วนโลจิสติกส์ สื่อสาร ประสานงาน วางแผน (หน้า 44) | Logistics, communication, coordination |
| Cyber Kill Chain | 7 ขั้นของการบุกรุก โดย Lockheed Martin (หน้า 46) | Lockheed Martin intrusion model |
| Weaponization | การสร้างอาวุธ/payload (หน้า 48) | Developing a weapon against targets |
| Payload | malware + backdoor ที่จะส่งไป (หน้า 46) | Weaponized malicious content |
| Beachhead | ฐานที่มั่นในเครื่องเหยื่อ (หน้า 51) | Foothold on victim system |
| Command and Control (CnC/C2) | ช่องทาง server ภายนอกสั่งการเครื่องเหยื่อ (หน้า 52) | Outside server channel to control target |
| Actions on Objectives | ขั้นบรรลุเป้าหมายการโจมตี (หน้า 53) | Achieving attack goals |
| Diamond Model | โมเดล 4 ส่วน Adversary, Capability, Infrastructure, Victim (หน้า 54) | Four-part intrusion analysis model |
| Meta-features | ข้อมูลเสริมของ Diamond Model (Timestamp, Phase ฯลฯ) (หน้า 54) | Additional model elements |
| Pivoting | การไล่จาก event/ข้อมูลหนึ่งไปอีกจุด (หน้า 55) | Moving from one event to the next |
| VERIS | ชุด metrics อธิบาย incident แบบมีโครงสร้าง (หน้า 56) | Vocabulary for Event Recording and Incident Sharing |
| VCDB | ฐานข้อมูล incident ของชุมชน VERIS (หน้า 58) | VERIS Community Database |
| CSIRT | ทีมตอบสนอง incident ด้านความปลอดภัยคอมพิวเตอร์ (หน้า 60) | Computer Security Incident Response Team |
| CERT | ชื่อการค้าของ Carnegie Mellon ให้ awareness แต่ไม่ตอบสนอง incident (หน้า 62) | Computer Emergency Response Team |
| NIST SP 800-61r2 | คู่มือ Computer Security Incident Handling Guide (หน้า 63) | NIST incident handling guide |
| CSIRC | ขีดความสามารถในการตอบสนอง incident (หน้า 63) | Computer security incident response capability |
| Stakeholders | ผู้มีส่วนเกี่ยวข้องในการจัดการ incident (หน้า 64) | Groups involved in incident handling |
| Containment / Eradication / Recovery | กักกัน / กำจัด / กู้คืน (หน้า 65) | Contain, remove, restore |
| Post-Incident Activities | บันทึกบทเรียนหลังเหตุการณ์ (หน้า 65) | Documentation and lessons learned |

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Google search | หาข้อมูลเริ่มต้นของเป้าหมาย (recon) | ขั้น information query (หน้า 18) |
| dig | query ข้อมูล DNS | ระบุชื่อเครื่องมือ (หน้า 18) ไม่มีตัวอย่างคำสั่ง |
| nslookup | query ข้อมูล DNS | (หน้า 18) |
| whois | ดูข้อมูลการจดทะเบียนโดเมนจาก DNS registries | (หน้า 18) |
| Ping sweep | หา IP ที่ active สร้าง logical topology | (หน้า 18) |
| Nmap, SuperScan, Angry IP Scanner, NetScan Tools | port scanning หา port/service ที่เปิด | (หน้า 18) |
| ประเภทเครื่องมือ pentest 13 ประเภท | password crackers, wireless hacking, network scanning, packet crafting, packet sniffers, rootkit detectors, fuzzers, forensic, debuggers, hacking OS, encryption, vulnerability exploitation, vulnerability scanners | (หน้า 10) ไม่ระบุชื่อผลิตภัณฑ์ |
| Firewalls, malware scanners, IDS, data encryption, integrity auditing | ชั้นการป้องกันใน Defense-in-Depth | (หน้า 25) |
| AAA | ระบบ access control (Authentication, Authorization, Accounting) | ตัวอย่างใบแจ้งยอดบัตรเครดิต (หน้า 31) |
| VirusTotal, Abuse.ch, AlienVault OTX | แหล่ง OSINT threat intelligence | (หน้า 33) |
| FireEye, Recorded Future, CrowdStrike | commercial threat intelligence feeds | (หน้า 33, 37) |
| MISP, ThreatConnect | community threat intelligence feeds | (หน้า 33) |
| CERT, NCSC | แหล่ง threat intelligence ภาครัฐ | (หน้า 33) |
| CERT, SANS, MITRE (และ FIRST, InfoSysSec, (ISC)2, MS-ISAC) | network intelligence communities | (หน้า 34) |
| Cisco Cybersecurity Report | รายงานประจำปีด้าน security | (หน้า 35) |
| Cisco Talos | threat intelligence service แชร์ vulnerabilities, IOC | (หน้า 36) |
| AIS | แชร์ threat indicators อัตโนมัติ | (หน้า 9, 38) |
| CVE | ฐานข้อมูลช่องโหว่แบบตั้งชื่อมาตรฐาน | (หน้า 39) |
| STIX / TAXII | มาตรฐานรูปแบบข้อมูล / โปรโตคอลส่ง CTI ผ่าน HTTPS | (หน้า 40) |
| VERIS / VCDB | schema และฐานข้อมูลบันทึกและแชร์ incident | (หน้า 56-58, 66) |

### จุดที่น่าจะออกสอบ
- ความต่างของ **Threat, Vulnerability, Exploit (remote/local), Risk** (หน้า 5) และองค์ประกอบ cybersecurity risk: Assets, Vulnerabilities, Threats (หน้า 26)
- White/Grey/Black hat และ "threat actors = grey + black hat" (หน้า 6); ประเภท threat actors รวม Vulnerability Broker/bug bounty (หน้า 7)
- AIS ใช้โดย DHS และ US-CERT (หน้า 9, 38)
- 8 categories of network attacks (หน้า 11) และพฤติกรรมของเครื่องที่ติด malware (หน้า 15)
- ความต่าง Spyware / Adware / Scareware / Phishing / Rootkit (หน้า 14)
- การโจมตีเครือข่าย 3 กลุ่ม **Reconnaissance, Access, DoS** (หน้า 16) และลำดับ recon: information query (dig, nslookup, whois) -> ping sweep -> port scan (Nmap ฯลฯ) (หน้า 18)
- เหตุผล 3 ข้อของ access attacks และประเภท: password attack, **pass-the-hash**, trust exploitation, port redirection, MitM, spoofing (หน้า 19-20)
- คำศัพท์ DDoS: Zombies, Bots, Botnet, Handlers, Botmaster (หน้า 22)
- Defense-in-Depth (Castle Approach) vs simplicity-in-security (หน้า 25)
- รายการ security policy 6 ข้อ และ AUP (หน้า 28)
- **Access control models: MAC / DAC / RBAC (Non-Discretionary) / ABAC** และ least privilege (หน้า 30)
- **AAA**: Authentication (Who are you?), Authorization (How much can you spend?), Accounting (What did you spend it on?) (หน้า 31)
- แหล่ง Threat Intelligence 4 ประเภท (OSINT/Commercial/Community/Government) และประโยชน์ (หน้า 33); CVE (หน้า 39); **STIX vs TAXII** (TAXII ใช้ HTTPS รองรับ STIX) (หน้า 40)
- นิยาม incident (Wikipedia/ITIL/ISO27001) และ **"ไม่ใช่ทุก event เป็น incident แต่ทุก incident เป็น event"** (หน้า 42-43)
- Incident Response (เทคนิค) vs Incident Handling (โลจิสติกส์/สื่อสาร/ประสานงาน) (หน้า 44)
- **Cyber Kill Chain 7 ขั้นเรียงลำดับ**: Reconnaissance -> Weaponization -> Delivery -> Exploitation -> Installation -> Command & Control -> Actions on Objectives (Lockheed Martin, หยุดให้เร็วที่สุด) (หน้า 46-53) อาจถามให้จับคู่เหตุการณ์กับขั้น เช่น ติดตั้ง backdoor = Installation, ส่งไฟล์แนบอีเมล = Delivery
- **Diamond Model 4 ส่วน** และประโยค "adversary uses capabilities over infrastructure to attack the victim" และตัวอย่าง pivoting 5 ขั้น (หน้า 54-55)
- VERIS: risk = จุดตัด Threat, Asset, Impact, Control; VCDB (หน้า 56-58)
- CSIRT (reactive + proactive) และประเภท CSIRT 6 แบบ (หน้า 60-61); **CERT ไม่ตอบสนอง incident** และเป็นเครื่องหมายการค้าของ Carnegie Mellon (หน้า 62)
- **NIST 800-61r2 Life Cycle 4 ขั้น**: Preparation -> Detection and Analysis -> Containment, Eradication, and Recovery -> Post-Incident Activities (หน้า 65); Policies/Plans/Procedures (หน้า 63); stakeholders (หน้า 64); แนวทางการแชร์ข้อมูลด้วย VERIS (หน้า 66)
