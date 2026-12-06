# System & Network Defense, Cloud Security (Module 12, Module 17)

> ที่มา: Cybersecurity Essentials 3.0 (Cisco) — Module 12 (83 หน้า), Module 17 (54 หน้า)
> เลขหน้าอ้างอิงตามเลขสไลด์ใน PDF ข้อความที่มีป้าย "(อธิบายเพิ่ม)" คือคำอธิบายสั้น ๆ ที่ไม่ได้อยู่ในไฟล์

---

## Cybersecurity Essentials 3.0-Module12 — Module 12: System and Network Defense

### ภาพรวม
Module นี้ว่าด้วยการป้องกันระบบและเครือข่าย (System and Network Defense) หลายระดับ ตั้งแต่ Physical Security (รั้ว, Biometrics, การเฝ้าระวัง, RFID), Application Security (กระบวนการพัฒนา, secure coding, input validation, integrity check), Network Hardening ทั้งด้าน Services/Protocols (DHCP, DNS, ICMP, RIP, NTP, SSH/Telnet/SCP) และ Segmentation (VLAN, DMZ), การ harden อุปกรณ์ไร้สายและมือถือ (WEP/WPA/WPA2/WPA3/WPS) ไปจนถึง Cybersecurity Resilience (High Availability, N+1, RAID, STP, Router Redundancy, Backup, Power, HVAC) และ Embedded/Specialized Systems (SCADA, IoT, SoC) (หน้า 2)

### เนื้อหาละเอียด

**Module Objectives (หน้า 2)** — เป้าหมาย: นำการป้องกันระบบและเครือข่ายด้านต่าง ๆ ไปใช้ หัวข้อย่อย: Physical Security, Application Security, Network Hardening: Services and Protocols, Network Hardening: Segmentation, Hardening Wireless and Mobile Devices, Cybersecurity Resilience, Embedded and Specialized Systems

#### 12.1 Physical Security (หน้า 3–11)

**Fencing and Physical Barriers (หน้า 4–5)**
- Barricades หรือ fencing มักเป็นสิ่งแรกที่นึกถึงในเรื่อง physical security เป็นชั้นป้องกันนอกสุด (outermost layer) และมองเห็นชัดที่สุด ต้องได้มาตรฐานการออกแบบและวัสดุ (หน้า 4)
- ส่วนประกอบของ physical barriers: Perimeter fence system, Security gate system, **Bollards** (เสาเตี้ยกันยานพาหนะพุ่งชน), Vehicle entry barriers, Guard shelters, Fencing (หน้า 4)
- Fence = สิ่งกีดขวางที่ล้อมพื้นที่ปลอดภัยและกำหนดขอบเขต (หน้า 5)
- **แนวทางความสูงรั้ว (หน้า 5)**:

| ความสูง | ผล |
|---|---|
| 1 เมตร (3–4 ft) | ยับยั้งได้แค่ผู้บุกรุกทั่วไป (casual trespassers) |
| 2 เมตร (6–7 ft) | สูงเกินกว่าผู้บุกรุกทั่วไปจะปีนได้ |
| 2.5 เมตร (8 ft) | ชะลอผู้บุกรุกที่ตั้งใจจริง (determined intruder) ได้เพียงจำกัด |

- พื้นที่ความปลอดภัยสูงมักต้องมี "top guard" เช่น barbed wire (ลวดหนาม) หรือ concertina wire (ลวดหีบเพลง) (หน้า 5)
- กฎหมายท้องถิ่นอาจจำกัดชนิดรั้ว, รั้วต้องดูแลสม่ำเสมอ, ห้ามจอดรถใกล้รั้ว เพราะช่วยให้ปีนข้ามหรือทำลายรั้วได้ (หน้า 5)

**Biometrics (หน้า 6–8)**
- Biometrics = ลักษณะทางสรีระ (physiological) หรือพฤติกรรม (behavioral) ของบุคคล ใช้ระบุตัวตนและให้สิทธิ์เข้าถึง (หน้า 6)
- วัดได้จาก: face, fingerprint, hand geometry, iris, retina, signature, voice (หน้า 6)
- ตัวอย่าง: สมาร์ทโฟนใช้ fingerprint reader ปลดล็อกและเข้าแอป รวมถึง online banking/payment (หน้า 6)
- **ปัจจัยในการเลือกระบบ Biometric (หน้า 7)**: Accuracy, Speed/throughput rate, Acceptability to users, Uniqueness of the biometric organ and action, Resistance to counterfeiting, Reliability, Data storage requirements, Enrollment time, Intrusiveness of the scan
- ปัจจัยที่สำคัญที่สุดคือ **Accuracy** ซึ่งแสดงเป็นชนิดและอัตราของ error (หน้า 7)
- **ประเภท Error (หน้า 8)**:
  - **Type I error = False Rejection** — ปฏิเสธคนที่มีสิทธิ์ ส่งผลเสียต่อธุรกิจ (เช่น retail/banking เสียยอดขายหรือธุรกรรม)
  - **Type II error = False Acceptance** — ยอมให้คนที่ไม่มีสิทธิ์เข้า แฮกเกอร์อาจเข้าถึงได้ จึง**ถือว่าสำคัญที่สุด**สำหรับระบบ biometric access control
  - **Acceptance rate** = อัตรา (%) ที่ระบบยอมรับคนที่ไม่ได้ลงทะเบียนหรือผู้แอบอ้างว่าเป็นผู้ใช้จริง คือ อัตรา Type II error ต่อจำนวนครั้งที่ให้สิทธิ์ทั้งหมด
- ในสรุปท้ายบท: ค่าที่ใช้บอกความแม่นยำโดยรวมของระบบ biometric คือ **Crossover Error Rate (CER)** (หน้า 79)

**Surveillance (หน้า 9–11)**
- Physical access control หลายแบบ (deterrent, detection) สุดท้ายต้องอาศัยคนเข้าไประงับเหตุ (หน้า 9)
- **Video and Electronic Surveillance** — เสริมหรือบางกรณีแทน security guard ได้ ข้อดี: เฝ้าดูพื้นที่ได้แม้ไม่มีคน, บันทึกวิดีโอ/ข้อมูลไว้นาน, เชื่อมกับ motion detection และการแจ้งเตือน ในพื้นที่ความปลอดภัยสูงควรติดที่ทางเข้า ทางออก loading bays บันไดหนีไฟ (stairwells) และจุดทิ้งขยะ (refuse collection areas) (หน้า 9)
- **Guards and Escorts** — เหมาะกับการควบคุมที่ต้องตอบสนองทันที ข้อเสีย: ค่าใช้จ่าย, ตรวจ/บันทึก traffic ปริมาณมากไม่ได้, human error ข้อดี: ปรับตัวได้ดีกว่าระบบอัตโนมัติ แยกแยะสถานการณ์และตัดสินใจได้ทันที (หน้า 10)
- **RFID and Wireless Surveillance (หน้า 11)** — การจัดการและหาตำแหน่ง asset ยากขึ้นเพราะมือถือ/IoT เพิ่มขึ้น
  - ติด RFID reader ในกรอบประตูพื้นที่ปลอดภัยโดยไม่ให้เห็น
  - RFID asset tag ติดตาม asset ที่ถูกนำออกจากพื้นที่ปลอดภัยได้
  - อ่านหลาย tag พร้อมกันได้, **ไม่ต้องการ line-of-sight**, อ่าน tag ที่มองไม่เห็นได้ (ต่างจาก barcode/ป้ายที่ต้องมองเห็น)

#### 12.2 Application Security (หน้า 12–24)

**Application Development (หน้า 13–14)** — กระบวนการที่รักษาความปลอดภัยทุกขั้น:
- **Developing and testing** — พัฒนาใน development environment (เข้มงวดน้อยกว่า live environment, security level ต่ำกว่า), ใช้ version control ติดตามการเปลี่ยนแปลงโค้ด, ใช้ sandbox เพื่อไม่ให้โค้ดถูกเขียนทับ; ในการทดสอบดูว่าโค้ดทำงานกับ environment ปกติอย่างไร, **QA (Quality Assurance)** หา defect (หน้า 13)
- **Staging and production** — staging ต้องใกล้เคียง production มากที่สุด เพื่อตรวจว่าซอฟต์แวร์ทำงานภายใต้ security settings ที่กำหนด แล้วจึง deploy ไป production (หน้า 14)
- **Provisioning and deprovisioning** — Provisioning = สร้าง/อัปเดตซอฟต์แวร์, Deprovisioning = ถอดออก; ใช้ self-service portal ทำอัตโนมัติได้ (หน้า 14)

**Security Coding Techniques (หน้า 15–16)**
- **Normalization** — จัดระเบียบข้อมูลใน database รักษา data integrity; แปลง input string ให้อยู่รูปแบบง่ายที่สุดที่รู้จัก ให้ทุก string มี binary representation ไม่ซ้ำ และระบุ input อันตรายได้ (หน้า 15)
- **Stored procedure** — กลุ่มคำสั่ง SQL ที่ precompiled เก็บใน database เพื่อทำงานหนึ่ง ๆ; ใช้รับ input parameters จาก client ช่วยลด network traffic และได้ผลเร็วขึ้น (หน้า 15)
- **Obfuscation** — ซ่อนข้อมูลจริงด้วยตัวอักษร/ข้อมูลสุ่ม; **Camouflage** — แทนข้อมูลอ่อนไหวด้วยข้อมูลสมมุติที่ดูสมจริง; ทั้งสองใช้ป้องกันการ reverse engineering (หน้า 15)
- **Code reuse** — ใช้ซอฟต์แวร์เดิมสร้างของใหม่ ประหยัดเวลา/ต้นทุน แต่ต้องระวังช่องโหว่ติดมา (หน้า 16)
- **SDKs และ third-party libraries** — คลังโค้ดช่วยให้พัฒนาเร็วและถูกลง ข้อเสีย: ช่องโหว่ใน SDK/library กระทบหลายแอปพร้อมกัน (หน้า 16)

**Input Validation (หน้า 17)** — การควบคุม data input คือกุญแจรักษา database integrity; การโจมตีจำนวนมากใส่ malformed data ทำให้แอปสับสน ล่ม หรือเปิดเผยข้อมูลมากเกินไป
- ตัวอย่าง: ลูกค้ากรอกฟอร์มสมัคร newsletter → ระบบส่งอีเมลยืนยันพร้อม URL → แฮกเกอร์แก้ URL link เปลี่ยน username, email หรือสถานะสมาชิก → ทำเป็นอัตโนมัติจนท่วม database ด้วยสมาชิกปลอมนับพัน

**Validation Rules (หน้า 18)** — ตรวจว่าข้อมูลอยู่ในพารามิเตอร์ที่ผู้ออกแบบ database กำหนด ช่วยให้ข้อมูล complete, accurate, consistent เกณฑ์:

| เกณฑ์ | ตรวจอะไร |
|---|---|
| Size | จำนวนตัวอักษรในข้อมูล |
| Format | ข้อมูลตรงตามรูปแบบที่กำหนด |
| Consistency | ความสอดคล้องของรหัสในข้อมูลที่เกี่ยวข้องกัน |
| Range | ค่าอยู่ระหว่างค่าต่ำสุดและสูงสุด |
| Check digit | คำนวณเพิ่มเพื่อสร้างหลักตรวจสอบ ใช้ตรวจจับ error |

**Integrity Checks (หน้า 19–21)**
- Integrity check วัดความสม่ำเสมอของข้อมูลในไฟล์ รูปภาพ หรือ record ว่าไม่เสียหาย โดยใช้ **hash function** ถ่าย snapshot แล้วใช้เทียบว่าไม่เปลี่ยน; **checksum** เป็นตัวอย่าง hash function (หน้า 19)
- **Checksum ทำงานอย่างไร**: ตรวจ integrity ของไฟล์/string ก่อนและหลังส่งข้ามเครือข่าย → แปลงข้อมูลแต่ละส่วนเป็นค่าแล้วรวมผล → ฝั่งรับทำซ้ำ ถ้าผลรวมเท่ากัน = ข้อมูลถูกต้อง, ไม่เท่า = ถูกเปลี่ยนระหว่างทาง (หน้า 20)
- **Hash functions** ทั่วไป: **MD5, SHA-1, SHA-256, SHA-512** (หน้า 20)
- **Version control** — ป้องกันผู้ใช้ที่มีสิทธิ์แก้ไขโดยไม่ตั้งใจ; ผู้ใช้สองคนแก้ object เดียวกัน (ไฟล์, record, transaction) พร้อมกันไม่ได้ (หน้า 21)
- **Backups** — backup ที่ถูกต้องช่วยรักษา integrity เมื่อข้อมูลเสีย ต้องตรวจสอบกระบวนการ backup ด้วย (หน้า 21)
- **Authorization** — กำหนดว่าใครเข้าถึงทรัพยากรได้ตามหลัก need-to-know เช่น file permissions/user access controls; admin ตั้งไฟล์เป็น read-only ผู้ใช้จะแก้ไม่ได้ (หน้า 21)

**Other Application Security Practices (หน้า 22)**
- **Code signing** — พิสูจน์ว่าซอฟต์แวร์เป็นของแท้: executable ถูก digitally signed ยืนยันตัวตนผู้เขียน และยืนยันว่าโค้ดไม่ถูกแก้ตั้งแต่ลงนาม
- **Secure cookies** — server ส่ง HTTP response สั่งให้ browser สร้าง cookie เก็บข้อมูลสำหรับ request ถัดไป; ควรใช้ cookie กับ **HTTPS** เพื่อไม่ให้ส่งผ่าน HTTP ที่ไม่เข้ารหัส

**Managing Threats to Applications (หน้า 23–24)**

| ภัยคุกคาม | มาตรการ |
|---|---|
| Unauthorized access to data centers, computer rooms, wiring closets | มี policies, standards, procedures สำหรับพนักงานและผู้มาเยือน |
| Server and system downtime | Business continuity plan + Disaster recovery plan สำหรับแอปและข้อมูลสำคัญ |
| Network OS software vulnerability | Policy การอัปเดตแอป/OS, ติดตั้ง patch สม่ำเสมอ |
| Unauthorized access to systems | Multi-factor authentication, ตรวจ log files |
| Data loss | Data classification standards, backup procedures |
| Software development vulnerabilities | ทดสอบซอฟต์แวร์ก่อนเปิดใช้ |

#### 12.3 Network Hardening: Services and Protocols (หน้า 25–32)

**Network and Routing Services (หน้า 26–31)**
- แฮกเกอร์ใช้ network service ที่มีช่องโหว่โจมตีอุปกรณ์หรือใช้อุปกรณ์เป็นส่วนหนึ่งของการโจมตี (หน้า 26)
- **Port scanner** — ส่งข้อความไปทุก port แล้วรอคำตอบ ซึ่งบอกว่า port ถูกใช้อย่างไรและเปิดอยู่หรือไม่; แฮกเกอร์ก็ใช้ด้วยเหตุผลเดียวกัน; การ secure service คือให้เปิดเฉพาะ port ที่จำเป็น (หน้า 26)
- **DHCP (Dynamic Host Configuration Protocol)** (หน้า 27) — server แจก IP address และค่า config ให้อุปกรณ์ (เหมือนได้ "permission slip" ใช้เครือข่าย); แฮกเกอร์โจมตี DHCP server เพื่อทำให้อุปกรณ์เข้าเครือข่ายไม่ได้; **DHCP snooping** ป้องกัน rogue DHCP server โดยตรวจข้อความจากแหล่งที่ไม่ trusted
  - Checklist: ป้องกันทางกายภาพ, ลง patch, วางหลัง firewall, ตรวจ DHCP logs, มี antivirus ดี, ถอน service/แอปที่ไม่ใช้, ปิด port ที่ไม่ใช้
- **DNS (Domain Name System)** (หน้า 28) — แปลง URL เช่น www.cisco.com เป็น IP address; **DNSSEC (DNS Security Extensions)** ใช้ digital signatures เสริม authentication และป้องกันภัยต่อ DNS
  - Checklist: อัปเดต DNS software, ไม่ให้ version string เปิดเผยข้อมูล, แยก DNS ภายใน/ภายนอก, จำกัด transaction ตาม client IP, ใช้ transaction signatures, ปิด/จำกัด zone transfers และ dynamic updates, เปิด logging และวิเคราะห์, ใช้ DNSSEC, Sign zones
- **ICMP (Internet Control Messaging Protocol)** (หน้า 29) — ส่ง error message เช่น service ไม่พร้อม หรือ host ไปไม่ถึง router; คำสั่ง **ping** ใช้ ICMP ทดสอบ reachability (ส่ง ICMP แล้วรอ reply); แฮกเกอร์ใช้ ICMP ทำ reconnaissance, DoS, covert channel attacks → หลายเครือข่ายจึง filter ICMP requests
- **RIP (Routing Information Protocol)** (หน้า 30) — จำกัดจำนวน hop สูงสุด **15 hops**; แลกเปลี่ยนข้อมูลว่า router ไปถึงเครือข่ายใดและไกลแค่ไหน; เลือกเส้นทางตาม hop count; การโจมตี routing กระทบ performance/availability และอาจ redirect traffic → ใช้ secure services ที่มี authentication + patch/update
- **NTP (Network Time Protocol)** (หน้า 31) — sync นาฬิกาเครื่องในเครือข่ายกับ NTP server; เวลาที่ถูกต้องสำคัญต่อ timestamp ของเหตุการณ์ (เช่น security violations), การตีความ syslog และ digital certificates; แฮกเกอร์โจมตี timeserver เพื่อรบกวนการสื่อสารที่พึ่ง certificate และซ่อนร่องรอย → ใช้ **NTP Authentication**

**Telnet, SSH, and SCP (หน้า 32)**

| Protocol | ลักษณะ | Port |
|---|---|---|
| SSH (Secure Shell) | remote connection แบบเข้ารหัส (encrypted) ควรใช้แทน Telnet | TCP 22 |
| Telnet | protocol เก่า ส่ง username/password และข้อมูลเป็น plaintext | TCP 23 |
| SCP (Secure Copy) | ส่งไฟล์ระหว่างสองระบบอย่างปลอดภัย ใช้ SSH ในการส่งข้อมูลและ authentication (authenticity + confidentiality) | (ไม่ระบุในไฟล์) |

#### 12.4 Network Hardening: Segmentation (หน้า 33–36)

**VLANs (หน้า 34–35)**
- VLAN ใช้แบ่งเครือข่ายและสร้างพื้นที่ปลอดภัยสำหรับข้อมูลอ่อนไหว (หน้า 34)
- **Devices are grouped**: จัดกลุ่มอุปกรณ์ใน LAN และบน switch; VLAN ≠ LAN — **VLAN อิง logical connections, LAN อิง physical connections**; กำหนด port ของ switch เข้า VLAN ได้; **trunk** port ใช้เชื่อม switch และให้ traffic หลาย VLAN ผ่านได้ (หน้า 34)
- **The network is segmented**: แบ่งตาม function, project, team, application; อุปกรณ์ใน VLAN ทำงานเหมือนเครือข่ายอิสระแม้ใช้ infrastructure ร่วม; แยกกลุ่มที่มีข้อมูลอ่อนไหว (ตัวอย่าง HR) ลดโอกาสข้อมูลรั่ว; trunk ทำให้ผู้ใช้ใน HR VLAN ต่อกับหลาย switch ได้ (หน้า 35)
- **Data is protected**: VLAN จำกัด broadcast traffic; ป้องกัน VLAN ด้วยการ monitor, ใช้ advanced configuration, ลง patch/update (หน้า 35)

**DMZ (Demilitarized Zone) (หน้า 36)** — เครือข่ายเล็กระหว่าง trusted private network กับ Internet; มักวาง **web servers และ mail servers** ใน DMZ เพื่อให้ผู้ใช้เข้าถึงเครือข่ายที่ไม่ trusted ได้โดยไม่กระทบเครือข่ายภายใน (ภาพแสดง Trusted / DMZ / Untrusted (Internet) พร้อม policy: Private-DMZ, DMZ Private, DMZ Public, Private Public)
- สรุปท้ายบทเพิ่ม: เครือข่ายส่วนใหญ่มี **2–4 zones of risk**: trusted private LAN, DMZ, internet, extranet; และองค์กรใช้ **Zero Trust model** ป้องกันเครือข่ายได้ (หน้า 82)

#### 12.5 Hardening Wireless and Mobile Devices (หน้า 37–45)

**Wireless Device Security (หน้า 38–39)**
- **WEP (Wired Equivalent Privacy)** — security protocol แรกของ wireless, ถูกแทนด้วย WPA (หน้า 38)
- **WPA (Wi-Fi Protected Access)** — แก้จุดอ่อน WEP; **WPA-PSK (Pre-Shared Key)** เป็นการตั้งค่าที่พบมากที่สุด; key ของ WPA **256-bit** (WEP ใช้ 64-bit และ 128-bit) (หน้า 38)
- WPA features: **MIC (Message Integrity Checks)** ตรวจว่าข้อมูลระหว่าง AP กับ client ถูกดักแก้ไหม; **TKIP (Temporal Key Integrity Protocol)** จัดการ/ป้องกัน/เปลี่ยน encryption key; **AES** มาแทน TKIP ให้การจัดการ key และเข้ารหัสดีขึ้น (หน้า 38)
- **WPA2** (ออกปี **2006**) — บังคับใช้ AES และแทน TKIP ด้วย **CCMP** (Counter Cipher Mode with Block Chaining Message Authentication Code Protocol) (หน้า 39)
- **WPA3** — เพิ่มฟีเจอร์จาก WPA2 เช่น คง cryptographic algorithm ที่แข็งแรงและปรับปรุง key exchange (หน้า 39)
- **WPS (Wi-Fi Protected Setup)** — ใช้ PIN เชื่อมอุปกรณ์เข้าเครือข่าย แต่ PIN ถูก **brute-force** ได้ → **ไม่ควรใช้ และควรปิด** (หน้า 39)

**Authentication (หน้า 40)** — อุปกรณ์ไร้สายเสี่ยงต่อ theft, hacking, unauthorized remote access, sniffing, man-in-the-middle, การโจมตี performance/availability; วิธีดีที่สุดคือ authentication + encryption; มาตรฐานเดิม 802.11 (ในไฟล์พิมพ์ "801.11") มี 2 แบบ:
- **Open system authentication** — อุปกรณ์ใดก็เชื่อมได้ ใช้เมื่อไม่สนใจความปลอดภัย
- **Shared key authentication** — มีกลไก authenticate และเข้ารหัสระหว่าง client กับ AP/wireless router
- สรุปท้ายบทเพิ่ม: **EAP** = authentication framework ใน wireless ได้แก่ EAP-TLS, PEAP, EAP-TTLS, EAP-FAST; **Mutual authentication** = ทั้งสองฝ่ายพิสูจน์ตัวตนกันก่อนเชื่อมต่อ (หน้า 83)

**Communication Methods (หน้า 41–42)**
- **Wi-Fi และ Bluetooth** — สัญญาณไร้สาย
- **NFC (Near-field communication)** — สื่อสารแบบไม่สัมผัส ใช้สนามแม่เหล็กไฟฟ้า เช่น contactless payment (ถือเครื่องใกล้ terminal)
- **Infrared (IR)** — ระยะสั้น ใช้ IR receiver เช่น ใช้มือถือคุมทีวี
- **USB** — แบบเดียวที่เป็น**สาย (wired)**; ใช้เก็บข้อมูล/เสียง, ทำเป็น modem/fax, ต่อกับ forensic acquisition devices เพื่อเก็บหลักฐาน (หน้า 42)
- สรุปท้ายบท: **GPS** ใช้ดาวเทียมและคอมพิวเตอร์หาตำแหน่งอุปกรณ์ (หน้า 83)

**Mobile Device Protections (หน้า 43–45)**
- ความเสี่ยง: Theft, Loss, Unauthorized access, OS risks, Application risks, Network risks (หน้า 43)
- **Jailbreaking** (Apple) — ลบข้อจำกัดว่ารันได้เฉพาะแอปที่ Apple อนุมัติ; **Rooting** (Android) — ข้าม security architecture ได้สิทธิ์ admin เต็ม; ทั้งคู่เสี่ยงต่อองค์กร มีโซลูชันตรวจจับ → อุปกรณ์ถูกตีเป็น noncompliant ถูกนำออกจากเครือข่ายหรือห้ามใช้แอปองค์กร (หน้า 44)
- **Third-party app stores** เสี่ยงเพราะแอปไม่ผ่านการประเมิน; **Sideloading** = ติดตั้งแอปที่ไม่ได้อนุมัติโดยเลี่ยงการตั้งค่า รุกล้ำน้อยกว่า jailbreak/root แต่ยังเสี่ยง (หน้า 44)
- **Safeguards (หน้า 45)**: Screen locks (password/PIN/pattern), Biometric authentication (fingerprint, face, iris, voice), **Context-aware authentication** (machine learning ตัดสินจากพฤติกรรมปกติ), **Remote wiping** (ลบข้อมูลเมื่อหาย/ถูกขโมย), **Full device encryption**

#### 12.6 Cybersecurity Resilience (หน้า 46–69)

**High Availability (หน้า 47–48)** — ระบบที่ออกแบบให้ downtime น้อยที่สุด อิง **3 หลักการ**:
1. **Eliminating single points of failure** — หาอุปกรณ์/ส่วนประกอบที่ถ้าล้มแล้วทั้งระบบล้ม; วิธี: hot stand-by devices, redundant components, หลาย connection/pathway
2. **Providing for reliable crossover** — redundant power supplies, backup power, backup communications
3. **Detecting failures as they occur** — monitoring อุปกรณ์/ระบบอย่างต่อเนื่อง อาจสั่งเปิด backup อัตโนมัติ

**Single Points of Failure (หน้า 49)** — จุดอ่อนที่ถ้าล้มทั้งระบบล้ม อาจเป็น hardware, process, ข้อมูล หรือ utility สำคัญ; แก้โดยปรับการทำงานไม่ให้พึ่งองค์ประกอบเดียว หรือเพิ่ม redundant components

**N+1 Redundancy (หน้า 50–51)** — ส่วนประกอบ (N) ต้องมี backup อย่างน้อยหนึ่ง (+1); ตัวอย่าง: รถมียาง 4 เส้น (N) + ยางอะไหล่ (+1); ระบบ N+1 มีอุปกรณ์สำรอง**แต่ไม่ใช่ fully redundant**; ในเครือข่ายหมายถึงทนการสูญเสียส่วนประกอบแต่ละชนิดได้หนึ่งตัว; ใน data center = มี server, power supply, switch, router สำรอง standby

**RAID (หน้า 52–53)** — กระจายข้อมูลจาก disk เดียวไปหลาย drive; **ยกเว้น RAID 0** ถ้า disk เดียวเสียกู้ข้อมูลจาก disk อื่นได้; ช่วยเพิ่มความเร็วดึงข้อมูล; เป็นแบบ hardware-based (ต้องมี hardware controller) หรือ software-based (utility ใน OS)
- **Mirroring** — เก็บข้อมูลแล้วทำซ้ำลง drive ที่สอง
- **Striping** — เขียนข้อมูลกระจายหลาย drive ให้ segment ต่อเนื่องอยู่ต่าง drive
- **Parity** (striping with parity) — หลัง striping สร้าง checksum ตรวจ error เก็บไว้ใน drive ที่สาม
- มี RAID แบบอื่นที่ผสมองค์ประกอบเหล่านี้

**Spanning Tree (หน้า 54–55)** — redundancy ป้องกัน single point of failure (สาย/switch เสีย); **STP** ทำให้ redundant links ไม่เกิด loop และมี logical path เดียว; block เส้นทางสำรองเพื่อกัน loop เมื่อสาย/switch เสีย STP คำนวณใหม่และ unblock port
- ขั้นตอนตัวอย่าง (หน้า 55): 1) PC1 ส่ง broadcast 2) trunk S2–S1 เสีย 3) S2 unblock port ของ Trunk2 ให้ traffic ไปทางสำรอง 4) เมื่อ S2–S1 กลับมา STP block link S2–S3 อีกครั้ง

**Router Redundancy (หน้า 56–57)** — default gateway ตัวเดียว = single point of failure → เพิ่ม standby router; redundancy protocol เลือกว่า forwarding หรือ standby router เป็น active; แต่ละตัวมี physical IP และ virtual router IP; end devices ใช้ **virtual IP 192.0.2.100** เป็น default gateway (ภาพ: Forwarding 192.0.2.1, Standby 192.0.2.2); ทั้งสองส่ง periodic messages ด้วย physical IP; ถ้า standby ไม่ได้รับข้อความจาก forwarding จะรับบท forwarding เอง; ความสามารถนี้เรียกว่า **first-hop redundancy**

**Location Redundancy (หน้า 58)** (ไฟล์เขียน "Reputation" น่าจะหมายถึง Replication — อธิบายเพิ่ม)

| แบบ | ลักษณะ |
|---|---|
| Synchronous | sync สองที่แบบ real time, ต้องการ bandwidth สูง, ต้องอยู่ใกล้กันเพื่อลด latency |
| Asynchronous | ไม่ real time แต่ใกล้เคียง, bandwidth น้อยกว่า, อยู่ไกลกันได้ |
| Point-in-Time Replication | อัปเดต backup เป็นช่วงเวลา, ประหยัด bandwidth ที่สุดเพราะไม่ต้องเชื่อมต่อตลอด |

เลือกตามสมดุลระหว่าง cost กับ availability

**Resilient Design (หน้า 59–60)** — Resiliency = วิธี/การตั้งค่าที่ทำให้ระบบทนต่อความล้มเหลว เช่น redundant links + STP (การสลับอาจไม่ทันทีถ้าตั้งค่าไม่ดี); routing protocols ก็ให้ resiliency และ fine-tune ได้จนผู้ใช้ไม่รู้สึก (หน้า 59)
- **Application Resilience** — ความสามารถของแอปที่ยังทำงานได้เมื่อส่วนประกอบมีปัญหา; 3 โซลูชัน: **Fault tolerant hardware** (ทำส่วนสำคัญซ้ำในเครื่องเดียว), **Cluster architecture** (กลุ่ม server ทำงานเหมือนระบบเดียว), **Backup and restore** (หน้า 60)

**System and Data Backups (หน้า 61–62)** — ข้อมูลหายได้จากการขโมย อุปกรณ์เสีย ภัยพิบัติ; backup = เก็บสำเนาไว้ใน backup media (ถ้าถอดได้ให้เก็บในที่ปลอดภัย); เป็นวิธีที่มีประสิทธิภาพที่สุดอย่างหนึ่ง; มักเก็บ off-site ข้อพิจารณา:
- **Frequency** — full backup รายเดือน/สัปดาห์ + partial backup บ่อย ๆ แต่ partial มากทำให้ restore นาน
- **Storage** — ส่งไป off-site ตามรอบรายวัน/สัปดาห์/เดือนตาม policy
- **Security** — ใส่ password ให้ backup
- **Validation** — ตรวจสอบ backup เสมอเพื่อ integrity

**Designing High Availability Systems (หน้า 63–64)**
- Elimination/Reduction of SPOF — SPOF อาจเป็น central router/switch, network service หรือแม้แต่ IT staff ที่เชี่ยวชาญมาก; **High availability clusters** = กลุ่มคอมพิวเตอร์ config เหมือนกันและเข้าถึง shared storage เดียวกัน (หน้า 63)
- **Fault Tolerance** — ระบบทำงานต่อได้แม้ส่วนประกอบเสีย เช่น data mirroring (หน้า 64)
- **System Resiliency** — รักษา availability ของข้อมูลและการประมวลผลแม้ถูกโจมตี ต้องมีระบบสำรองทั้ง power และ processing; มากกว่าแค่ hardened devices (หน้า 64)

**Power (หน้า 65–66)** — กฎ: data center แยกแหล่งไฟจากส่วนอื่นของอาคาร, redundant power sources (2+ feeds จาก 2+ substations), power conditioning, backup power, **UPS** เพื่อ shutdown อย่างนุ่มนวล (หน้า 65)

| กลุ่ม | คำศัพท์ | ความหมาย |
|---|---|---|
| Power Excess | Spike | แรงดันสูงชั่วขณะ |
| | Surge | แรงดันสูงต่อเนื่อง |
| Power Loss | Fault | ไฟดับชั่วขณะ |
| | Blackout | ไฟดับทั้งหมด |
| Power Degradation | Sag/dip | แรงดันต่ำชั่วขณะ |
| | Brownout | แรงดันต่ำต่อเนื่อง |
| | Inrush current | กระแสพุ่งช่วงแรก |
(หน้า 66)

**HVAC (หน้า 67–68)** — ควบคุม temperature, humidity, airflow; ฮาร์ดแวร์มี environmental requirements ใน product specifications/physical planning guides ต้องปฏิบัติตามเพื่อป้องกันระบบล้มและยืดอายุ (หน้า 67); HVAC สมัยใหม่ต่อ internet ให้ contractor/third-party vendor ดูแลจากระยะไกล → ข้อมูลกระจายหลายที่ คนเข้าถึงมาก ยิ่งไม่ปลอดภัย (หน้า 68)

**Managing Threats to Physical Facilities (หน้า 69)**: Access Control + CCTV ทุกทางเข้า, policy สำหรับแขก, building security testing (ทั้ง digital และ physical แบบลับ), badge encryption, disaster recovery planning, business continuity planning, security awareness training, asset tagging system

#### 12.7 Embedded and Specialized Systems (หน้า 70–77)

**Threats to Key Industry Sectors (หน้า 71–72)** — **Stuxnet** พิสูจน์ว่ามัลแวร์ทำลาย/หยุด critical infrastructure ได้; Stuxnet worm เล็งเป้า **SCADA** (Supervisory Control And Data Acquisition) ซึ่งเป็น **ICS** (Industrial Control Systems) ใช้ในการผลิต พลังงาน การสื่อสาร (หน้า 71); อาจกระทบโทรคมนาคม ขนส่ง โรงไฟฟ้า การเงิน; SCADA เดิมไม่ได้ต่อกับ IT/Internet จึงไม่ได้คิดเรื่อง cybersecurity → ป้องกันโดย**แยก SCADA network ออกจาก LAN ขององค์กร** (หน้า 72)

**The Emergence of IoT (หน้า 73)** — IoT = เทคโนโลยีที่ทำให้อุปกรณ์ต่อ Internet ได้ (รถ เครื่องจักร หุ่นยนต์ เครื่องใช้ กุญแจ ฯลฯ); ข้อมูลต้องดูแลมากขึ้น, **ขยาย attack surface**, smart devices ติดมัลแวร์ใช้ทำ **DDoS** ใหญ่ที่สุดในประวัติศาสตร์

**Embedded Systems (หน้า 74–75)** — capture, store, access data ใช้ใน smart TV, HVAC, อุปกรณ์การแพทย์, รถยนต์
- เสี่ยงต่อ **timing attack** (ศึกษาเวลาตอบสนองต่อ input ต่าง ๆ) ซึ่งเป็น **side-channel attack** — อาศัยข้อมูลจาก implementation ไม่ใช่จุดอ่อนของซอฟต์แวร์ แหล่งข้อมูล: timing, power consumption, electromagnetic leaks, sound (หน้า 74)
- การป้องกัน: **SoC (System on Chip)** = Small Form Factor (SFF) hardware module เช่น **Raspberry Pi, Arduino** เป็น single-board computer ที่ใช้ **FPGA** (Field-Programmable Gate Array; ไฟล์พิมพ์ "FGPA") แก้ไขได้หลัง deploy; SoC รวม microcontroller, application/microprocessor, peripherals (GPU, Wi-Fi module, coprocessor); หลายตัว authentication อ่อนและ patch ไม่ได้ ต้องมี implied trust เพราะไม่มีโปรแกรมตรวจ security controls (หน้า 75)

**IoT (หน้า 76)** — เซกเตอร์ IT ที่โตเร็วที่สุด ใช้ automate, monitor สภาพแวดล้อม, แจ้งเตือน; ส่วนใหญ่เชื่อมแบบไร้สาย เช่น กล้อง door locks proximity sensors ไฟ; ผู้ผลิตใช้แจ้งว่าต้องเปลี่ยนชิ้นส่วน/ของใกล้หมด

**Securing IoT Devices (หน้า 77)** — ใช้ IoT scanner เช่น **Shodan** ตรวจว่าอุปกรณ์ home automation มีช่องโหว่ไหม; สื่อสารแบบ short/medium/long-range เช่น cellular (4G, 5G), radio, **Zigbee** (ชุด protocol ไร้สายสำหรับ **WPAN**); วิธีป้องกัน: secure wireless network, รู้ว่าอุปกรณ์ใดสื่อสารในเครือข่าย, รู้ว่าแต่ละตัวทำอะไร, ติด security software, secure สมาร์ทโฟน/แอปที่คุม IoT

#### 12.8 Summary (หน้า 78–83) — ทวนเนื้อหา และมีข้อมูลเพิ่มที่ไม่อยู่ในสไลด์หลัก: CER (หน้า 79), 2–4 zones of risk และ Zero Trust (หน้า 82), EAP / Mutual authentication / GPS (หน้า 83)

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Bollards | เสาเตี้ยกันรถพุ่งชน | Short posts used to stop vehicle intrusions |
| Top guard | ลวดหนาม/ลวดหีบเพลงบนรั้ว สำหรับพื้นที่ความปลอดภัยสูง | Barbed or concertina wire atop fence |
| Biometrics | ลักษณะสรีระ/พฤติกรรมใช้ยืนยันตัวตน | Physiological or behavioral characteristics of an individual |
| Type I error (False Rejection) | ปฏิเสธผู้มีสิทธิ์ | Rejecting an authorized user |
| Type II error (False Acceptance) | ยอมรับผู้ไม่มีสิทธิ์ สำคัญที่สุด | Accepting an unauthorized user |
| Acceptance rate | % ที่ระบบยอมรับผู้แอบอ้าง | Rate of Type II errors per total grants |
| Crossover Error Rate (CER) | ค่าบอกความแม่นยำโดยรวมของ biometric | Overall accuracy metric of biometric system |
| RFID asset tag | ป้าย RFID ติดตาม asset ไม่ต้องมองเห็น | Radio tag to track assets, no line-of-sight |
| Sandbox | สภาพแวดล้อมแยกให้นักพัฒนาไม่เขียนทับโค้ด | Isolated development environment |
| Staging environment | สภาพแวดล้อมจำลอง production | Environment matching production for testing |
| Provisioning / Deprovisioning | สร้าง-อัปเดต / ถอดซอฟต์แวร์ | Creation/updating vs removal of software |
| Normalization | แปลง input เป็นรูปแบบง่ายสุด ช่วย integrity | Convert input to simplest known form |
| Stored procedure | ชุด SQL precompiled ใน DB | Group of precompiled SQL statements |
| Obfuscation | ซ่อนข้อมูลด้วยข้อมูลสุ่ม | Hide data with random characters |
| Camouflage | แทนข้อมูลจริงด้วยข้อมูลสมมุติสมจริง | Replace sensitive data with realistic fictional data |
| Code reuse | นำโค้ดเดิมมาใช้ | Using existing software to build new software |
| SDK | ชุดเครื่องมือ/คลังโค้ดพัฒนา | Software development kit |
| Input validation | ควบคุม data input | Controlling data input to keep DB integrity |
| Validation rule | กฎตรวจข้อมูล (Size, Format, Consistency, Range, Check digit) | Check data within designer's parameters |
| Check digit | หลักตรวจสอบสำหรับจับ error | Extra calculated digit for error detection |
| Integrity check | ตรวจว่าข้อมูลไม่ถูกเปลี่ยน | Hash snapshot to verify data unchanged |
| Checksum | ผลรวมค่าข้อมูลเพื่อตรวจ integrity | Example of hash function summing values |
| Hash function (MD5, SHA-1, SHA-256, SHA-512) | ฟังก์ชันสร้างค่า hash | Algorithm comparing data to hashed value |
| Version control | กันสองคนแก้ object เดียวพร้อมกัน | Prevents simultaneous updates |
| Authorization | กำหนดสิทธิ์ตาม need-to-know | Who has access to resources |
| Code signing | ลงนามดิจิทัลยืนยันซอฟต์แวร์แท้ | Digitally signing executables |
| Secure cookies | cookie ที่ส่งผ่าน HTTPS | Cookies protected via HTTPS |
| Port scanner | ตรวจ port ที่เปิด | Sends message to each port to detect open ports |
| DHCP | แจก IP อัตโนมัติ | Assigns IP and config to devices |
| DHCP snooping | กัน rogue DHCP server | Validates messages from untrusted sources |
| DNS | แปลงชื่อโดเมนเป็น IP | Translates URL to IP address |
| DNSSEC | ส่วนขยาย DNS ใช้ digital signature | DNS Security Extensions |
| Zone transfer | การโอนข้อมูล zone DNS (ควรจำกัด) | DNS zone replication (restrict) |
| ICMP | ส่ง error message, ใช้โดย ping | Internet Control Messaging Protocol |
| Covert channel | ช่องทางลับ (ICMP ถูกใช้ได้) | Hidden communication channel |
| RIP | routing protocol สูงสุด 15 hops | Routing Information Protocol |
| NTP | sync เวลา | Network Time Protocol |
| SSH | remote เข้ารหัส TCP 22 | Secure Shell |
| Telnet | remote plaintext TCP 23 | Older unsecure remote protocol |
| SCP | copy ไฟล์ผ่าน SSH | Secure Copy |
| VLAN | LAN เสมือนแบบ logical | Virtual LAN based on logical connections |
| Trunk | port เชื่อม switch ส่งหลาย VLAN | Port carrying multiple VLAN traffic |
| DMZ | เครือข่ายกลางระหว่างภายในกับ Internet | Small network between trusted network and Internet |
| Zero Trust | โมเดลป้องกันเครือข่าย (กล่าวในสรุป) | Network protection model |
| WEP | protocol ไร้สายแรก key 64/128-bit | Wired Equivalent Privacy |
| WPA / WPA-PSK | แทน WEP, key 256-bit | Wi-Fi Protected Access / Pre-Shared Key |
| MIC | ตรวจข้อมูลถูกแก้ไขระหว่างทาง | Message Integrity Check |
| TKIP | จัดการ/เปลี่ยน key ใน WPA | Temporal Key Integrity Protocol |
| AES | อัลกอริทึมเข้ารหัสแทน TKIP | Advanced Encryption Standard |
| WPA2 / CCMP | ปี 2006 บังคับ AES ใช้ CCMP | Counter Cipher Mode with Block Chaining MAC Protocol |
| WPA3 | ปรับปรุง key exchange | Wi-Fi Protected Access III |
| WPS | ตั้งค่าด้วย PIN ถูก brute-force ควรปิด | Wi-Fi Protected Setup |
| Open system authentication | ใครก็ต่อได้ | Any device can connect |
| Shared key authentication | ยืนยันตัวตน+เข้ารหัสกับ AP | Authenticate and encrypt client–AP |
| EAP (EAP-TLS, PEAP, EAP-TTLS, EAP-FAST) | framework ยืนยันตัวตนไร้สาย | Wireless authentication framework |
| Mutual authentication | ยืนยันตัวตนสองทาง | Both entities authenticate each other |
| NFC | สื่อสารไร้สัมผัส | Near-field communication |
| Infrared (IR) | สื่อสารระยะสั้นด้วยอินฟราเรด | Short-range IR communication |
| Jailbreaking | ปลดล็อก iOS ให้รันแอปไม่อนุมัติ | Remove Apple-authorized-only restriction |
| Rooting | ได้สิทธิ์ admin บน Android | Bypass Android security for full admin |
| Sideloading | ติดตั้งแอปไม่อนุมัติ | Installing unapproved apps |
| Context-aware authentication | ยืนยันตัวตนด้วย ML ตามพฤติกรรม | ML-based access from normal behavior |
| Remote wiping | ลบข้อมูลระยะไกล | Delete data on lost/stolen device |
| High availability | ระบบ downtime น้อยที่สุด | Systems designed to avoid downtime |
| Single point of failure (SPOF) | จุดที่ล้มแล้วทั้งระบบล้ม | Part whose failure fails entire system |
| Reliable crossover | สลับไปสำรองได้อย่างน่าเชื่อถือ | Switch to backup reliably |
| N+1 redundancy | มีสำรองอย่างน้อย 1 ต่อส่วนประกอบ | At least one backup per component |
| RAID | กระจายข้อมูลหลาย disk | Spread data among several drives |
| Mirroring / Striping / Parity | ทำซ้ำ / กระจาย / checksum ใน drive ที่สาม | RAID storage methods |
| STP | กัน loop ใน redundant links | Spanning Tree Protocol |
| First-hop redundancy | กู้คืนเมื่อ default gateway ล้ม | Recover from default gateway failure |
| Virtual router IP | IP เสมือนที่ใช้เป็น gateway | Shared gateway IP (192.0.2.100 in example) |
| Synchronous / Asynchronous / Point-in-Time replication | การทำสำเนาข้ามสถานที่ | Location redundancy methods |
| Resiliency | ความทนต่อความล้มเหลว | Tolerance of failure |
| Application resilience | แอปยังทำงานเมื่อส่วนประกอบมีปัญหา | App keeps functioning despite problems |
| Fault tolerance | ทำงานต่อได้แม้ส่วนประกอบเสีย | Continue operating despite component failure |
| Cluster architecture / HA cluster | กลุ่ม server ทำงานเป็นระบบเดียว | Group of servers acting as single system |
| UPS | แหล่งจ่ายไฟสำรอง | Uninterruptible power supply |
| Spike / Surge | แรงดันสูงชั่วขณะ / ต่อเนื่อง | Momentary / prolonged high voltage |
| Fault / Blackout | ไฟดับชั่วขณะ / ทั้งหมด | Momentary / complete power loss |
| Sag(dip) / Brownout | แรงดันต่ำชั่วขณะ / ต่อเนื่อง | Momentary / prolonged low voltage |
| Inrush current | กระแสพุ่งช่วงแรก | Initial surge of power |
| HVAC | ระบบทำความร้อน ระบายอากาศ ปรับอากาศ | Heating, Ventilation and Air Conditioning |
| SCADA / ICS | ระบบควบคุมอุตสาหกรรม | Supervisory Control And Data Acquisition / Industrial Control Systems |
| Stuxnet | worm โจมตี SCADA | Worm targeting SCADA systems |
| IoT | อุปกรณ์เชื่อม Internet | Internet of Things |
| Embedded system | ระบบฝังตัว | Systems capturing/storing data in devices |
| Timing attack / Side-channel attack | โจมตีจากเวลาตอบสนอง / จากข้อมูล implementation | Attack using implementation info |
| SoC / SFF | ชิปรวมระบบ / ฮาร์ดแวร์ขนาดเล็ก | System on Chip / Small Form Factor |
| FPGA | วงจรที่โปรแกรมใหม่ได้หลังติดตั้ง | Field-Programmable Gate Array |
| Zigbee / WPAN | protocol ไร้สายสำหรับเครือข่ายส่วนบุคคล | Protocols for Wireless Personal Area Networks |

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Port scanner | ตรวจหา port ที่เปิดและ service ไม่ปลอดภัย | ส่งข้อความไปแต่ละ port แล้วรอคำตอบ (หน้า 26) — ไม่ระบุชื่อโปรแกรม |
| ping | ทดสอบ reachability ของ host ด้วย ICMP | ส่ง ICMP แล้วรอ reply (หน้า 29) |
| SSH / SCP | remote management แบบเข้ารหัส / copy ไฟล์ปลอดภัย | SSH TCP 22, SCP ใช้ SSH (หน้า 32) |
| Shodan | IoT scanner ตรวจอุปกรณ์ home automation ว่ามีช่องโหว่ | (หน้า 77) |
| Version control software | ติดตาม/จัดการการเปลี่ยนแปลงโค้ด | (หน้า 13, 21) |
| Self-service portal | ทำ provisioning/deprovisioning อัตโนมัติ | (หน้า 14) |
| Raspberry Pi, Arduino | ตัวอย่าง SoC/SFF | (หน้า 75) |

### จุดที่น่าจะออกสอบ
- ความสูงรั้ว 1 m / 2 m / 2.5 m และผลของแต่ละระดับ; top guard (หน้า 5)
- Type I (False Rejection) vs Type II (False Acceptance) — Type II สำคัญที่สุด; Accuracy เป็นปัจจัยสำคัญที่สุด; CER (หน้า 7–8, 79)
- ข้อดี RFID: ไม่ต้อง line-of-sight, อ่านหลาย tag พร้อมกัน (หน้า 11)
- ลำดับ Developing/testing → Staging/production → Provisioning/deprovisioning (หน้า 13–14)
- Secure coding techniques: Normalization, Stored procedure, Obfuscation vs Camouflage, Code reuse, SDK (หน้า 15–16)
- 5 เกณฑ์ Validation rule (หน้า 18); checksum ทำงานอย่างไร; hash functions MD5/SHA-1/SHA-256/SHA-512 (หน้า 20)
- Code signing และ secure cookies กับ HTTPS (หน้า 22)
- ตารางภัย–มาตรการใน application domain (หน้า 23–24)
- DHCP snooping, DNSSEC, ICMP ถูกใช้ทำ recon/DoS/covert channel, RIP สูงสุด 15 hops, NTP Authentication (หน้า 27–31)
- **SSH = TCP 22, Telnet = TCP 23 (plaintext)**, SCP ใช้ SSH (หน้า 32)
- VLAN = logical, LAN = physical; trunk; DMZ เก็บ web/mail server; 2–4 zones of risk (หน้า 34–36, 82)
- วิวัฒนาการ WEP → WPA (TKIP, MIC, 256-bit) → WPA2 (2006, AES, CCMP) → WPA3; WPS ควรปิดเพราะ brute-force PIN (หน้า 38–39)
- Open system vs Shared key authentication; EAP variants; mutual authentication (หน้า 40, 83)
- USB เป็นวิธีเดียวที่ใช้สาย; NFC, IR (หน้า 41–42)
- Jailbreaking (Apple) vs Rooting (Android) vs Sideloading; safeguards 5 อย่าง (หน้า 44–45)
- 3 หลักการ High Availability (หน้า 47–48); N+1 ไม่ใช่ fully redundant (หน้า 50)
- RAID: Mirroring/Striping/Parity, RAID 0 ไม่มีการกู้คืน (หน้า 52–53)
- STP กัน loop; Router redundancy / first-hop redundancy / virtual IP (หน้า 54–57)
- Synchronous vs Asynchronous vs Point-in-time replication (หน้า 58)
- Application resilience 3 โซลูชัน; backup considerations 4 ข้อ (หน้า 60, 62)
- ศัพท์ไฟฟ้า Spike/Surge/Fault/Blackout/Sag/Brownout/Inrush (หน้า 66)
- Stuxnet → SCADA, แยก SCADA network จาก LAN (หน้า 71–72); timing attack = side-channel (หน้า 74); SoC/FPGA (หน้า 75); Shodan, Zigbee (หน้า 77)

---

## Cybersecurity Essentials 3.0-Module17 — Module 17: Cloud Security

### ภาพรวม
Module นี้ว่าด้วยการกำหนดความต้องการด้าน cloud security ตามสถานการณ์ที่กำหนด (หน้า 2) เริ่มจาก virtualization (hypervisor Type 1/2, VM, container, VDI) และ cloud computing (SaaS/PaaS/IaaS, private/public/hybrid/community, fog/edge) ภัยคุกคามต่อ cloud, 14 domains ของ CSA Security Guidance, ความปลอดภัยของ infrastructure (shared responsibility model, layered security, microsegmentation), application security, data security (states of data, cryptography, hashing) และการป้องกัน VM รวมถึง VM sprawl

### เนื้อหาละเอียด

**Module Objectives (หน้า 2)** — หัวข้อ: Virtualization and Cloud Computing (จัดการภัยต่อ private/public cloud), The Domains of Cloud Security, Cloud Infrastructure Security, Cloud Application Security, Cloud Data Security, Protecting VMs

#### 17.1 Virtualization and Cloud Computing (หน้า 3–16)

**The Virtual Environment (หน้า 4)** — virtualization ลดจำนวนเครื่องจริง (server/workstation); **Hypervisor** = ซอฟต์แวร์หรือฮาร์ดแวร์ที่ให้รันหลาย OS อิสระบนเครื่องจริงเครื่องเดียว เป็นองค์ประกอบหลักของ virtualization มี 2 วิธี:
- **Hardware virtualization (Type 1 hypervisor)** — guest OS รันบน hardware platform โดยตรง ภายใต้การควบคุมของ host system
- **Hosted virtualization (Type II hypervisor)** — แอปบน host machine ใช้สร้าง VM ที่เป็นซอฟต์แวร์ล้วน ไม่มีส่วน hardware

**Virtual Machine (หน้า 5)** — VM ใช้ OS จึงต้อง patch; VM ใช้ hardware ร่วมกันและรันด้วยสิทธิ์สูงมาก; ผู้โจมตีที่เจาะ VM ได้ **อาจเจาะ host machine ได้**

**Containers (หน้า 6)** — ต่างจาก VM: container มีแค่แอปและ dependencies ใช้ engine จำลอง OS; **Docker** = แพลตฟอร์มเปิดใช้ OS-level virtualization ส่งซอฟต์แวร์เป็น package (container) ย้ายไปที่ไหนก็รันได้; **Kubernetes** ใช้จัดการ container; ถ้าผู้ใช้/แอปมี elevated privileges ใน container OS ด้านล่างอาจถูกเจาะได้

**VDI (Virtual Desktop Infrastructure) (หน้า 7)** — เก็บ desktop ของผู้ใช้ไว้บน server ผ่าน thin client/virtual desktops สร้าง ลบ copy archive ดาวน์โหลด config ได้ง่าย; ต้องการ high availability และ storage capacity

**Cloud-Based Technology (หน้า 8–9)** — เข้าถึง computing, storage, software, servers ผ่าน Internet ย้ายส่วนเทคโนโลยีไปที่ cloud provider; รวมเรียก **XaaS ("anything as a service")**:
- **SaaS** — ผู้ใช้เข้าถึงแอปและ database; provider ดูแล infrastructure ผู้ใช้เก็บข้อมูลบน server ของ provider
- **PaaS** — เข้าถึง development tools และ services แบบ subscription
- **IaaS** — ทรัพยากร computing แบบ virtualized ผ่าน Internet; provider host hardware, software, servers, storage ผู้ใช้จ่าย subscription
- ภาพหน้า 9 (stack): On-Premise ผู้ใช้ดูแลทุกชั้น (Application, Data, Runtime, Middleware, OS, Virtualization, Servers, Storage, Networking); IaaS ผู้ใช้ดูแล Application–OS, provider ดูแล Virtualization–Networking; PaaS ผู้ใช้ดูแลแค่ Application และ Data; SaaS provider ดูแลทั้งหมด (ภาพมีโน้ตลายมือ เช่น SaaS "Office 365")

**Cloud Computing deployment (หน้า 10–11)**

| ประเภท | ลักษณะ |
|---|---|
| Private Cloud | (internal/corporate/enterprise cloud) host บน private platform, ควบคุมข้อมูลได้มากกว่า แต่แพงกว่า (infrastructure, maintenance, administration) |
| Public Cloud | provider host ที่ offsite, จ่ายรายเดือน/ปี, ถูกกว่าแต่ควบคุมข้อมูลได้น้อยกว่า |
| Hybrid Cloud | ผสม private+public — ควบคุมข้อมูลองค์กรได้ แต่ข้อมูลยัง host บน public cloud |
| Community Cloud | หลายองค์กรใช้ platform เดียวกัน มุ่งตามความต้องการของอุตสาหกรรม เช่น healthcare, energy |

**Fog and Edge Computing (หน้า 12–13)** — เกิดจาก IoT ที่เพิ่มขึ้นมาก
- **Fog computing** — กระจายการประมวลผลระหว่างอุปกรณ์กับ cloud data center สำคัญเมื่อ milliseconds มีผล (รถไร้คนขับ, สายการบิน, การผลิต); ข้อมูลประมวลผลใน **IoT gateway หรือ fog node** ภายใน LAN
- **Edge computing** — ประมวลผลบนอุปกรณ์/sensor เองโดยไม่ส่งไป data center
- ภาพหน้า 13 (Industrial IoT Data Processing Layer Stack): Cloud layer (Big data processing, business logic, data warehousing) → Fog layer (local network, data analysis & reduction, control response, virtualization/standardization) → Edge layer (large volume real-time processing, industrial PCs, embedded systems, gateways, micro data storage) ; ยิ่งใกล้ edge ยิ่งเร็ว ยิ่งใกล้ cloud ยิ่งช้า

**Top Threats to Cloud Computing (หน้า 14–16)** — ถ้าผู้โจมตียึดทรัพยากร cloud ได้ อาจ: ใช้โจมตีเป้าหมายอื่น, host มัลแวร์บน provider ที่น่าเชื่อถือให้ดูถูกต้อง, ใช้ทำ DDoS, host ของเถื่อน, ส่ง spam, phishing (หน้า 14)

| Threat | คำอธิบาย |
|---|---|
| Data breaches | ข้อมูลอ่อนไหวถูกเข้าถึงโดยผู้ไม่มีสิทธิ์ |
| Cloud misconfiguration | ตั้งค่าทรัพยากร cloud ผิด ทำให้ถูกโจมตีได้ |
| Poor cloud security architecture strategy | private cloud องค์กรรับผิดชอบเอง; public/hybrid/community เป็น shared responsibility — ถ้าไม่เข้าใจ/ทำไม่ถูกเกิดช่องโหว่ |
| Compromised account credentials | บัญชี/สิทธิ์ถูก hijack; ใน public cloud **service account** มีสิทธิ์สูงสุด ถ้าถูกยึดจะคุมทรัพยากรทั้งหมดได้ |
| Insider threat | พนักงาน ผู้รับเหมา พาร์ทเนอร์ ทำให้ service เสียหายทั้งตั้งใจและไม่ตั้งใจ |
| Insecure software UI or API | UI/API เป็นจุดที่เปิดสู่ internet มากที่สุดจึงเป็นเป้า |
| Limited cloud usage visibility | ลูกค้ามองไม่เห็น service ทั้งหมด แยกไฟล์ปลอดภัย/อันตรายยาก |
(หน้า 15–16)

#### 17.2 The Domains of Cloud Security (หน้า 17–21)
- แหล่งอ้างอิงสำคัญ: **Security Guidance for Critical Areas of Focus in Cloud Computing v4** โดย **Cloud Security Alliance (CSA)** (ลิงก์ในไฟล์ชี้ไป security-guidance-v5) ครอบคลุม **14 domains** (หน้า 18)

| # | Domain | คำอธิบาย |
|---|---|---|
| 1 | Cloud Computing Concepts and Architectures | นิยามศัพท์และกรอบ logical/architectural ของเอกสาร |
| 2 | Governance and Enterprise Risk Management | 4 ด้านที่ได้รับผลกระทบ: Governance, Enterprise Risk Management, Information Risk Management, Information Security |
| 3 | Legal Issues, Contracts, and Electronic Discovery | ประเด็นกฎหมาย การย้ายข้อมูลขึ้น cloud, สัญญากับ provider, e-discovery ในคดีความ |
| 4 | Compliance and Audit Management | ความท้าทายในการส่งมอบ วัด และสื่อสาร compliance เมื่อย้ายจาก data center สู่ cloud |
| 5 | Information Governance | การใช้ข้อมูลต้องสอดคล้อง policy, standards, strategy (regulatory, contractual, business) |
| 6 | Management Plane and Business Continuity | secure management plane (protocol/ทรัพยากรที่ใช้จัดการ cloud) + BC/DR ของ provider และ client |
| 7 | Security as a Service | บริการ security ที่ส่งจาก cloud ซึ่งพัฒนาต่อเนื่อง |
| 8 | Infrastructure Security | ด้าน infrastructure security เฉพาะ cloud และพื้นฐานการทำงานอย่างปลอดภัย |
| 9 | Virtualization and Containers | secure เทคโนโลยี virtualization และ virtual assets |
| 10 | Incident Response | Incident Response Lifecycle และข้อพิจารณาใน cloud |
| 11 | Application Security | สร้าง/deploy แอปอย่างปลอดภัยใน cloud โดยเฉพาะ PaaS และ IaaS |
| 12 | Data Security and Encryption | ควร risk-based (ไม่ secure ทุกอย่างเท่ากัน); encryption สำคัญที่สุดอย่างหนึ่ง |
| 13 | Identity, Entitlement, and Access Management (IAM) | cloud identity ต่างจาก identity management แบบเดิม |
| 14 | Related Technologies | เทคโนโลยีที่พึ่ง cloud เกือบทั้งหมด และที่มักพบใน cloud |
(หน้า 19–21) (หมายเหตุ: ข้อความในไฟล์ text เรียงคอลัมน์สลับกัน เรียงตามลำดับชื่อ domain ในสไลด์และจับคู่คำอธิบายตามลำดับ/ความหมาย — อธิบายเพิ่ม)

#### 17.3 Cloud Infrastructure Security (หน้า 22–30)

**Infrastructure Security (หน้า 23–24)**
- Cloud infrastructure = รากฐานที่ทรัพยากร virtualized (computing, networking, storage) สร้างขึ้น; **2 layers**: (1) physical และ logical compute (CPU, memory), networks, storage ที่รวมเป็น cloud (2) virtual infrastructure ที่ cloud user จัดการ (compute/network/storage จาก resource pools) (หน้า 23)
- มาตรการแบบเดิม (ควบคุม physical path, ใส่ security appliance) ใช้ไม่ได้; ใช้ virtual appliances และ software agents แต่อาจเกิด bottleneck หรือ processor overloading ต้องประเมินก่อนใช้ (หน้า 24)
- **SDN (Software-defined networks)**: แยกเครือข่าย (isolation) ง่ายโดยไม่ติดข้อจำกัด hardware; **SDN firewalls (security groups)** ใช้เกณฑ์ยืดหยุ่นกว่า hardware firewall (หน้า 24)
- ภาพหน้า 25 "Each cloud requires a different approach to secure": เทียบ AWS (EC2, Auto Scaling, AWS Firewall, WAF, Firewall Manager, CloudTrail, CloudWatch, Transit Gateway, VPC, Elastic Load Balancing), Azure (Virtual Machine, Auto Scaling, Azure Firewall, Firewall Manager, Network Watcher, VNet, Load Balancer), Google Cloud (Compute Instance, Cloud Armor, GCP Firewall, DLP, Load Balancer, VPC) แบ่งตาม Compute / Security Service / Management / Platform

**Cloud Security Responsibilities (หน้า 26–27)** — มี cloud client และ **CSP (Cloud Service Provider)** → ใช้ **shared responsibility model**; CSP รับผิดชอบบริการ cloud ที่ให้ ส่วนที่เหลือเป็นของ client แตกต่างตามรูปแบบ

| Security Responsibility | On-premise | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Data | Client | Client | Client | Client |
| Endpoints | Client | Client | Client | Shared |
| Identity Management | Client | Client | Shared | Shared |
| Application | Client | Client | Shared | CSP |
| Network Control | Client | Client | Shared | CSP |
| Operating System | Client | Client | CSP | CSP |
| Physical Infrastructure | Client | CSP | CSP | CSP |
(หน้า 27 — ตรวจจากภาพสไลด์ เพราะ text ที่ดึงมาเลื่อนแถว)

**Other Cloud Infrastructure Security Considerations (หน้า 28–30)**
- **Company Security Policies** (หน้า 28) — un-sanctioned apps อาจเพิ่ม productivity แต่ unmonitored apps สร้าง security gaps/blind spots; แก้ด้วย security policy ชัดเจน + ให้ความรู้ผู้ใช้
- **Layered Security** (หน้า 29) — cloud มี **4 layers: hardware, infrastructure, platform, application** ใช้ defense-in-depth ได้ทุกชั้น ตัวเลือก:
  - Built-in security ระดับ platform เช่น DDoS service ที่ client ไม่ต้องตั้งค่า
  - **Virtual private cloud** — private subnets แยกจาก internet แบบ logical
  - Virtual firewalls (deny/allow rules, host-level security groups) แทน physical firewall
  - **Flow logs** — monitor traffic ที่ผ่านแต่ละ network interface
  - **VPN** — remote user access และ site-to-site (multi-cloud หรือ cloud กับ on-premises)
  - **IAM** — จัดการ credential, authentication, authorization; สำคัญมากในการป้องกันการใช้ทรัพยากรผิด
- **Microsegmentation** (หน้า 30) — หรือ **hypersegregation** ใช้ virtual network topology รันเครือข่ายเล็ก ๆ แยกกันหลายวงโดยไม่เพิ่มค่า hardware; นิยามด้วยซอฟต์แวร์ทั้งหมด ไม่มีปัญหา addressing แบบเดิม; ควบคุม traffic และ workflow ได้ละเอียด (granular)

#### 17.4 Cloud Application Security (หน้า 31–41)
เนื้อหาเหมือน Module 12 หัวข้อ 12.2 (หน้า 13–22):
- **Application Development** (หน้า 32–33): Developing and testing (dev environment, version control, sandbox, QA — แก้ defect ในขั้นนี้ง่ายกว่ามาก), Provisioning and deprovisioning (self-service portal), Staging and production
- **Securing Coding Techniques** (หน้า 34–35): Normalization, Stored Procedure, Obfuscation and camouflage (ป้องกัน reverse engineering), Code reuse, SDKs/third-party libraries
- **Input Validation** (หน้า 36): ตัวอย่าง automated input attack กับ newsletter (แก้ URL ในอีเมลยืนยัน, ท่วม database ด้วยสมาชิกปลอม)
- **Validation Rules** (หน้า 37): Size, Format, Consistency, Range, Check digit
- **Integrity Checks** (หน้า 38–40): hash function snapshot, checksum (รวมค่าแล้วเทียบฝั่งรับ), Hash functions MD5/SHA-1/SHA-256/SHA-512, Version control, Backups, Authorization (need-to-know)
- **Other Application Security Practices** (หน้า 41): Code signing, Secure cookies (ใช้ HTTPS)

#### 17.5 Cloud Data Security (หน้า 42–47)

**States of Data (หน้า 43–44)** — controls ที่สำคัญที่สุดคือ **encryption และ hashing**; ข้อมูลลูกค้าต้องป้องกันใน 3 สถานะ:
- **Data at rest** — อยู่ใน storage ไม่มีใคร/process เข้าถึง แก้ไข; เก็บบน local (hard disk) หรือ centralized (server องค์กร) หรือบน cloud เข้าถึงผ่าน internet (มักต้อง subscription); ข้อมูลที่ไม่ in transit และไม่ in process ถือเป็น at rest (หน้า 43)
- **Data in transit** — กำลังส่ง อาจภายใน server (bus lines บน motherboard), ระหว่างอุปกรณ์ในเครือข่ายเดียว, หรือข้ามเครือข่าย/internet; การใช้ cryptography และ hashing ป้องกันสำคัญมากสำหรับ cloud (หน้า 44)
- **Data in process** — ระหว่าง input, modification, computation, output (หน้า 44)

**Cryptography (หน้า 45–46)**
- Cryptography = ศาสตร์ของการสร้างและถอดรหัสลับ; ผู้รับที่ถูกต้องเท่านั้นอ่านได้ถ้ารู้ secret (หน้า 45)
- **Encryption** = การ scramble ข้อมูล; **plaintext** (อ่านได้) → **ciphertext** (อ่านไม่ได้); **Decryption** ย้อนกลับ; ต้องใช้ **key** ผู้มี key ถอดได้ (หน้า 45)
- **Symmetric encryption** — ใช้ pre-shared key เดียวกันเข้า/ถอดรหัส (หรือ **private key encryption**); **AES**: block size คงที่ **128 bits**, key size **128, 192, หรือ 256 bits**; รัฐบาลสหรัฐใช้ปกป้องข้อมูลลับ (หน้า 46)
- **Asymmetric encryption** — key เข้ารหัสต่างจาก key ถอดรหัส; ได้แก่ **RSA (Rivest-Shamir-Adleman), Diffie-Hellman, ElGamal (ไฟล์พิมพ์ "EIGamal"), ECC (Elliptic curve cryptography)** (หน้า 46)

**Hashing (หน้า 47)** — ทำให้ data integrity โดยรับ binary data (message) แล้วสร้างค่าความยาวคงที่ = **hash value (message digest)**; เป็น **one-way function**; ใช้ยืนยัน authentication ได้โดยแทน plaintext password หรือ encryption key ด้วย hash
- คุณสมบัติ cryptographic hash function: input ยาวเท่าไรก็ได้, output ยาวคงที่, one-way ย้อนกลับไม่ได้, input ต่างกันแทบไม่เคยได้ hash เดียวกัน

#### 17.6 Protecting VMs (หน้า 48–51)

**Protecting Virtual Machines (หน้า 49–50)** — VM ต้อง patch, update, antimalware เหมือนเครื่องจริง; cloud มีตัวเลือกเพิ่ม:
1. **Plan subnet placement** — เลือก subnet ให้เข้าถึงภายนอกเท่าที่จำเป็น
2. **Disable unneeded ports and services**
3. **Enforce account management and policies** — ปิด default user accounts, ใช้ password complexity และ least privilege
4. **Install antivirus/antimalware และอัปเดต** — ผ่าน VM OS หรือ service ของ cloud
5. **Install host-based/software firewall และ IDP/IPS** (IDP = Intrusion Detection Prevention) — ผ่าน VM OS หรือ service ของ cloud

**VM Sprawl Attacks (หน้า 51)** — สร้าง VM ใน cloud ง่าย → **VM Sprawl** = มี VM จำนวนมากที่ไม่ได้จัดการอย่างเหมาะสม; ถ้าไม่ monitor/maintain จะล้าสมัยและถูกโจมตีได้; ยังสิ้นเปลือง cloud services (VM instances, storage, unassigned public IP addresses); แก้ด้วย policy **log และ audit** การใช้ทรัพยากร, monitor VM ที่รันอยู่; กล่องภาษาไทยในสไลด์: VM Sprawl คือสถานการณ์ที่จำนวน VM ในสภาพแวดล้อมเพิ่มขึ้นจนยากต่อการจัดการและรักษาความปลอดภัย

#### 17.7 Summary (หน้า 52–54) — ทวนเนื้อหา: hypervisor 2 แบบ, SaaS/PaaS/IaaS, 4 deployment, cloud threats, การป้องกัน VM (สรุปเขียนเป็น IDS/IPS), VM sprawl, 2 layers ของ infrastructure, 4 layers ของ cloud resources, microsegmentation, Application Development domain สำหรับ PaaS/IaaS, validation rules, integrity checks, States of Data domain (encryption + hashing)

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Virtualization | การจำลองระบบ ลดเครื่องจริง | Running virtual systems on fewer physical machines |
| Hypervisor | ซอฟต์แวร์/ฮาร์ดแวร์ให้รันหลาย OS บนเครื่องเดียว | Program allowing multiple independent OSs on one system |
| Type 1 hypervisor | Hardware virtualization รันบน hardware โดยตรง | Guest OS runs directly on hardware |
| Type 2 hypervisor | Hosted virtualization แอปบน host สร้าง VM | Application on host creates software VMs |
| Virtual Machine (VM) | เครื่องเสมือน ต้อง patch, เจาะแล้วอาจลามถึง host | Software computer sharing hardware |
| Container | แอป+dependencies ใช้ engine จำลอง OS | App and dependencies only |
| Docker | แพลตฟอร์ม container แบบ OS-level virtualization | Open platform delivering software in containers |
| Kubernetes | ซอฟต์แวร์จัดการ container | Container management software |
| VDI | desktop เสมือนเก็บบน server | Virtual Desktop Infrastructure |
| Thin client | เครื่องลูกข่ายใช้ desktop จาก server | Client using remotely stored desktop |
| XaaS | Anything as a Service | Collective name for cloud service models |
| SaaS | ใช้แอปจาก provider | Software as a Service |
| PaaS | ใช้เครื่องมือพัฒนาจาก provider | Platform as a Service |
| IaaS | ใช้ทรัพยากร computing เสมือน | Infrastructure as a Service |
| Private cloud | cloud ภายในองค์กร | Cloud hosted on private platform |
| Public cloud | cloud ของ provider ภายนอก | Cloud hosted by provider offsite |
| Hybrid cloud | ผสม private+public | Combination of private and public |
| Community cloud | หลายองค์กรในอุตสาหกรรมใช้ร่วม | Shared platform for multiple orgs |
| Fog computing | ประมวลผลที่ fog node/IoT gateway ใน LAN | Computing between device and cloud |
| Fog node / IoT gateway | จุดประมวลผลข้อมูล IoT ใน LAN | Local processing point in fog computing |
| Edge computing | ประมวลผลบนอุปกรณ์/sensor | Processing on the device itself |
| Data breach | ข้อมูลรั่วถึงผู้ไม่มีสิทธิ์ | Unauthorized access to sensitive data |
| Cloud misconfiguration | ตั้งค่า cloud ผิด | Incorrectly set up cloud resource |
| Service account | บัญชีสิทธิ์สูงสุดใน public cloud | Highest-privilege account for cloud assets |
| Insider threat | ภัยจากคนใน | Threat from employee/contractor/partner |
| API | ส่วนต่อประสานโปรแกรม จุดเสี่ยงที่เปิดสู่ internet | Application programming interface |
| Limited cloud usage visibility | มองไม่เห็นการใช้งาน cloud ทั้งหมด | Lack of full visibility into cloud service |
| CSA | องค์กร Cloud Security Alliance | Publisher of cloud Security Guidance |
| Management plane | protocol/ทรัพยากรที่ใช้จัดการ cloud | Resources used to manage the cloud |
| E-discovery | การค้นหาหลักฐานอิเล็กทรอนิกส์ในคดี | Electronic discovery in litigation |
| IAM | การจัดการตัวตนและสิทธิ์ | Identity and Access Management |
| Security as a Service | บริการความปลอดภัยจาก cloud | Security services delivered from cloud |
| Cloud infrastructure | รากฐานทรัพยากร virtualized | Foundation for virtualized cloud resources |
| Virtual appliance / software agent | เครื่องมือ security แบบซอฟต์แวร์ใน cloud | Custom cloud security tools |
| SDN | เครือข่ายกำหนดด้วยซอฟต์แวร์ | Software-defined networks |
| Security groups | SDN firewall ใน cloud | Cloud SDN firewall rules |
| CSP | ผู้ให้บริการ cloud | Cloud Service Provider |
| Shared responsibility model | แบ่งความรับผิดชอบ client–CSP | Security split between client and CSP |
| Un-sanctioned apps | แอปที่ไม่ได้รับอนุญาต | Unapproved software tools |
| Defense-in-depth | ป้องกันหลายชั้น | Layered security strategy |
| Virtual private cloud (VPC) | subnet ส่วนตัวแยกจาก internet | Logically isolated private subnets |
| Flow logs | log traffic ผ่าน network interface | Monitor traffic crossing interfaces |
| VPN | การเชื่อมต่อส่วนตัวเสมือน | Remote/site-to-site secure access |
| Microsegmentation (hypersegregation) | แบ่งเครือข่ายย่อยด้วยซอฟต์แวร์ | Multiple small isolated virtual networks |
| Data at rest | ข้อมูลที่เก็บอยู่ | Data in storage |
| Data in transit | ข้อมูลที่กำลังส่ง | Data being transmitted |
| Data in process | ข้อมูลที่กำลังประมวลผล | Data being input/modified/computed/output |
| Cryptography | ศาสตร์สร้าง/ถอดรหัสลับ | Science of making and breaking codes |
| Encryption / Decryption | เข้ารหัส / ถอดรหัส | Scramble / unscramble data |
| Plaintext / Ciphertext | ข้อความอ่านได้ / ข้อความเข้ารหัส | Readable / encrypted data |
| Key | กุญแจเข้า/ถอดรหัส | Secret used in encryption algorithm |
| Symmetric encryption | key เดียวกัน (private key encryption) | Same pre-shared key both ways |
| AES | symmetric block 128-bit, key 128/192/256 | Advanced Encryption Standard |
| Asymmetric encryption | key เข้ารหัสต่างจาก key ถอดรหัส | Different keys for encrypt/decrypt |
| RSA, Diffie-Hellman, ElGamal, ECC | ตัวอย่าง asymmetric algorithm | Asymmetric algorithms |
| Hashing / Hash value (message digest) | สร้างค่าความยาวคงที่เพื่อ integrity | Fixed-length representation of data |
| One-way function | ย้อนกลับไม่ได้ | Not reversible function |
| Subnet placement | วาง VM ใน subnet ที่เหมาะสม | Choose subnet limiting outside access |
| Least privilege | ให้สิทธิ์เท่าที่จำเป็น | Minimum necessary access |
| IDP / IPS / IDS | ระบบตรวจจับ/ป้องกันการบุกรุก | Intrusion Detection Prevention / Prevention / Detection System |
| VM Sprawl | VM เพิ่มจนจัดการไม่ไหว | Many unmanaged VM instances |

(คำศัพท์ด้าน Application Security ใน 17.4 ซ้ำกับ Module 12 — ดูตารางของ Module 12)

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Hypervisor | รันหลาย OS บนเครื่องเดียว | Type 1 / Type 2 (หน้า 4) |
| Docker | สร้าง/ส่งซอฟต์แวร์เป็น container (OS-level virtualization) | (หน้า 6) |
| Kubernetes | จัดการ containers | (หน้า 6) |
| Virtual appliances / software agents | เครื่องมือ security ใน virtual environment | อาจเกิด bottleneck (หน้า 24) |
| SDN firewalls / Security groups / Virtual firewalls | กรอง traffic ใน cloud (deny/allow rules) | (หน้า 24, 29) |
| Flow logs | monitor traffic ที่ network interface | (หน้า 29) |
| VPN | remote access และ site-to-site | (หน้า 29) |
| IAM services | จัดการ credential, authentication, authorization | (หน้า 29) |
| AWS: EC2, AWS Firewall, WAF, Firewall Manager, CloudTrail, CloudWatch, VPC, Transit Gateway, ELB | บริการ compute/security/management/platform (จากภาพ) | (หน้า 25) |
| Azure: Virtual Machine, Azure Firewall, Firewall Manager, Network Watcher, VNet, Load Balancer | เช่นเดียวกัน (จากภาพ) | (หน้า 25) |
| Google Cloud: Compute Instance, Cloud Armor, GCP Firewall, DLP, Load Balancer, VPC | เช่นเดียวกัน (จากภาพ) | (หน้า 25) |
| Antivirus/antimalware, host-based firewall, IDP/IPS | ป้องกัน VM | (หน้า 50) |
| Hash functions (MD5, SHA-1, SHA-256, SHA-512) | ตรวจ integrity | (หน้า 40) |

### จุดที่น่าจะออกสอบ
- Type 1 (hardware virtualization) vs Type 2 (hosted virtualization) hypervisor (หน้า 4)
- VM ถูกเจาะอาจลามถึง host; container ที่มี elevated privileges ทำให้ OS ถูกเจาะได้; Docker vs Kubernetes (หน้า 5–6)
- SaaS / PaaS / IaaS นิยามและใครดูแลชั้นไหน (หน้า 8–9)
- Private / Public / Hybrid / Community — ข้อดีข้อเสียเรื่อง control และ cost (หน้า 10–11)
- Fog (fog node/IoT gateway ใน LAN) vs Edge (บนอุปกรณ์) (หน้า 12)
- 7 threats ของ cloud โดยเฉพาะ service account ที่มีสิทธิ์สูงสุด และ UI/API ที่เปิดสู่ internet (หน้า 15–16)
- CSA Security Guidance มี 14 domains; Governance and ERM ครอบคลุม 4 ด้าน; Application Security domain เน้น PaaS/IaaS; Data Security ควร risk-based (หน้า 18–21)
- 2 layers ของ cloud infrastructure; SDN และ security groups (หน้า 23–24)
- **ตาราง Shared responsibility** — Data เป็นของ Client เสมอ; Physical infrastructure เป็นของ CSP ใน IaaS/PaaS/SaaS (หน้า 27)
- 4 layers ของ cloud resources (hardware, infrastructure, platform, application) และตัวเลือก layered security (VPC, virtual firewall, flow logs, VPN, IAM) (หน้า 29)
- Microsegmentation = hypersegregation (หน้า 30)
- Validation rules 5 ข้อ, checksum, hash functions (หน้า 37–40)
- 3 States of Data (at rest / in transit / in process) (หน้า 43–44)
- Symmetric (AES block 128, key 128/192/256) vs Asymmetric (RSA, DH, ElGamal, ECC) (หน้า 46)
- คุณสมบัติ 4 ข้อของ cryptographic hash function (หน้า 47)
- 5 วิธีป้องกัน VM (หน้า 49–50) และ VM Sprawl + วิธีแก้ (log/audit) (หน้า 51)
