# Cheat Sheets (ถอดความชีทสรุปลายมือ Part 1 / Part 2)

> **ที่มา:** `Cheat-Sheet_Part1.pdf` (2 หน้า) และ `Cheat-Sheet_Part2.pdf` (2 หน้า) ทั้งสองไฟล์เป็นลายมือดิจิทัล (เขียนบน tablet) ไม่มี text layer จึงถอดความจากภาพที่ render ออกมา
>
> **สัญลักษณ์ที่ใช้ในไฟล์นี้**
> - `(?)` = อ่านได้แต่ไม่แน่ใจ / `[อ่านไม่ออก]` = อ่านไม่ออก
> - `> (อธิบายเพิ่ม) …` = คำอธิบายที่ผู้ถอดความเพิ่มเอง **ไม่มีในชีท**
> - ข้อความในวงเล็บ ( ) ส่วนใหญ่คือโน้ตตัวเล็ก/ตัวแดงที่เขียนกำกับในชีท / `[กล่อง]` = ข้อความในกรอบเส้นประสีเขียว (จุดที่คนเขียนชีทเน้น)
> - ตัวสะกดคงตามชีท เช่น "Traid", "Atker", "Reputation" (ซึ่งน่าจะหมายถึง Replication), "TURE" ถ้าจำเป็นจะแก้ไว้ในหมายเหตุ (อธิบายเพิ่ม)
>
> **ตัวย่อที่ชีทใช้บ่อย:** ก. = การ, ค. = ความ, ปจบ. = ปัจจุบัน, จน. = จำนวน, พนง. = พนักงาน, ตน. = ตำแหน่ง, คสม. = ความสามารถ, atk = attack, atker/Ather = attacker, nw = network, sw = software, hw = hardware, conn = connection, pkt = packet, ac = account, com = computer

---

## Cheat-Sheet_Part1.pdf

### ภาพรวม

ชีทกลางภาค 2 หน้า A4 แต่ละหน้าแบ่ง **3 คอลัมน์ (คั่นด้วยเส้นแดง) อ่านจากบนลงล่าง คอลัมน์ซ้ายก่อน** โมดูลเรียงตามลำดับในชีท ไม่ได้เรียงตามเลข

- **หน้า 1:** Introduction to Cybersecurity (นิยาม, Related Terms, Key Terms, Fool-proof/Good Security, Security Mindset) → Module 10 (Cybersecurity Cube: CIA, Data States, Safeguards) → Module 1 (Threat Domains, Types of threats, Internal/External, User/Device/LAN/Cloud/App threats, APT, Threat Intelligence, Social Engineering) → Cyber Attacks (malware, DoS/DDoS, DNS, Layer 2, MitM, Zero-day, keylogger, Wireless/Mobile/Bluetooth/Wi-Fi) → Encryption vs Encoding vs Hashing
- **หน้า 2:** Encoding/Encryption/Hashing (ต่อ) → Introduction to Cryptography (นิยาม, Kerckhoffs, block/stream cipher, One-Time Pad) → Symmetric/Asymmetric key, Obscuring Data, Integrity & Authenticity, Salting, PKI/Certificates → Security & Risk Management (Defense in depth, Control types/functionalities, NIST SP 800-39, Risk Analysis, SLE/ALE, Handling Risk, BCP/DRP) → Module 7 Windows OS (File systems, Boot, Registry, Event ID) → Module 9 System & Endpoint Protection (HIDS/HIPS/EDR/DLP/NGFW, IDS modes, Attack surface) → Module 2 Securing Networking (Data Loss vectors, Cybersecurity Tasks) → Module 3 Attacking the Foundation (IP/ICMP/TCP/UDP vulnerabilities)

### เนื้อหาในชีท (ถอดความ)

#### 1) Introduction to Cybersecurity

- **What is Cyber Security?**
  - **CISA:** the art of protecting nw, device, data (resource) from **unauthorized** access or Criminal use and ensuring CIA Traid
  - **NCSC:** how individuals and organizations **reduce the risk** of cyber atk.
  - **Core function:** protect the devices we all use and the service.
- **Related Terms**
  - **Information security:** สนใจ data ที่เรามี ปกป้อง data ที่เรามี โดยมุ่งเน้นไปที่
    - **confidential, private:** ส่วนตัว ถ้าถูกเผยแพร่ยังไม่ส่งผลร้าย (อาจส่งผลต่อจิตใจ)
    - **sensitive info:** ถ้าถูกเผยแพร่จะส่งผลกระทบเกิดขึ้น (เช่น สูตรโค้ก (?))
  - **Network security:** ทำยังไงให้ nw ของฉันสามารถใช้งานได้, preventative measures
  - [กล่อง] **measures:** ในมุม Security เราไม่รู้อะไรเลยหลายอย่าง เช่น [อ่านไม่ออกบางส่วน — ยกตัวอย่างเรื่องบ้าน/ป้ายบ้าน] เรากันอะไร ดูแลอะไร คือป้ายกำลัง measure เราอยู่ รู้ว่าเราคืออะไร [อ่านไม่ออก]
  - โดยการ **"counter measure"** คือตอบโต้ ก.มารับรู้เรา ถ้ามีโจรมาจะยิงมั้ยหรือประกาศ (ย้าย (?))
- **Key Term**
  - **Vulnerability:** จุดอ่อนไหว จุดอ่อน เราต้องหาให้เจอ ป้องกันยังไง
  - **Exploit:** ก.ใช้ประโยชน์จากช่องโหว่ [อ่านไม่ออก]
  - **Threat:** ภัยคุกคาม เป็นสิ่งที่เราห้ามไม่ให้มันเกิดไม่ได้ เช่น เขาจะแฮกเรา เราห้ามไม่ได้ แต่ป้องกันได้
  - **Threat Agent:** คนที่ลงมือเป็นภัยคุกคาม
  - **Risk:** ค.เสี่ยง ถ้าจะจัดการกับจุดอ่อนนั้นก็คือจุดอ่อนนั้นมี ค.เสี่ยงสูง asset ไหนมีมูลค่ามาก
  - **Asset:** บางอย่างที่มีค่า จะจับต้องได้หรือไม่ได้ก็ได้
  - **Exposure:** ก.เปิดเผย ทำให้เกิด ค.เสี่ยง
  - **Control:** มาตรการ กฎระเบียบ policy เช่น ห้ามพนง.เชื่อม wifi ที่ไม่ได้รับอนุญาต
  - **Countermeasure:** ก.ป้องกัน (สนองกลับ) ไม่ให้เขารู้เรา
  - **Safeguard:** ศัพท์แนวป้องกัน บ้างต้นทำเพื่อ **mitigate (reduce)** บรรเทา ทำให้ไม่เกิดได้ยิ่งดี ถ้าไม่ได้ก็ให้ลด ค.เสี่ยงให้อยู่ใน ค.เสี่ยงที่รับได้ | ค.เสี่ยงคือตัวชี้วัดสำคัญว่าเราจะป้องกันระบบมั้ย?
  - แผนภาพ Venn: **Threat ∩ Asset ∩ Vulnerability = Risk!**
  - ถ้ามี Threat, Asset, Vulnerability: high risk ถ้ามี 3 ตัวนี้และป้องกันไม่ได้ แนะนำอย่าทำธุรกิจนี้
- **Fool-proof Security** (ป้องกันโง่): ก.ไม่มีใครสามารถทำลายได้ (?) รูปแบบไม่จำเป็นต้อง sw-based, nw-based, hi-tech และ **No security is 100% fool-proof** ยังไงก็ต้องมี weakness และ always **"People"** เพราะ people คือจุดอ่อนที่สุด
- **Good Security:** Security (ค.ปลอดภัย, ก.ป้องกัน, ก.ตระหนักรู้ต่างกัน) ซึ่งอาจขึ้นอยู่กับ… ทำให้สรุปได้ว่า ค.มั่นคงทาง Cyber แต่ละ context ต้องการ ค.มั่นคงต่างกัน ต้อง 3FA เลยมั้ย แต่ asset เราแค่นี้ 2FA ก็พอ
  - The key to good security is **"knowing your enemy."**
  - **Against atker:** ต้อง understand them → **motives**, **capabilities:** คสม.มีอะไรบ้าง, **degree of access:** เข้าถึงระบบได้ขนาดไหน
- **Security Mindset**
  - **Offensive:** Think like an atker, how to atk a system, หา weakness ตลอดเวลา เรียนรู้ตลอดเวลา และคิดนอกกรอบแต่ไม่นอกกฎหมาย / บางครั้งของเก่าก็เป็นจุดอ่อนที่เรามองหา เช่น wordpress แล้วหา CVE แล้วบุก
  - **Defensive:** Think like a defender, how to protect the system., หา countermeasures
  - Security ขัดกับ ค.สะดวกสบายและ cost ต้อง **"Balance"**
  - **Mind You:** หาจุดอ่อน | เพื่อ improve มัน **ไม่ใช่ break it!**

> (อธิบายเพิ่ม) แก่นของส่วนนี้คือ Risk เกิดเมื่อมีครบทั้ง 3 อย่าง คือมีสิ่งที่มีค่า (Asset) มีจุดอ่อน (Vulnerability) และมีผู้ที่จะใช้จุดอ่อนนั้น (Threat) ส่วน Control, Countermeasure และ Safeguard คือเครื่องมือที่ใช้ลด Risk ลงให้อยู่ในระดับที่รับได้ ไม่จำเป็นต้องลดจนเป็นศูนย์ ("CIA Traid" ในชีทคือ CIA Triad)

#### 2) Module 10: Cybersecurity Principles, Practices, and Processes

- **10.1: The Three Dimensions:** The Cybersecurity Cube.
- **Security Principles:** identify the goals to protect cyberspace.
  - **Confidentiality** (cryptography): ค.ลับของข้อมูล
  - **Integrity:** ค.ถูกต้องของข้อมูลครบถ้วน ไม่ถูกแก้ไขจาก **unauthorized** มีทั้ง accuracy, consistency, trustworthiness
  - **Availability:** ค.พร้อมใช้งาน
  - [กล่อง] เมื่อไหร่นึกถึง Security นึกถึง CIA Traid นี้
- **Data States:**
  - **Data in transit:** data กำลังขนส่ง ส่งผ่าน nw ไม่ว่าจะ guide หรือ unguide ถ้าอยู่ใน transit CIA จะขึ้นกับ nw เช่น HTTPS ให้ C, มี checksum ให้ I, TCP ให้ I (seq ถูกต้องมั้ย timestamp ถูกมั้ย), มี redundancy มี >1 เส้นทาง มี routing algo ให้ A
  - **Data at rest:** in storage เช่น encrypt, access control ได้ C, เช็ค hash ได้ I, ทำ backup ได้ A
  - **Data in process:** กำหนด permission, ใช้ checksum, เก็บใน memory จริงและ Virtual memory
  - [กล่อง] บางครั้งเรา trust ใน transit, rest แล้ว ในช่วง process ก็อาจโดนเล่นงานได้ (?)
  - [กล่อง] **homopotit encryption:** ก.เข้ารหัสประเภทหนึ่งที่ยอมให้ compute ในขณะที่ยัง encrypt อยู่
- **Safeguards:** ก.ป้องกัน
  - **Technology**
  - **Policy and practices:** ตั้งกฎต่างๆ เช่น log screen ทุก 3 นาที
  - **People:** เราต้องจัดงานให้เหมาะกับคน เพราะคนคือจุดอ่อนสุดของ sec

> (อธิบายเพิ่ม) Cybersecurity Cube (McCumber Cube) มี 3 มิติ คือ (1) Security Principles = CIA (2) Data States = transit / at rest / in process (3) Safeguards = Technology / Policy & Practices / People คำว่า "homopotit encryption" ในชีทคือ **Homomorphic Encryption**

#### 3) Module 1: Cybersecurity Threats, Vulnerabilities, and Attacks — Common Threats

- **Threat Domains:** เพื่อหาช่องทางที่ atker สามารถใช้ประโยชน์ได้ มี risk หมด เราไม่สามารถกำจัด risk ทั้งหมดได้ แต่บรรเทาได้
  - **physical:** เดินมาเอง เอา thumb drive มาเสียบ
  - **Wireless nw:** บางครั้ง password ง่าย
  - **Bluetooth or NFC** (near-field communication): ถ้าไม่ update ก็ใช้ประโยชน์ได้
  - **Malicious email**
  - **Supply chain:** เราทำงานร่วมกัน (chain) เราเก่งแต่เขาไม่ดี เพื่อนเราอ่อนแอ ถ้าเพื่อนเราแย่ เราก็ effect ด้วย
  - **Social media accounts:** จัดการกับภาพพจน์บริษัท
  - **flash drive**, **Cloud-based**
  - [กล่อง] (ไม่ว่าอะไร (?)) งานนั้นมี ค.เสี่ยงถูก atk ทั้งหมด เสี่ยงแค่ไหนที่เรารับได้ แต่ไหนที่จะ handle แต่ละคนแต่ละบริษัทมีวิธี handle risk ที่แตกต่างกัน
- **Types of cyber threats:**
  - **Software Attacks:** ตั้งใจ atk ที่ sw เลย
  - **Software Errors:** ก.error ของ sw ต่างๆ ที่เราใช้งาน เราไม่ได้เขียนแล้วมันครอบคลุมทุก case
  - **Sabotage:** จารกรรม (?)
  - **Human Error**
  - **Theft:** ลักขโมย
  - **Hardware Failures**
  - **Utility Interruption:** โครงสร้างพื้นฐานถูกขัด เช่น ไฟฟ้า, น้ำถูกตัด
  - **Natural Disasters**
- **Internal vs External threat** (แผนภาพในชีท):
  - **Cybercriminals**
    - **External Threats** (มาจากข้างนอก)
      - **Organized Attackers:** Hacktivists, Terrorists, State-sponsored
      - **Hackers:** Black hats, Grey hats, White hats
      - **Amateurs**
    - **Internal Threats:** Employees and ex-employees, Contract staff, Trusted partners
- **User threats and Vulnerabilities:** user domain เป็น **weakest link** เช่น No awareness, การไม่ (ทำตาม) policy, data theft, Unauthorized activity, Destruction: ทำลายระบบ
- **Threats to Devices:** 1. Device ที่เปิดไว้แล้วลืม แก้ด้วย inventory checklist 2. Downloading … from unreliable sources 3. Sw with vulnerabilities ในของ device บริษัท 4. ใช้ USB driver จาก unauthorized 5. No policy in place 6. use of outdated hw or sw
- **Threats to the LAN:** 1. Unauthorized access to wiring closets (กล่องรวมสายหลังห้อง 0804), data centers, computer room 2. Unauthorized access to system, app, data 3. nw OS or sw vulnerabilities and updates 4. Rogue users: user ปลอม อาจปลอมเป็นคนที่มีสิทธิ์ 5. Exploits of data in transit 6. LAN server with difference hw or OS (compatibility) 7. probing and port scanning รู้ว่าเปิด port ไรบ้าง มีบริการอะไรบ้าง 8. Misconfigured [อ่านไม่ออก]
- **Threats to the Private Cloud:** อาจจะมองเหมือนเป็น data center ของเราปกติ ปลอดภัยมากระดับนึง ลงทุนเองหรือเช่าเพื่อใช้คนเดียว 1. probing and port scanning 2. Unauthorized access to resources 3. nw have vulnerabilities, config error 4. remote users access
- **Threats … Public Cloud:** 1 ในปัญหาคือ config มันคือ nw เดียวกัน อุปกรณ์ชุดเดียวกัน 2 บริษัทใช้เหมือนกัน ถ้า config ไม่ดี ก็อาจทะลุมา cloud อีกคนได้
  - **SaaS:** Cloud เช่าแค่ใช้ sw เลย (?)
  - **PaaS:** Cloud provider เตรียม setup hw, nw, service ให้ เราแค่ไปประกอบร่างเป็น app ได้บนนั้นเอง
  - **IaaS:** มองลึกไปถึงโครงสร้างพื้นฐาน (ต้อง) disk มั้ย I/O มั้ย เท่าไหร่ เอามาให้ ไปลง OS บลาๆ เองนะ
  - [กล่อง] ถ้า sw ที่เอา data ขึ้น Cloud รั่วหรือถูกขโมย (?) → **"Share Responsibility"** ใครเป็นเจ้าของข้อมูลต้องรับผิดชอบ ถ้าเสียหายจาก Infra, hw Cloud รับผิดชอบ
- **Threats to App:** App domain includes all the critical system (Infra, nw อะไรที่เกี่ยวข้องที่ทำให้ app run ได้), app, data 1. Unauthorized access 2. sw vulnerability 3. data loss 4. development vulnerabilities
- **Threat Complexity:**
  - **Advanced persistent threat (APT):** Atker พยายามโจมตีแบบถาวร พยายามเป็นเดือนๆ เงียบๆ เก็บข้อมูลเรื่อยๆ
  - **Algorithm attack:** (มอง)หาช่องโหว่ใน algo ใช้ช่องโหว่นั้น
- **Backdoors:** ประตูลับ ถ้าเข้าได้แล้วก็พยายามจะกลับเข้าไปให้ได้ ผ่าน **remote administrative tool (RAT)**
- **Rootkits:** กล่องเครื่องมือของ Root Atker เข้าไปแล้วพยายามสร้าง rootkits ของตัวเอง แล้วไป merge กับ kernel เวลาเปิดเครื่องก็อยู่ใน ram ตลอด
  - [กล่อง] พวก Atker เมื่อเข้าได้แล้วจะพยายามยกระดับสิทธิ์ตัวเอง
- **Threat Intelligence (and Research Sources):** แหล่งข้อมูลที่ใช้ใน ก.ป้องกันระบบ
  - **US-CERT:** วิเคราะห์ภัยคุกคาม, ก.เผยแพร่ข้อมูล, ก.ประสานงาน
  - **CVE:** บอกทั้งวิธีใช้ [อ่านไม่ออก]
  - **THAI-CERT**
  - **The dark web:** encrypted web หาไม่ได้จาก search engines
  - **Indicator of compromise (IOC):** ประวัติ/ร่องรอย (?) ทำให้เห็นอาการที่ malware ตัวนั้นแสดงออกมา
  - **Automated Indicator Sharing (AIS):** เป็น protocol แชร์ข้อมูล องค์กรต่างๆ สามารถไป join project ได้ มี Structure ใช้ทำงานเรียกว่า **"STIX" and "TAXII"**
- **Deception:** หลอกลวง
  - **Social Engineering:** atk ที่ **people** โดยเฉพาะ ไม่ใช่ technology
  - **Pretexting:** ปลอมเป็นใครซักคน เพื่อเข้าถึง data ต่างๆ
  - **Something for something (quid pro quo):** แลกเปลี่ยน เช่น มาแจกของฟรีให้ scan QR code แลกได้บางอย่างที่อยากได้จากเรา
  - **Identity fraud:** ทำ identity ปลอม อาจซื้อ user มาใช้
- **Social Engineering tactics:**
  - **Authority:** แสดงเป็นผู้มีอำนาจ
  - **Intimidation:** คุกคาม ขู่ ข่มขู่
  - **Consensus:** ใครๆ เขาก็ทำกันทั้งนั้น ดีแหละ ไม่ต้องห่วงหรอก
  - **Scarcity:** ทำให้กลัว (ของจะหมด)
  - **Urgency:** ทำให้กลัวจะไม่ได้สิ่งนั้น ทำให้เร่งรีบจนต้องตัดสินใจ (2 ชิ้นสุดท้าย โปรหมด 1 ชม.)
  - **Familiarity:** ค.คุ้นเคย ทำตัวเหมือนคนในครอบครัว
  - **Trust:** มาช่วย สร้าง ค.เชื่อใจ มาเป็นคนดี
  - **Shoulder Surfing:** แอบดู
  - **Dumpster Diving:** เราทิ้งข้อมูลสำคัญลงขยะ แล้วคนร้ายมาคุ้ยหาจากขยะดูข้อมูลเรา
  - **Impersonation:** ปลอมเป็นคนอื่นๆ เพื่อหลอก someone do something
  - **Hoax:** เหมือนข่าวปลอม → fake news
  - **Piggybacking:** ขี่หลัง เกาะหลังไปด้วย (ใช้ **mantrap** แก้)
  - **Tailgating:** ตามไปด้วย
- **Defending against deception:** 1. ไม่เปิดเผยข้อมูล ค.ลับของเรา 2. [อ่านไม่ออก] 3. ไม่ download sw ที่เราไม่ไว้ใจ 4. Establish (สร้าง) and educate employees on key sec policies 5. ให้พนง.ช่วยกันระวังปัญหา ทำให้พนง.รู้สึกว่าปัญหาเป็นส่วนหนึ่งของเขา 6. อย่าตกเป็นเหยื่อ อย่าถูกบังคับให้ทำในสิ่งที่ไม่อยากทำ

> (อธิบายเพิ่ม) จุดที่มักสับสนกัน:
> - **Piggybacking** คือคนที่มีสิทธิ์รู้ตัวและพาผู้บุกรุกเข้าไปด้วย
> - **Tailgating** คือผู้บุกรุกเดินตามเข้าไปโดยที่คนนั้นไม่รู้ตัว
> - **Mantrap** คือห้องที่มีประตู 2 ชั้นและเปิดได้ทีละคน ใช้กันทั้งสองแบบ
> - **IOC** คือร่องรอยที่บอกว่าระบบถูกเจาะไปแล้ว ส่วน **IOA** (อยู่ในหน้า 2) ดูพฤติกรรมระหว่างที่การโจมตีกำลังเกิดขึ้น

#### 4) Cyber Attacks

- **Types of malware:**
  - **Virus:** malware ต้อง Click activate จาก user **ต้องมีตัวกระตุ้น**
  - **Worms:** ทำงานได้ด้วยตัวเอง ไม่ต้องมีตัวกระตุ้น ติดแล้วขยายต่อได้อีก
  - **Trojan horse:** sw อื่นๆ ที่มองเหมือนมันปกติ ดูเหมือนไม่ error อาจแถม payload, Botnet, Backdoor, Worms ซึ่งจะไป run อีกที
  - **Logic Bombs:** ต้องมี ก.กระตุ้น ไม่จำเป็นต้อง Click or Activate อาจจะ timer หรือรับ input บางอย่าง เอาจริงไม่ใช่แค่ sw อย่างเดียว บางทีใช้ Hw Vulnerability
  - **Ransomware**
- **Denial of Service (DoS) Atks:** ทำให้คนที่มีสิทธิ์ไม่สามารถใช้บริการได้ เกิดจากเหตุการณ์ปกติหรือไม่ปกติก็ได้ โดยมี Types ดังนี้
  - **Overwhelming Quantity of Traffic:** ทำให้เต็ม ท่วมท้น คนที่อยากใช้ก็ใช้ไม่ได้
  - **Maliciously Formatted Packets:** Sends packet that receiver can't handle.
  - [กล่อง] คอมมี 2 resource สำคัญ CPU, Memory โจมตี 1 ในนี้ก็ทำให้ไม่สามารถให้บริการได้แล้ว ทำให้ CPU ไม่ว่างทำอะไรเลย, ทำให้ mem เต็มจนไม่มีที่เก็บ
  - [กล่อง] DoS ทำคนเดียว, **DDoS (Distributed DoS)** หลายคน อาจเป็น **Botnet** มีคนนึงเป็น **Controller**
- **DNS Atk:**
  - **Domain reputation:** ทำให้ Domain เสียชื่อเสียง ต้องรักษาชื่อเสียงไว้ เช่น อาจโดนใช้ [อ่านไม่ออก] ต้อง monitor
  - **DNS spoofing (DNS cache poisoning):** DNS ที่เป็นของบริษัทชั้นนำ Atk ไม่เข้าหรอก แต่ DNS เป็น hierarchy ทำ replicate ได้ด้วย ก.ที่ DNS query ออกนอก nw ตัวเองมี cost จึงทำ cache ถ้า cache ไม่แกร่งจะโดน cache poisoning ให้ D ชี้ไปที่ ip อื่น เช่น ชี้ไปที่ google ปลอม
  - **Domain hijacking:** Atker อาจเดา username, pass บลาๆ ทำให้สามารถดักข้อมูล แก้ Domain ได้ ปรับปรุงบลาๆ
  - **URL Redirection**
- **Layer 2 Atks:**
  - **Spoofing:** จะ spoof ได้ต้อง recognized มาก่อน ต้องสำรวจมาก่อนจึงรู้ว่า scenario นี้สำเร็จ
  - **MAC addr:** อยู่ใน Data link layer ใช้คุยกันระหว่าง 2 interface
  - **ARP Spoofing:** ARP คือ protocol แปลง message ที่ใช้ในการหา MAC addr ของแต่ละเครื่อง ถ้าทำ Message ปลอมขึ้นมา
  - **IP spoofing** (Layer 3)
  - **MAC Flooding:** MAC Table อยู่ใน switch ก็ทำให้ MAC Table เต็ม (memory)
- **Man-in-the-Middle (MitM):** ทำยังไงก็ได้ให้ตัวเองสามารถ Interrupt แอบแทรกตรงกลางระหว่าง 2 คน เป็น concept ทำได้ในหลาย Level
- **Man-in-the-Mobile:** ลง app ที่ดักฟังเราส่งข้อมูลกลับ Atker
- **Zero-Day Atks:** ช่องโหว่ที่ในวันนั้นอาจไม่ใช่ช่องโหว่ แต่เป็นช่องโหว่ในวันนี้ atk ที่ยังไม่เคยมีใคร atk มาก่อน
- **Keyboard Logging (keyloggers):** sw ตัวนึง run บนเครื่องเราจับ traffic ว่าเราคีย์อะไรบน keyboard บ้างแล้วส่งกลับ
- **Defending Against Atks:** 1. Config firewalls to block external pkt with internal pkt (ใช้ firewall, ids, ips) 2. patches, upgrades 3. Distribute workload, load balancer, มี server > 1 4. Block external ICMP pkts
- **Wireless and Mobile Atk:**
  - **Grayware:** app ที่ติด แต่ไม่ได้มีเจตนาเป็น virus ส่วนใหญ่ทำให้รำคาญ ไม่ได้มาโจมตี
  - **Smishing (SMS Phishing):** เหมือน Phishing แต่เป็น Message SMS ปลอมมาหลอกลวง
  - **Rogue Access Points:** ตั้ง access point ปลอมๆ
  - **Bluetooth Atks:** **Bluejacking:** เราเปิด bluetooth ไว้ ver เก่าๆ มีช่องโหว่ บางทีส่ง message or image ได้เลย (Sending Unauthorized message) / **Bluesnarfing:** Copying information แอบเอาข้อมูลคนอื่น แลกเปลี่ยนผ่าน bluetooth channel
  - **Atks Against Wi-Fi protocol:** WEP: เก่า weaker protocol / **WPA/WPA2** (NO.1)

> (อธิบายเพิ่ม) แยก Virus กับ Worm ด้วยข้อเดียว: Virus ต้องมีผู้ใช้หรือตัวกระตุ้นจึงจะทำงาน ส่วน Worm แพร่ต่อได้เอง ข้อ 1 ของ Defending Against Atks คือการกรองแพ็กเก็ตที่มาจากภายนอกแต่ปลอม source IP ให้ดูเหมือนมาจากภายใน (anti-spoofing)

#### 5) Encryption vs. Encoding vs. Hashing

- **Encryption** (เข้ารหัส) **vs. Encoding** (transform) **vs. Hashing** (ทางเดียว มีขนาดเฉพาะ)
- **Encoding:** converting data from one format to another format for make data **compatible** with different systems. **not secrecy** แปลงไปกลับได้ (decode) **"No key requires"**
  - **Common encoding schemes:** **ASCII/Unicode:** standard for representing text characters (ส่วนใหญ่มี Table) / **Base64:** Encodes binary data (like images, files) into sequence of text characters (A-Z, a-z, 0-9, +, /) / **URL Encoding:** Replaces special char in a URL with a "%" ตามด้วยค่า Hex
- **Encryption:** เพื่อ confidentiality and privacy, converting data (plain text) into an **unreadable format** (ciphertext) ซึ่ง **requires a secret key** ต้องรู้ Algo, key
  - **Types of Encryption:** **Symmetric Encryption:** Uses **the same key** for both encryption and decryption (AES) / **Asymmetric Encryption:** Uses **two different keys** public key for encryption and a private key for decryption — ก.ใช้ขึ้นกับจุดประสงค์
- **Hashing:** เพื่อ verify data **integrity** and **authenticity** (ก.รับรอง ค.ถูกต้อง), one-way function that turn any input data into a **fixed-length string** (hash value)
  - **Common Hashing Algorithms:** **MD5:** 128-bit hash value (32 char) / **SHA-1:** 160-bit hash value / **SHA-2:** family of algorithms including SHA-256 and SHA-512 (ปจบ.ใช้, Linux ปจบ.) / **SHA-3:** standardized in 2015. ปจบ.พยายามใช้
  - **How hashing Works:** แบ่ง data เป็น Block ๆ ตามขนาด hash อาจมี ก.patch (?) หา hash แต่ละ block มาทำกระบวนการ block size มีผลต่อ security

> (อธิบายเพิ่ม) จำง่ายๆ ว่า Encoding ไม่มี key และไม่ได้ปกปิดอะไร, Encryption มี key และย้อนกลับได้, Hashing ย้อนกลับไม่ได้และได้ผลลัพธ์ยาวคงที่ คำว่า "patch" ในชีทน่าจะหมายถึง padding

#### 6) Introduction to Cryptography

- **History of Cryptography:** เกิดจากสงครามเป็นหลัก
- **Basic building blocks:**
  - **Substitution:** ก.แทนที่ตัวหนึ่งด้วยอย่างอื่น
  - **Transposition** (rearranged): สลับตำแหน่ง ต้องมี key ใน ก.transpos พวกนั้นคือ ค.ลับ เรียกว่า key
  - (ภาพประกอบ: Alice → Key1 → Encryption → Ciphertext → Key2 → Decryption → Bob โดยมี Eve (Attacker) ดักกลาง และตัวอย่าง transposition "Little Rabbit Foo-Foo")
- **Cryptography Definitions and Concepts:**
  - **Cryptography:** method ใน ก.encrypt ข้อมูลให้อยู่ใน format ที่อ่านไม่ออก
  - **Cryptosystem:** system or product หรือกลุ่มอะไรต่างๆ ที่ใช้ encrypt และ decrypt หรือชุดของ Cryptographic algo ที่ใช้ร่วมกันเพื่อให้บริการทาง security
  - **Simplified Model of Symmetric Encryption:** ใน ก.เข้ารหัส ecosystem ประกอบด้วย 1. Algo 2. data 3. key
    - ภาพ: Data block (plaintext) **X** → Encryption Algorithm → **Y = E(K, X)** (Encrypted block / ciphertext) → Decryption Algorithm → **X = D(K, Y)** โดย K = Secret key shared by sender and recipient
- **Vocabulary:** Plaintext, Ciphertext
  - **Algorithm:** set of rules, are **publicly known**, not secret
  - Encryption, Decryption, **key:** crypto variable
  - **Key-space:** Total number of all possible keys that can be used ถ้าทำให้ possible case เยอะก็ทำให้ complexity มาก ยิ่งแก้ยาก คน hack พยายามถอด คน encrypt พยายามเพิ่ม key ยาวไว้ก่อน แต่อาจต้องแลกเวลา ก.เข้ารหัส
  - **Cryptography:** เรียนรู้ algo ที่ใช้เข้ารหัส
  - **Cryptanalysis:** techniques for decryption with some knowledge of the plaintext ก.เดา plaintext ออกมาจาก knowledge ที่รู้
  - **Cryptology:** Areas ที่เรียนเรื่อง cryptography
- **Kerckhoffs' Principle:** 1. key ต้องเก็บให้มิด 2. ต้องมั่นใจว่าต่อให้รู้ Algo ถ้าไม่รู้ key, data ก็แก้ไม่ได้ 3. Algorithm เปิดเผย (หลายตาช่วยกันดู)
  - **Security through obscurity:** ปิดบังซ่อนเร้นอะไรบางอย่าง **ไม่ใช่ security**
- **The Strength of the Cryptosystem:** ค.ยากใน ก.พิชิตมันขึ้นกับ processing power, resources, time (time complexity) โดยมี Factors ดังนี้ 1. algo เปลี่ยนตามเวลา 2. ก.เป็น ค.ลับของ key 3. ค.ยาว key 4. initialization vectors ค่าเริ่มต้นใน ก.สุ่มค่า random จริงๆ แล้วก็ยาวๆ 5. ประกอบร่วมกันยังไง (compatibility)
- **Cryptosystem Services:** Two main services: **confidentiality**, **integrity:** ให้ integrity ได้ ทำ Authentication (ก.รับรอง ค.ถูกต้อง) หรือ Access control ได้
- **Processing of plaintext:**
  - **Block cipher** (key fix size, reuse-key): แบ่งเป็น block ๆ เข้ารหัสทีละ block ช้ากว่า ทำกับข้อมูลขนาดใหญ่ได้ แต่ละ block ขนาดต่างกันได้ แต่ทั้ง system ต้องเท่ากัน ยิ่ง block ใหญ่ยิ่ง secure มี **Initialization Vector (IV)** (Starting Variable) กำหนดค่าสุ่มเริ่มต้น, มี Padding, มี SV, Mode เช่น **ECB CBC CFB OFB CTR**
  - **Stream cipher:** เข้ารหัสทีละ bit หรือ byte ทำงานเร็วมาก แต่ไม่เหมาะกับข้อมูลใหญ่ ดีกับข้อมูล real-time เช่น voice, video key ยาวเท่า (ข้อมูล) Stream Cipher **ต้องใช้ XOR** (ไม่มีสลับ ตน.หรือเปล่า!?) key **ไม่ควรใช้ซ้ำ** ควรเป็น true random เช่น One-Time Pad secure ที่สุดแล้ว
- **One-Time Pad:** unbreakable ถ้า key ไม่ซ้ำ เป็น true random คนรับคนส่งใช้ตัวเดียวกันในครั้งเดียว แต่ทำได้ยาก เพราะจะทำไงให้ผู้รับ ผู้ส่งใช้ key เดียวกัน ส่งยังไงให้ปลอดภัย
  1. แปลง plaintext เป็น bits
  2. generate a one-time pad with random bits
  3. **Ciphertext = plaintext XOR one-time pad**
  - [กล่อง] บางที่เรียก Pad ว่าเป็น key
  - XOR เป็น operation เดียวที่ย้อนกลับได้ ทำงานได้เร็วเพราะ com มีวงจร Logic เร็วมาก
  - [กล่อง] One-Time Pad ควรจะเป็น true random แต่ com ทำได้เพียง **pseudorandom**

> (อธิบายเพิ่ม) Kerckhoffs' Principle บอกว่าความปลอดภัยต้องพึ่ง key อย่างเดียว ตัว algorithm เปิดเผยได้ ซึ่งตรงข้ามกับ Security through obscurity ที่ชีทบอกชัดว่า "ไม่ใช่ security" ส่วน ECB, CBC, CFB, OFB และ CTR คือ mode of operation ของ block cipher

#### 7) Symmetric / Asymmetric Key และ Obscuring Data

- **Symmetric-key:** ปัญหาคือเรื่อง ก.จัดการ key จะแจกจ่าย key ให้เพื่อนยังไง จน.key ที่ต้องการ = **N × (N−1) / 2** → เยอะ (!?) ต้อง ก.สร้าง secure channel, ใช้เวลาน้อยใน ก.ทำงาน, break ยากกว่าถ้าใช้ key ขนาดใหญ่ (ขั้นต่ำ 128 bit)
  - **Pre-shared key (secret key):** เป็นตัวเดียวกัน มันหลาย term ของชื่อ
  - Ex. **DES:** key สั้น ทนทานน้อย / **3DES**, **AES**, **SEAL:** สูตร ค.เข้ารหัส ใช้ cpu น้อย
- **Asymmetric-key:** ใช้ 2 key เพราะมัน mathematically related, บางคนเรียก Asymmetric algo ว่า **Public-key algo**
  - ใช้ **public key encrypt เพื่อ confidentiality**, ใช้ **Private key encrypt เพื่อ Authentication** (และ key exchange)
  - **Pros:** 1. จน.key น้อยมาก จัดการง่าย (**2N keys**) 2. เอาไปทำ digital signature ได้
  - **Cons:** 1. เปลืองเวลาใน ก.คำนวณ (?) 2. ต้องการ key ยาวเพื่อ ค.ปลอดภัย ประมาณ 512–4096 bits 3. ช้ากว่า symmetric algo
  - Ex. **Diffie-Hellman (DH):** ใช้ 2 party แลกเปลี่ยน key กันโดยไม่ต้องรู้ข้อมูลทั้งหมด / **DSS, DSA:** ใช้เฉพาะบางธุรกิจที่มีกฎหมายกำหนด / **RSA** (ส่วนใหญ่ใช้) / **ElGamal:** ciphertext มีขนาด 2 เท่าของ plaintext / **Elliptic curve techniques:** ปัจจุบันกำลังจะเป็น Standard ใช้ key สั้นกว่า ใช้คู่กับ DH หรือ ElGamal
- **Obscuring Data:**
  - **Data Masking:** ข้อมูลยังใช้งานได้ แต่ปกปิดไม่ให้มีรายละเอียดหรือข้อมูลเพิ่มเติม — **Substitution:** replace / **Shuffling:** สลับ / **Nulling out:** replace ด้วย null
  - **Steganography:** ส่งข้อมูลไปด้วยรูปแบบอื่น เช่น secret message ผ่านภาพ, voice
- **Integrity and Authenticity:** hash ให้ integrity อย่างเดียว **ไม่ให้ authen** ต้องใช้ technique เพิ่มเติม
  - [กล่อง] ปัญหาหลักของ hash คือ MitM → เพิ่มสิ่งที่มีแค่เรา 2 คนที่รู้เข้ามาใน hash คือ Share key
  - **Salting:** random string of characters ช่วยให้ hash secure ขึ้น กัน dictionary atk
  - **Rainbow tables:** table ที่เก็บ salt (?) ไว้เป็น dictionary แบบนั้น

> (อธิบายเพิ่ม) ตัวอย่างการนับ key: ถ้ามีผู้ใช้ 10 คน แบบ symmetric ต้องใช้ 10×9/2 = 45 key ส่วนแบบ asymmetric ใช้ 2N = 20 key (คนละคู่ public/private) การผสม shared secret key เข้าไปใน hash คือแนวคิดของ HMAC ส่วน Rainbow table จริงๆ คือตาราง hash ที่คำนวณไว้ล่วงหน้า และ salt ถูกออกแบบมาเพื่อทำให้ตารางแบบนี้ใช้ไม่ได้

#### 8) Public Key Infrastructure (PKI)

- **Public key Infrastructure:** เรื่องของ trust เราต้อง trust ใครบางคนก่อน จึงเสริม security ได้ เช่น มี Certificate
- **Components:**
  - **Certificate Registration Authority (RA):** คน verifies ตรวจสอบข้อมูล
  - **Certificate Authority (CA):** คนมีสิทธิ์ sign cert
  - **Certificate Revocation system (OCSP):** ระบบตรวจสอบว่า cert หมดอายุหรือยัง เชื่อถือได้มั้ย
- **Types of TLS digital certificates:** Cert มีหลาย level
  - **Domain Verification (DV):** มี domain จริงๆ ไม่ได้ปลอม
  - **Organization Ver… (OV):** คนที่ยื่นมีองค์กรจริง verify หลัง เช่น ธนาคารมีมั้ย ตั้งที่ไหน
  - **Extended Ver… (EV):** like OV but เข้มงวดขึ้น
  - **Individual Ver… (IV):** for securing personal

#### 9) Security and Risk Management

- **balanced security:** ก.สร้าง CIA มีค่าใช้จ่าย ต้องดูว่าคุ้มกันมั้ย ต้อง balance และแต่ละ asset ต้องการระดับ CIA ที่ต่างกัน
- **Defense in depth:** ป้องกันเชิงลึกไปเรื่อยๆ เป็นชั้นๆ (**Layers**) ช่วยลดข้อเสียของเครื่องมือแต่ละชั้น
- **Control Types:**
  - **Administrative controls:** admin ดูแล เช่น policy ต่างๆ เป็น Soft control
  - **Technical controls:** เอา Tech มาช่วยให้ secure มากขึ้น
  - **Physical con(trols)**
- **Control Functionalities:**
  - **Preventive:** ป้องกัน เช่น access control
  - **Detective:** ตรวจจับ เช่น firewall
  - **Corrective:** fix หลังเกิด incident [อ่านไม่ออกบางส่วน] หรือขึ้นเตือนทางกฎหมาย
  - **Deterrent:** ทำไปไม่ได้ อย่าทำเลย (ขู่ให้ไม่กล้า) เช่น เปิดไฟล่อ (?)
  - **Recovery:** bring environment back to regular
  - **Compensating:** ทดแทน เอามาช่วยเมื่อเราไม่สามารถทำ control นั้นได้ เช่น อยากทำ VPN แต่ไม่สามารถทำได้ ใช้ TLS แทน เสียบาง property
- **Risk Management:** process ก.ลด ค.เสี่ยง ระบุ ค.เสี่ยงว่าคืออะไร
- **Tiers of risk management (NIST SP 800-39):**
  - **Organizational tier:** ถ้าเราไม่ทำ… จะต้องเสียเงินเท่าไหร่
  - **Business process tier:** Business process ส่วนไหนบ้างที่สำคัญ
  - **Information systems tiers:** ข้อมูลเป็นทรัพย์สินสำคัญมาก
- **RM process component:**
  - **Frame risk:** ตรวจสอบว่า risk เกิดได้ยังไง ส่วนไหนบ้าง
  - **Assess risk:** ประเมินว่า ค.เสี่ยงแค่ไหน
  - **Respond to risk:** ทุกองค์กรมี resource จำกัด ถ้างบไม่เยอะให้ทำ **prioritized set of controls** แล้วทำตัวสำคัญก่อน
  - **Monitor risk:** **สำคัญที่สุด!** คอยดูว่าปกติอยู่มั้ย
- **Risk Analysis (4 goals):**
  - **Identify assets:** assets อะไรที่มีค่า ทำ inventory
  - **likelihood:** มีโอกาส exploit ขนาดไหน
  - **Business impact**
  - **economic balance:** คุ้มค่าที่จะทำมั้ย ระหว่าง threat impact กับ countermeasure's cost
- **Loss:** **Loss potential:** loss ที่เกิดตอนนั้นเลย / **Delayed loss:** loss หลังเหตุเกิดแล้ว
- **Quantitative Risk Analysis:**
  - **Single Loss Expectancy (SLE):** 1 เหตุการณ์มีค่าใช้จ่ายเท่าไหร่ → **SLE = Asset Value (AV) × Exposure Factor (EF)** (EF = Percentage of loss)
  - **Annual Loss Expectancy (ALE):** ก.คาดการณ์ ค.สูญเสียรายปี → **ALE = SLE × Annualized Rate of Occurrence (ARO)** (ARO = อัตรา ก.เกิดต่อปี)
- **Qualitative Risk Analysis:** rank the seriousness … หา likelihood ต้องมี expert ใน ก.ช่วยสรุป สุดท้ายต้องออกมาเป็น ranking เช่น high, Medium, Low on a scale of 1–5 or 1–10 ปัญหาเดียวกัน แต่ละกลุ่ม ค.รุนแรงต่างกัน
- **Handling Risk:** **Avoid it** / **Reduce it:** ทำ control / **Transfer it:** (เช่น ซื้อประกัน) / **Accept it**
- **BCP & DRP (Business Continuity & Disaster Recovery Plan):**
  - **BCP:** แผนงานในการที่สำคัญ ไม่ให้ business interrupt | มี plan ที่แม้เหตุการณ์ร้ายเกิดขึ้น ธุรกิจก็ได้ไปต่อ business run ต่อได้
  - **DRP:** ทำยังไงให้ระบบ IT ไม่ถูก (กระทบ) (?)
  - **BCP > DRP** | เน้นไปที่ **Availability**

> (อธิบายเพิ่ม) ตัวอย่างการคำนวณ: ถ้า asset มีมูลค่า (AV) 1,000,000 บาท และเสียหาย 25% ต่อครั้ง (EF = 0.25) จะได้ SLE = 250,000 บาท ถ้าเกิดปีละ 2 ครั้ง (ARO = 2) จะได้ ALE = 500,000 บาทต่อปี ค่า ALE นี้ใช้เทียบกับราคาของ countermeasure ซึ่งก็คือ "economic balance" ในชีท

#### 10) Module 7: Windows OS

- **OS Vulnerabilities:** มีโค้ดล้านบรรทัด โอกาสพลาดเยอะ มักจะ gain unauthorization control (เข้าไม่ได้ (?)), ยึดสิทธิ์, ขโมย or ทำลาย data
  - แก้ด้วย **Malware protection:** window defender / พยายามปิด service ที่ไม่ได้ใช้ / encryption / Security policy / Firewall / **Share files:** permissions ควรน้อยที่สุดเท่าที่พอทำงานได้ / **weak or no pass** (should strong) / **Login as administrator**
- **Architecture & OS — Hw arch Layer** (แผนภาพจากบนลงล่าง):
  1. Applications
  2. User-Mode Drivers / Windows API (เรียกผ่าน System Call ชื่อ Win32)
  3. Other Kernel-Mode Drivers / Operating System Kernel / File System Drivers
  4. Hardware Abstraction Layer (HAL)
  5. Hardware
- **File systems:**
  - **exFAT** (ปจบ. FAT32, 16 ไม่ใช้แล้ว): ตารางเก็บ addr ว่า data อยู่ที่ไหน
  - **HFS+** (Hierarchical File system+): ของ MAC OS X
  - **EXT** (Extended File System): Linux-based
  - **NTFS** (New Technology FS): Windows (Linux support NTFS)
- **NTFS:** แบ่ง hard drive เป็น partition
  - **Boot Sector:** เก็บ file ที่ใช้บูต OS ขึ้นมา
  - **Master File Table (MFT):** file ต่างๆ ใน user file อยู่ไหน เหมือน lookup table ชี้ไปที่ตำแหน่งจริง
  - **System file:** hidden file ที่ OS เอาไว้ใช้งาน
  - **File area**
  - [กล่อง] **ADS** เก็บ metadata ไว้
- **Boot Process** (แผนภาพ): **BIOS เก่า / UEFI ใหม่**
  - BIOS Initialization → MBR (Master boot record) → POST → Bootmgr.exe (boot manager)
  - UEFI Initialization → EFI Files → (Bootmgr) → BCD → Winload.exe → KMCS → Ntoskrnl.exe → HAL → SMSS → Logon
  - ถ้า Hibernation? Yes → Winresume.exe → Hiberfil.sys
- **Registry:** เหมือน DB เก็บทุก config
  - **HKEY_CURRENT_USER (HKCU):** ข้อมูล user ที่ login ปจบ., เคยเปิด program อะไรบ้าง
  - **HKEY_USERS (HKU):** user ทั้งหมดในเครื่องเรา
  - **HKEY_CLASSES_ROOT (HKCR):** เก็บ info ที่แชร์หรือ obj ที่ link ไป | ใช้ร่วมกัน (?)
  - **HKEY_LOCAL_MACHINE (HKLM):** เก็บ config ของ Window
  - **HKEY_CURRENT_CONFIG (HKCC):** Hw profile ปจบ. / Hw Profile ของเครื่องเราว่ามีอะไรบ้าง
  - โดยมีประเภทข้อมูลดังนี้ **REG_SZ:** String values / **REG_BINARY:** Boolean value / **REG_DWORD:** num > 32 bit or raw data
  - [กล่อง] CMD สร้าง script ไม่ได้ แต่ powershell ทำได้ (.ps1)
- **Config and Monitoring:**
  - **net command:** ใช้ตรวจสอบเครื่องเรา
  - **Windows Security:** **netstat -abno:** ดู all active TCP conn
  - **Event Viewer:** log ต่างๆ ที่เกิดขึ้น (ID) **4624:** user account success log in / **4625:** user ac failed to log in

> (อธิบายเพิ่ม) ADS = Alternate Data Streams ของ NTFS ซึ่งผู้โจมตีใช้ซ่อนข้อมูลได้ ตามมาตรฐาน REG_BINARY คือข้อมูล binary ดิบ ส่วน REG_DWORD คือเลขขนาด 32-bit (ชีทเขียนไว้ต่างจากนี้ ให้ยึดตามที่อาจารย์สอน) Event ID 4624 และ 4625 น่าจะออกสอบ

#### 11) Module 9: System and Endpoint Protection

- **endpoint** (ที่เรา protect) โดยเฉพาะ window เช่น config ปิด service ที่ไม่ได้ใช้ (NIST hardening) เราต้องทำ **harden** ทำให้ window secure ที่สุด (หา baseline ด้วย)
- **Host-based / Endpoint Security:**
  - **firewall**
  - **HIDS** (Host-intrusion detection system): มองเฉพาะเครื่องที่สำคัญ เพราะมันเก็บ behavior ตลอดเวลา ใช้ signature-based
  - **HIPS** (Host-intrusion prevention system) (ก.Detect มักใช้): behavior-based ตรวจดูว่ามี step 1,2,3 หลังจากนั้น 4 ดูเหตุการณ์ก่อนเกิดขึ้นจริง monitor และ collect
  - **EDR:** ทุกอย่างส่งศูนย์
  - **DLP** (Data loss prevention): monitor ว่า data เรารั่วไหลออกไปไหนได้บ้าง
  - **NGFW** (Next-generation firewall): สำรวจ nw traffic เป็น Layer 7 (application) firewall ทำได้มากกว่า firewall หลายอย่าง
- **IDS modes:**
  - **Signature-Based IDS:** ดูลักษณะเด่นที่เคยรู้จัก (Antivirus ต้องอัพ signature บ่อยๆ)
  - **Policy-based:** อาจมี White list หรือ rule เช่น sw ไหนไม่ใช้บ้าง port ไหนไม่ใช้บ้าง
  - **Anomaly-Based IDS:** มักใช้กับ nw, เครื่อง behavior ที่ไม่ปกติ (?)
  - **Hybrid IDS:** รวมกัน
  - [กล่อง] **Heuristics-based** (general features): ลักษณะทั่วไปของ malware
  - [กล่อง] **DMC Zone:** โซนที่มีพวก server service ให้คนนอกใช้บริการ
- **Host-Based Intrusion Prevention:** Window defender firewall / **TCP Wrapper:** ทำเป็น rule-based ด้วย Linux / **Firewall:** **iptable:** ฟรีใน Linux / **nftable:** ver หลัง iptable run เหมือน vm
- **Application Security:**
  - **Attack surface:** เราจะถูกโจมตีอย่างไรได้บ้าง (ลด attack surface → secure ↑)
  - **IoT:** พวกอุปกรณ์ใน smart home (resource น้อย)
  - **BYOD** (Bring Your Own Device): device ที่เราพกมาทำงาน เช่น มือถือ, iPad
  - **SANS Institute:** อธิบาย atk surface ไว้ 3 component → **Network, SW, Human Attack Surface**
- **Prevent:** **Block List:** ให้ทุกอย่างผ่านเลย ยกเว้นอันนี้ / **Allow List** (ส่วนใหญ่ใช้): ไม่ permission อะไรเลย ค่อยมาเจาะจงว่าให้อะไรบ้าง
- **System-Based Sandboxing:** ตั้ง com or vm ตัวนึงเพื่อ analysis sw ที่น่าสงสัย (?)

> (อธิบายเพิ่ม) "DMC Zone" ในชีทคือ **DMZ (Demilitarized Zone)** และ "Anormaly" คือ Anomaly ความต่างระหว่าง IDS กับ IPS: IDS ตรวจจับแล้วแจ้งเตือนอย่างเดียว ส่วน IPS ตรวจจับแล้วบล็อกได้ด้วย (รายละเอียดอยู่ในชีท FN)

#### 12) Module 2: Securing Networking

- **Current State of Affairs:** อีก 1 atk surface คือ nw atk ซึ่ง atker นิยม
  - **Reason:** 1. ทำหยุด nw = availability หาย 2. loss data ถ้าไม่ encrypt 3. โดน compromise
  - "ต้องพยายาม maintain a secure nw ให้มั่นคงปลอดภัยไว้"
- **Vectors:** ช่องทางที่ atker ใช้ access nw ซึ่งมาจากทั้ง **inside** (เช่น พนง. รุนแรงกว่า outside), **outside** ซึ่งใช้ tools, tech มา mitigate threat ข้างใน
- **Data Loss:**
  - **Email/Social nwing** (most common vector): ส่งผิด, โดนดักจับ email
  - **Unencrypted Devices:** เช่น ข้อมูลใน BYOD ที่จะไม่ได้ encrypted
  - **Cloud Storage Devices:** weak config เช่น ใช้ Cloud รวมกับคนอื่น ก็ต้อง config ถ้า config ไม่ดีก็หลุดได้
  - **Removable Media:** พวก USB, Thumb drive เอามาทำให้ data loss ได้ พยายาม encourage (ส่งเสริม) ให้องค์กร disable USB
  - **Hard copy:** นึกถึง Information security เช่น ปริ้นออกมาแล้ว แต่วางกระดาษทิ้งไว้ (Where?) ปริ้นใหม่
  - **Improper Access Control** (ไม่เหมาะสม): อาจมี ก.crack password เข้าไป access เรื่องต่างๆ
- **Cybersecurity Tasks:** ป้องกันยังไง
  - **Checklist**
  - **Security awareness:** Threat actors พยายาม target ช่องโหว่ end-device จึงต้องมี Security Awareness
  - **Share responsibility:** ทุกคนมีส่วนในเรื่อง ค.ปลอดภัย
  - **Develop, Practice:** มีแผนรับมือ และต้องซ้อมให้ได้ตามแผน สรุปผลแผน อัพเดทแผนให้ up to date ตามข่าวได้ที่ CISA, NCSA, NCASM
  - [กล่อง] **Indicator of Attack (IOA):** ก่อนเกิดเหตุโจมตี จะมีอะไรเกิดขึ้นบ้าง พยายามอ่านไฟล์มั้ย ดูพฤติกรรมมัน

#### 13) Module 3: Attacking the Foundation (Atk ที่การทำงานพื้นฐานของสิ่งที่เราใช้)

- **IP PDU Details: IPv4 & IPv6:** อาจแก้ไขที่ checksum ยังไง router ก็ต้องตรวจ checksum ก็กิน resource ไป เป็น ก.DoS แบบนึง หรือแก้ TTL ให้สั้น
- **IP Vulnerabilities:** DoS, DDoS
  - **ICMP atk:** (ก.ping ไปทั้ง subnet หรือ host บางทีสร้าง DoS ได้)
  - **Address spoofing atk:** ปลอม IP ได้หลายแบบ เช่น IP addr, MAC addr เพราะ IP บอก identity เปลี่ยน Src ip addr เพื่อไม่ให้รู้ว่าเราเป็นใคร หรือเพื่อเป็นคนกลาง **MitM**
  - **Session hijacking:** พยายามแทรกตนเองหลัง Authen เรียบร้อยแล้ว
- **ICMP atk:**
  - **echo req & echo reply:** ping ซ้ำๆ แก้ด้วย firewall ก็ได้
  - **unreachable:** จริงๆ เข้าถึงได้ แต่ปลอม message กลับมาว่าเข้าไม่ถึง
  - **mask reply:** เหมือน subnet mask รู้ว่า nw ไหนเชื่อมต่อได้บ้าง พยายามทำ mapping
  - **redirect**, **router discovery**
- **Addr spoofing atk:**
  - **Non-blind spoofing:** monitor traffic ได้ ว่ามี host อะไรบ้าง แล้วก็จิ้มมาเปลี่ยนเป็น IP คนนั้น
  - **Blind spoofing:** traffic อาจ encrypt monitor ไม่ได้ เดาๆ เอา
- **TCP and UDP Vulnerabilities:**
  - **TCP:** Reliable delivery, Flow control, Stateful communication
    - **TCP SYN Flood:** พยายามโจมตีที่ memory (ท่วม)
    - **TCP reset:** ต้องการ terminate ก.สื่อสาร อาจปลอม src เพื่อส่ง seq num ให้ถูก แก้ flag ตัด ก.สื่อสาร
    - **TCP session hijacking:** ต้องรู้ Src มา spoof เดา seq ให้ถูก [อ่านไม่ออกบางส่วน]
  - **UDP:** เหมาะกับ real-time app, connectionless
    - **Lack of encryption:** ส่วนใหญ่เป็น unencrypted แอบดูข้อมูลได้
    - **Checksum:** modify checksum ให้ผิด ก.DoS
    - **UDP Flood atk:** udp เป็น connectionless ก็ไม่ต้องสนใจอะไร ใน nw ควรแก้ด้วย ก.fix protocol ในระบบได้บ้าง size packet เท่าไหร่ เพราะจุดประสงค์คือ uses bandwidth ให้หมด
    - [กล่อง] UDP เป็น Tool ที่มักใช้ทำ **reconnaissance** port ไหนเปิดปิด ถ้าเปิดก็รับ data ได้

> (อธิบายเพิ่ม) TCP SYN Flood ส่ง SYN ไปจำนวนมากโดยไม่ส่ง ACK กลับ จนตาราง half-open connection ของเซิร์ฟเวอร์เต็ม ซึ่งก็คือ "โจมตี memory" ตามที่ชีทเขียน

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| CIA Triad (ชีท: "Traid") | ความลับ ความถูกต้อง ความพร้อมใช้งาน | Confidentiality, Integrity, Availability |
| Vulnerability | จุดอ่อน ช่องโหว่ | A weakness that can be exploited |
| Exploit | การใช้ประโยชน์จากช่องโหว่ | Using a vulnerability to compromise a system |
| Threat / Threat Agent | ภัยคุกคาม / ผู้ลงมือ | Potential danger / the actor carrying it out |
| Risk | ความเสี่ยง เกิดเมื่อมี Threat + Asset + Vulnerability | Likelihood × impact of a threat exploiting a vulnerability |
| Asset | สิ่งที่มีค่า จับต้องได้หรือไม่ได้ | Anything of value to the organization |
| Exposure | การเปิดเผยที่ทำให้เกิดความเสี่ยง | Being open to potential loss |
| Control / Countermeasure / Safeguard | มาตรการ/การป้องกันเพื่อลดความเสี่ยง | Measures that mitigate risk |
| Fool-proof Security | ไม่มี security ใด 100% คนคือจุดอ่อนที่สุด | No security is 100% fool-proof |
| Cybersecurity Cube | 3 มิติ: CIA / Data States / Safeguards | McCumber cube model |
| Data in transit / at rest / in process | ข้อมูลระหว่างส่ง / ที่เก็บ / ระหว่างประมวลผล | The three data states |
| Homomorphic encryption (ชีท: "homopotit") | เข้ารหัสที่ยัง compute ได้ | Computation on encrypted data |
| APT | โจมตีแบบถาวร เงียบๆ ยาวนาน | Advanced Persistent Threat |
| Rootkit | ชุดเครื่องมือระดับ root ฝังกับ kernel | Toolkit giving hidden privileged access |
| RAT | เครื่องมือ remote สำหรับ backdoor | Remote Administrative Tool |
| IOC / IOA | ร่องรอยหลังถูกเจาะ / สัญญาณก่อน-ระหว่างโจมตี | Indicator of Compromise / of Attack |
| AIS, STIX, TAXII | ระบบ/รูปแบบ/ช่องทางแชร์ threat intel | Automated Indicator Sharing; structured threat info format; transport protocol |
| Social Engineering | โจมตีที่คน ไม่ใช่เทคโนโลยี | Manipulating people to divulge info |
| Pretexting / Quid pro quo | ปลอมตัว / แลกเปลี่ยนสิ่งของ | Fabricated scenario / something for something |
| Piggybacking / Tailgating | เกาะหลังเข้าไป / ตามเข้าไป | Unauthorized physical entry behind authorized person |
| Mantrap | ประตูสองชั้นกันการตามเข้า | Two-door access control vestibule |
| Virus / Worm / Trojan / Logic bomb | ต้องกระตุ้น / แพร่เอง / แฝงในโปรแกรมปกติ / รอเงื่อนไข | Malware types |
| DoS / DDoS | ทำให้ใช้บริการไม่ได้ / หลายเครื่อง (botnet) | (Distributed) Denial of Service |
| DNS cache poisoning | ทำให้ DNS cache ชี้ไป IP ปลอม | DNS spoofing |
| ARP Spoofing / MAC Flooding | ปลอม ARP / ทำ MAC table ใน switch เต็ม | Layer 2 attacks |
| MitM | แทรกกลางระหว่าง 2 ฝ่าย | Man-in-the-Middle |
| Zero-Day | ช่องโหว่ที่ยังไม่มีใครรู้/แก้ | Previously unknown vulnerability |
| Grayware / Smishing | แอปน่ารำคาญ / phishing ทาง SMS | Unwanted app / SMS phishing |
| Bluejacking / Bluesnarfing | ส่งข้อความผ่าน BT / ขโมยข้อมูลผ่าน BT | Bluetooth attacks |
| Encoding / Encryption / Hashing | แปลงรูปแบบไม่มี key / เข้ารหัสมี key / ทางเดียวขนาดคงที่ | Format conversion / confidentiality / integrity |
| Base64 / URL Encoding | แปลง binary เป็นตัวอักษร / แทนอักขระพิเศษด้วย %Hex | Encoding schemes |
| Symmetric / Asymmetric | key เดียวกัน / public-private key | Same key vs key pair |
| Key-space | จำนวน key ที่เป็นไปได้ทั้งหมด | Total number of possible keys |
| Cryptanalysis | เทคนิคถอดรหัสจากความรู้บางส่วน | Breaking ciphers |
| Kerckhoffs' Principle | algo เปิดเผยได้ ความลับอยู่ที่ key | Security depends only on the key |
| Security through obscurity | การซ่อน ไม่ใช่ security | Relying on secrecy of design |
| Block / Stream cipher | เข้ารหัสทีละ block / ทีละ bit-byte | Cipher processing modes |
| IV | ค่าสุ่มเริ่มต้น | Initialization Vector |
| One-Time Pad | key สุ่มจริงใช้ครั้งเดียว ใช้ XOR | Unbreakable cipher with truly random single-use key |
| Diffie-Hellman | แลกเปลี่ยน key ระหว่าง 2 ฝ่าย | Key exchange algorithm |
| Data Masking / Steganography | ปกปิดข้อมูล / ซ่อนข้อมูลในสื่ออื่น | Obscuring data |
| Salting / Rainbow table | เพิ่ม string สุ่มใน hash / ตารางไว้ crack hash | Hash hardening / precomputed hash table |
| PKI, CA, RA, OCSP | โครงสร้าง trust / ผู้ sign / ผู้ตรวจสอบ / เช็ค cert ถูกเพิกถอน | Public Key Infrastructure components |
| DV / OV / EV / IV cert | ระดับการตรวจสอบ TLS certificate | Domain/Organization/Extended/Individual Validation |
| Defense in depth | ป้องกันเป็นชั้นๆ | Layered security |
| Preventive/Detective/Corrective/Deterrent/Recovery/Compensating | หน้าที่ของ control | Control functionalities |
| SLE / ALE / ARO / EF / AV | สูตรวิเคราะห์ความเสี่ยงเชิงปริมาณ | SLE = AV×EF; ALE = SLE×ARO |
| Avoid/Reduce/Transfer/Accept | วิธีรับมือความเสี่ยง | Risk handling |
| BCP / DRP | แผนให้ธุรกิจไปต่อ / แผนกู้ระบบ IT | Business Continuity / Disaster Recovery Plan |
| HAL | ชั้นซ่อน hardware จาก kernel | Hardware Abstraction Layer |
| MFT / ADS | ตารางไฟล์ของ NTFS / stream ซ่อน metadata | Master File Table / Alternate Data Streams |
| Registry (HKCU, HKU, HKCR, HKLM, HKCC) | ฐานข้อมูล config ของ Windows | Windows configuration database hives |
| HIDS / HIPS / EDR / DLP / NGFW | เครื่องมือป้องกัน endpoint/nw | Host IDS/IPS, Endpoint Detection & Response, Data Loss Prevention, Next-Gen Firewall |
| Signature / Anomaly / Heuristic / Policy-based IDS | วิธีตรวจจับของ IDS | IDS detection modes |
| Attack surface | ช่องทางที่ถูกโจมตีได้ (Network, SW, Human) | Sum of attack vectors |
| Allow list / Block list | อนุญาตเฉพาะ / ห้ามเฉพาะ | Whitelist / blacklist |
| Sandboxing | รันของน่าสงสัยในเครื่องแยก | Isolated analysis environment |
| Attack vector | ช่องทางเข้าถึง nw (inside/outside) | Path used to access a network |
| Session hijacking | แทรกหลัง authen แล้ว | Taking over an authenticated session |
| Blind / Non-blind spoofing | ปลอมโดยดู traffic ไม่ได้ / ได้ | Spoofing with/without traffic visibility |
| TCP SYN Flood / TCP reset / UDP Flood | โจมตี TCP/UDP | Transport-layer attacks |

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | หมายเหตุ |
|---|---|---|
| Firewall / IDS / IPS | กรองและตรวจจับ pkt จากภายนอก | ใช้ใน Defending Against Atks |
| Load balancer | กระจาย workload ป้องกัน DoS | มี server > 1 |
| Mantrap | กัน Piggybacking | physical control |
| Window Defender / Window defender firewall | Malware protection / host-based firewall | Module 7, 9 |
| net command | ตรวจสอบเครื่อง Windows | Config and Monitoring |
| netstat -abno | ดู active TCP connection ทั้งหมด | Windows |
| Event Viewer | ดู log (ID 4624 สำเร็จ, 4625 ล้มเหลว) | Windows |
| PowerShell (.ps1) | เขียน script ได้ (CMD ทำไม่ได้) | ตามที่ชีทเขียน |
| Registry | เก็บ config ของ Windows | HKCU/HKU/HKCR/HKLM/HKCC |
| HIDS / HIPS / EDR / DLP / NGFW | ป้องกัน endpoint และ nw | Module 9 |
| TCP Wrapper | ควบคุม access แบบ rule-based บน Linux | Host-based |
| iptables / nftables | firewall ของ Linux | nftables เป็น version ใหม่กว่า |
| Antivirus | ใช้ signature-based (ต้องอัพเดทบ่อย) | IDS modes |
| Sandbox / VM | วิเคราะห์ sw ที่น่าสงสัย | System-Based Sandboxing |
| VPN / TLS | ใช้ TLS แทน VPN เป็น compensating control | Control Functionalities |
| Inventory checklist | กันอุปกรณ์ที่เปิดทิ้งไว้แล้วลืม | Threats to Devices |
| US-CERT, THAI-CERT, CVE, AIS (STIX/TAXII) | แหล่ง Threat Intelligence | Module 1 |
| CISA, NCSA, NCASM | ติดตามข่าว/แผนด้าน security | Cybersecurity Tasks |
| WordPress (ตัวอย่าง) | ตัวอย่างระบบเก่าที่ไปหา CVE มาโจมตี | Security Mindset |

### หัวข้อที่ชีทเน้น (น่าออกสอบ)

- **Risk = Threat ∩ Asset ∩ Vulnerability** (มีแผนภาพ Venn และคำว่า "Risk!" สีแดง) และประโยค "No security is 100% fool-proof / People คือจุดอ่อนที่สุด" (ตัวแดง)
- **"The key to good security is knowing your enemy."** และ "Mind You: improve ไม่ใช่ break it!" (ตัวแดง)
- **CIA Triad และ Data States**: transit / at rest / in process แต่ละสถานะได้ C, I, A จากอะไร (มีกล่องเน้น "เมื่อไหร่นึกถึง Security นึกถึง CIA")
- **Homomorphic encryption** (กล่องเขียว)
- **Share Responsibility บน Cloud**: SaaS/PaaS/IaaS (กล่องเขียว ตัวแดง)
- **Social Engineering tactics** ทั้งชุด รวมถึง Piggybacking ที่แก้ด้วย mantrap (ตัวแดง)
- **Virus "ต้องมีตัวกระตุ้น"** เทียบกับ Worm (ตัวแดง)
- **DoS: CPU/Memory, DoS vs DDoS (Botnet + Controller)** (กล่องเขียว 2 กล่อง)
- **DNS cache poisoning** (ตัวแดง) และ Layer 2 attacks
- **WPA/WPA2 "NO.1"** (ตัวแดง)
- **Encoding vs Encryption vs Hashing**: "not secrecy", "No key requires", "requires a secret key", "fixed-length string", MD5 128-bit (32 char), SHA-1 160-bit (ตัวแดง)
- **Kerckhoffs' Principle** และ "Security through obscurity ไม่ใช่ security" (ตัวแดง)
- **Stream cipher ต้องใช้ XOR, key ไม่ควรใช้ซ้ำ** และ **One-Time Pad: Ciphertext = plaintext XOR pad, pseudorandom** (ตัวแดงและกล่องเขียว)
- **สูตรนับ key: Symmetric N(N−1)/2 เทียบกับ Asymmetric 2N** และขั้นต่ำ 128 bit (กรอบเส้นประแดง)
- **Public key encrypt = confidentiality / Private key encrypt = authentication** และ "hash ให้ integrity แต่ไม่ให้ authen" (ตัวแดง)
- **SLE = AV × EF, ALE = SLE × ARO** (กรอบเส้นประแดง)
- **Monitor risk "สำคัญที่สุด!"** และ prioritized set of controls (ตัวแดง)
- **BCP > DRP, เน้น Availability** (เส้นแดงคั่น)
- **Event ID 4624/4625** และ netstat -abno (ตัวแดง (ID))
- **ไฟล์ซิสเต็ม (exFAT/HFS+/EXT/NTFS), MFT, Boot Process (BIOS vs UEFI)** (ตัวแดง และกรอบแดงรอบแผนภาพ boot)
- **Signature-Based IDS ต้องอัพ signature บ่อย, Allow List (ส่วนใหญ่ใช้)** (ตัวแดง)
- **Email/Social networking = most common vector** ของ Data Loss (ตัวแดง)
- **IOA** (กล่องเขียว) และ UDP ใช้ทำ reconnaissance (กล่องเขียว)

---

## Cheat-Sheet_Part2.pdf

### ภาพรวม

ชีทปลายภาค 2 หน้า A4 รูปแบบเดียวกับ MID (3 คอลัมน์ต่อหน้า อ่านบนลงล่าง ซ้ายไปขวา) หน้า 2 เขียนแน่นกว่าหน้า 1 มาก (ตัวเล็ก ระยะบรรทัดประมาณครึ่งหนึ่ง)

- **หน้า 1:** Module 5 Wireless Network Communication (WLAN modes, BSS/ESS, 802.11 vs 802.3, CSMA/CA, AP association, Discover modes, WLC/LWAP, WLAN Threats, Secure WLANs, 802.11 authentication, RADIUS ports) → Module 6 Network Security Infrastructure (Firewalls, Security architectures/DMZ/ZPF, Firewall types, IDS/IPS, ACL, SNMP, NetFlow, Port Mirroring, Syslog, NTP) → Module 11 Understanding Defense (Asset management, Asset lifecycle, Identify vulnerabilities/threats, Security Onion/Artichoke, Defense-in-depth strategies, Configuration/Log management, Policies & Compliance) → Module 13 Access Control (Physical/Logical/Administrative, AAA, MFA, FIM vs SSO, Zero Trust, DAC/MAC/RBAC/ABAC, Account management, Authen protocols)
- **หน้า 2:** Module 12 System and NW Defense (Physical security, Application development/secure coding, NW hardening, Wireless/Mobile hardening, Resilience/Redundancy, Power, Embedded/SCADA) → Cyber-Ops Part 1 (SOC, Tiers, SIEM/SOAR, SLA) → Cyber-Ops Part 2 (Attack types, Threat Intelligence, STIX/TAXII, Incident Response/Handling, Cyber Kill Chain, Diamond Model, CSIRT/CERT, NIST IR Life Cycle) → Digital Forensics (Cybersecurity vs Cybercrime, Fields, Examination steps, Acquisition) → Module 17 Cloud Security (Virtualization, Container, VDI, Cloud models, Fog/Edge, Top threats, Domains, Shared Responsibility, Protecting VMs) → Web Application Security & OWASP (Top 10 2021→2025, A01–A10 Prevention, CWE vs CVE, SQL Injection)

### เนื้อหาในชีท (ถอดความ)

#### 1) Module 5: Wireless Network Communication

- **Wireless Communications:** **Pros:** เคลื่อนย้ายสะดวก (mobility) / **Cons:** noise รบกวนง่ายกว่า (ลดทอน eff ใน ก.ส่งข้อมูล) เป็น **half-duplex** (แทนที่จะเป็น full-duplex ← speed มากกว่า half แต่ half speed เหลือครึ่งนึง), อาจโดน MitM ง่ายกว่า
- **WLAN Operations mode:**
  - **Infrastructure:** AP conn wireless clients to wired distribution system.
  - **Ad hoc mode:** คุยกันโดยไม่มี AP (P2P)
  - **Tethering:** ใช้อุปกรณ์แชร์เน็ต
  - **The BSS** (Basic Service Set): หรือคือ SSID จริงๆ เป็น ID แต่เราตั้งเป็นชื่อให้คนรู้จัก ถ้าอยู่คนละ SSID จะคุยกันไม่ได้
  - **The ESS** (Extended Service Set) (Infrastructure mode) (คนละ SSID): ทำให้คนละ service ที่ต่างกันคุยกันได้ผ่านอุปกรณ์ช่วยเหลืออย่างนี้
- **Wireless vs. Wired LANs:**

| Characteristic | 802.11 Wireless LAN | 802.3 Wired Ethernet LANs |
|---|---|---|
| Physical Layer | radio frequency (RF) | physical cables |
| Media Access (ก.เข้าถึง Media) | collision **avoidance** — CSMA/CA | collision **detection** — CSMA/CD |
| Availability | anyone with a wireless NIC in range of an access point | physical cable connection required |
| Signal Interference | yes | minimal |
| Regulation | different regulations by country (ไทย = กสทช.) | IEEE standard dictates |

- **Career** (Carrier): ช่องทางที่เราใช้งาน, **sense:** รู้สึก/ตรวจจับ (CS: คอยฟัง wave), **MA** = Multiple Access
- **802.11 Frame Structure** (ภาพ: Header | Payload | FCS): เป็นมาตรฐาน ใน frame มี header เอาไว้บอกข้อมูลเบื้องต้นใน ก.สื่อสาร มี **FCS** (Tailing) ส่วนใหญ่ใช้บอก error
- **CSMA/CA:**
  1. **Listen:** มีใครใช้อยู่มั้ย
  2. **RTS** (Request To Send): ส่งไป AP / ถ้าไม่ได้ CTS กลับ = อาจจะชนกัน (อาจต้องรอเป็น expo time ต่อ) (ส่งใหม่ๆ)
  3. **CTS** (Clear To Send): AP ส่ง CTS กลับถ้ามันพร้อม
  4. **Transmit:** ส่งข้อมูล
  5. **Ack:** ส่งเสร็จ 1 ครั้งจะได้ ack แต่ละ frame กลับมา
- **Wireless Client and AP:**
  1. **Discover a wireless AP:** AP ส่งสัญญาณ **"Beacon Frame"** เพื่อบอกว่าฉันอยู่ตรงนี้นะ เป็นช่วงๆ
  2. **Authenticate AP:** เชื่อมต่อแล้วก็ ก.authen ถ้ามี ssid คุณมี password ด้วย authen ผ่าน
  3. **Associate AP:** สามารถสื่อสารข้อมูลกันได้
  - **สิ่งที่ต้องใช้:** **SSID:** รู้ว่า nw ไหนใช้ได้บ้าง / **Password:** ใช้ทำ authen
  - **Network mode:** AP อาจ support หลาย mode ใน 802.11a/b/g/**n/ac/ad** (ส่วนใหญ่ใช้ / ใหม่สุด)
  - **Security mode:** WEP, WPA, WPA2
  - **Channel setting:** bandwidth frequency ใน ก.ใช้งาน
- **Discover mode (Passive & Active):** Wireless clients conn to the AP using scanning (probing) process มีใครอยู่บ้างๆ มองจาก **มุม client** [กล่อง: โดยทั่วไปตามบ้านใช้ passive]
  - **Passive mode:** เราไม่ได้ไปรุกล้ำเขา เรารับรู้ได้เอง AP ส่ง Beacon ที่มีข้อมูล SSID, Support Standards (Network mode), Security mode — **Pros:** สะดวกสบาย / **Cons:** อาจโดน spoofing ได้ เช่น เอา AP แรงๆ มาวางใกล้ๆ ชื่อคล้ายๆ
  - **Active mode:** เรารุกล้ำเขา ต้องรู้ที่อยู่ AP, ส่ง probe ไปหาเขา เช่น ping — **Pros:** ได้ Access Control ง่าย, ปลอดภัย / **Cons:** ยุ่งยากขึ้น
- **AP, LWAP, WLC:**
  - **WLC** (Wireless LAN Controller): องค์กรใหญ่ๆ มี AP หลายตัว จึงมี WLC เป็นตัวกลาง เป็นตัวช่วย AP ที่เหลือไปเกาะ ต้องดู compatibility จากนั้น config ssid, access control ที่จุดศูนย์กลางได้
  - **LWAPs** (lightweight APs): เมื่อใช้ WLC, APs (ที่เกาะ) จะไม่ทำงานแบบ autonomously แต่ทำแค่ forward ไม่ตัดสินใจอย่างอื่น
- **WLAN Threats:**
  - **Interception of Data:** แอบขโมย data ง่ายกว่า วิธีแก้ๆ จึงควร **encrypted data**
  - **Wireless Intruders:** แก้ด้วย Authen + Author (↳ ทั้งตั้งให้ปลอดภัย, config ดี, up patch)
  - **DoS Atk:** กันยากสำหรับ wireless แก้ด้วยหาที่ตั้งดี, ก.ทำ hardening (ทำให้แข็งแกร่งขึ้น) ก.config หรือมี Power Supply สำรอง 2 แหล่ง ที่ดีก็เป็น ก.ทำ hardening อย่างนึง, DoS Atk อาจเป็นผลที่เกิดจาก
    - **Improperly configured devices:** Config ไม่ดี
    - **Intentionally (เจตนา) interfering (แทรกแซง):** Jam signal รบกวนสัญญาณ เช่น เอา Radio ที่แรงกว่าหรือไมโครเวฟไปตั้ง
    - **Accident interfering** (อาจจะไม่ได้ตั้งใจ)
  - **Rogue AP:** ตั้ง AP ปลอมๆ บางองค์กรมี policy ห้ามเปิด hotspot หรือแม้แต่ห้อง Server room ห้ามมี AP อื่นนอกจากที่กำหนด แก้ด้วย WLC, monitor ว่ามี AP ผิดปกติหรือมีใครแก้ config ตอนไหน
  - **MitM**
- **Secure WLANs:**
  - **SSID Cloaking:** ปกปิด AP และ SSID ของเรา ใน AP และ Wireless Router โดยทั่วไปจะ default ไว้ว่าเราจะ broadcast หรือไม่ (แต่ไม่สะดวก)
  - **MAC Address Filtering:** ทำ access control บางอันกำหนดว่า device ไหนใช้ได้บ้าง ต้อง register ให้เรียบร้อย
- **802.11 Original Authentication Methods:** เมื่อใช้ Authen mode ที่ปลอดภัย (WEP, WPA, WPA2, WPA3)
  - **Open system authentication** (เสี่ยงได้เสี่ยง (?)): no password, conn ได้เลย
  - **Shared key authentication:** **Personal mode:** ใช้ตามบ้าน ใช้รหัสร่วม / **Enterprise mode:** ใช้ server กลางเอาไว้ทำ Authen เช่น **Radius**
  - (Authentication, Authorization, Accounting) ↗ จดบันทึกว่าแต่ละคนทำอะไรบ้าง ตอนไหน อย่างไร เราเรียกว่า **AAA**, ควรทำ **Single sign on**
  - **Encryption mode:** **TKIP** (เก่า) / **AES**
  - **Authen in Enterprise:** Radius Server ใช้งาน **UDP port numbers:** Officially assigned port **1812** for Authen and **1813** for Accounting, but can also operate using ports **1645** and **1646** (ใช้เป็นคู่ๆ ถ้า 1812 กับ 1813 ถ้า 1645 กับ 1646)

> (อธิบายเพิ่ม) ที่ Wi-Fi ใช้ CSMA/CA แทน CSMA/CD เพราะเครื่อง wireless ฟังสัญญาณไปพร้อมกับส่งไม่ได้ จึงตรวจจับการชนไม่ได้ ต้องหลีกเลี่ยงการชนตั้งแต่แรกด้วย RTS/CTS และ ACK "Career" ในชีทคือ Carrier (CS = Carrier Sense) ส่วน SSID cloaking และ MAC filtering เป็นการป้องกันระดับพื้นฐานเท่านั้น

#### 2) Module 6: Network Security Infrastructure

- **Security Devices: Firewalls** (firewall มัก config per interface) (internal corporate nw กับ external nw): ป้องกัน nw atk, อยู่ที่จุดตรงระหว่าง 2 nw, firewall ควบคุมด้วย access control policy, **"เจาะรูและให้วิ่งผ่านเฉพาะสิ่งที่เราอนุญาตให้ผ่าน"**
  - **Benefits:** ป้องกัน exposure, สามารถเลือกแค่บาง protocol เท่านั้นที่ผ่านได้, block malicious data, reduce security management complexity
  - **Limitations:** misconfigured ส่งผลร้ายแรง เช่น **single point of failure**, โดนทะลุทะลวงได้ (เช่น tunneling) (เหมือน [อ่านไม่ออก]), nw อาจช้าลง
- **Common Security Architectures:**
  - **Private (nw) and Public (nw)** (ใช้เมื่อ firewall มี 2 ขาหรือ 2 interface): คนนอกห้ามเข้า เราเปิด conn ไปหาใครก็ได้ แต่ไม่ใช่ใครก็ได้มาเปิด conn กับเรา (คนนอก conn มาจะโดน firewall block) ถ้าวันนึงเราโดนคนนอก conn มาก็จะเป็น **IOA** (Indicator of Atk) ถ้าเราส่งข้อมูลกลับ = **IOC**
  - **Demilitarized Zone (DMZ)** (เขตปลอดทหาร) (ใช้เมื่อ firewall มี 3 interface): เอา server อาจจะเป็น DB server ได้รับ ก.ดูแลแต่ไม่เข้มงวด ยอมให้ public เข้ามาได้ แต่ไม่สามารถ conn ไป private ได้ (Private ดูแลเข้มงวด เป็นเครื่องที่พวกเราทำงาน)
  - **Zone-Based Policy Firewalls (ZPFs):** สร้าง policy แล้ว apply กับ group ของ interface ซึ่งใช้กับอุปกรณ์อื่นๆ ได้ด้วย เช่น router switch (Layer สูงๆ) ทำให้ง่ายต่อ ก.จัดการ จะ permit หรือ deny
- **Firewall Type:**
  - **Packet Filtering (Stateless) Firewall:** ดูเป็น per packet ไม่จำก่อนหน้า ดูที่ Layer 3 กับ 4 มาจาก IP, Port, Protocol อะไร ให้ผ่านมั้ย
  - **Stateful Firewall:** ต้องมี ก.สร้าง connection information maintained in a state table เพื่อให้รู้ว่าทำ… ดูที่ Layer 3 ถึง 5 (รู้ว่า) syn flood มั้ย เพราะมี ค.จำ
  - **Application Gateway Firewall** (Application Layer): ดูถึง Layer 7 ดู behavior ส่วนใหญ่เป็น sw เช่น ติดที่ host
  - **Next Generation Firewalls (NGFW):** มีทั้ง IDS, IPS, VPN รวมกันมา beyond stateful firewall ทำได้ทุกอย่าง ง่าย ตัวเดียวจบ แต่ถ้าเสียก็คือ single point of failure
  - **Host-based (server and personal) firewall:** (ลงที่เครื่อง) [อ่านไม่ออกบางส่วน]
  - **Transparent firewall:** ทำหน้าที่เสมือน **"สะพาน"** ที่มองไม่เห็นใน nw ทำงานใน **Layer 2**
  - **Hybrid firewall**
- **Intrusion Prevention and Detection Devices:** พวก IPS, IDS ในเชิงเทคนิคเราจะเรียกว่า **"sensor"** อาจเป็น sw ใน router, เป็น device specifically เช่น IPS IDS, หรือ nw module
  - IPS, IDS ส่วนใหญ่ base on **signatures** ใน ก.detect เช่น hash, รูปแบบ ก.[อ่านไม่ออก] — packet เดียวรู้เลย → (**single-packet**) / **composite patterns** (**multi-packet**) โดยทั้งคู่มีทั้ง atomic pattern และ composite
  - **IDS:** มักต่อแบบ **"Passive Mode"** (ลด latency ด้วย เพราะ… แต่รู้ตัวตอนที่มันเกิดขึ้นแล้ว (?)) มักต่อแบบขนาน แยก ไม่ขวางการจราจร มันตามดูหลังได้
  - **IPS:** ต่อแบบ **"Inline"** (ข้อเสีย: ทำให้ nw ช้าลง, ถ้ามันพังก็ซวย) ต้องทำงานทันที จะได้บอก firewall ให้ block ทัน
- **Types of IPS:**
  - **Host-based IPS (HIPS)** (เช่น server บางตัว): เป็น sw ลงบนเครื่อง มักลงที่เครื่องสำคัญๆ ดูถึง Layer 7 ดู behavior, ค่อนข้างหนัก ลงแล้วเครื่องช้า, OS dependent (บางตัวเฉพาะ Linux)
  - **Network-based IPS:** เป็น appliance box ทำงานเฉพาะ ราคาแพง
  - [กล่อง] IPS และ IDS **วางหลัง firewall** ทั้งหมด
  - **Open Source NIDS/IPS:** Snort, Suricata, Zeek, Security Onion, OSSEC
- **Security Services:**
  - **Traffic Control with ACLs:** **Access Control List (ACL)** เป็น series of command ว่าจะเปิดหรือไม่เปิด เอาไว้จัด ก.packet ส่วนใหญ่ข้อมูลอยู่ใน header ใช้เพื่อ limit traffic, ทำ flow control, ทำ filter traffic มี 2 Type
    - **Standard ACLs:** มองเฉพาะ src IPv4 [โน้ตแดงตัวเล็กอ่านไม่ออก]
    - **Extended ACLs:** ดูทั้ง src IPv4, Protocol, Dest IPv4, …
  - **SNMP** (Simple Network Management Protocol): เครื่องมือใน ก.ทำ Monitoring และ manage device ต่างๆ (manage nw performance) มี 2 ส่วนหลัก **SNMP manager**, **SNMP agents:** ใน agent แต่ละตัวจะมี **MIB** (Management Information Base) (แต่ละ device มี MIB ไม่เหมือนกัน) เป็น DB เก็บข้อมูลต่างๆ ของอุปกรณ์นั้นๆ ไว้ให้ manager เรียกดูได้
  - **NetFlow:** ในตอนที่เรา monitoring หรือตรวจสอบ ค.ผิดพลาดต่างๆ basic สุดเราดูระดับ packet Level (แต่มันเยอะ), NetFlow ใช้สถิติ (Src เดียวกัน Dest เดียวกัน กลุ่มเดียวกัน) (ใช้ 5 feature) | หาตัวแทน sample ของแต่ละกลุ่ม
  - **Port Mirroring** (SPAN Port / Network Tap): หรือแบบ Passive ใน IDS โดย make duplicate copies of traffic
  - **Syslog Server:** ก.เก็บ log ต่างๆ ของ server ใช้ **UDP port 514**
  - **NTP** (Network Time Protocol) (operate on **port 123**): อุปกรณ์ต่างๆ (เน้นถึง Timeline) มักถูก set ไปหา NTP server ตัวเดียวในองค์กร เพื่อให้เวลาตรงกัน ถ้าเวลาไม่ตรงกันจะหา ค.สัมพันธ์ของเหตุการณ์ไม่ได้
    - **Stratum 0:** authoritative time sources คนที่จับเวลาเริ่มต้น ส่วนใหญ่มาจากดาวเทียม
    - **Stratum 1:** Server ดึงเวลาจาก Stratum 0 มาอีกที (เวลาไม่เท่ากัน ต้องเหลื่อมน้อยมาก)
    - **Stratum 2:** Server ดึงข้อมูลจาก Stratum 1 ก็จะคลาดเคลื่อนเพิ่มขึ้น
  - **AAA**
  - **VPN:** split tunnel VPN / Full tunnel VPN

> (อธิบายเพิ่ม) สรุป firewall ตาม Layer ที่ชีทให้ไว้: Stateless ดู L3–4, Stateful ดู L3–5, Application Gateway ดูถึง L7, Transparent ทำงานที่ L2 ส่วน NetFlow ใช้ 5-tuple ในการจัดกลุ่ม flow คือ src IP, dst IP, src port, dst port และ protocol

#### 3) Module 11: Understanding Defense

- **Defense-in-Depth:**
  - **Identify Assets:** สิ่งแรกใน ก.ป้องกัน system คือรู้ว่าเรามี **"Atk surface"** (ช่องทางที่ผู้ไม่หวังดีสามารถใช้โจมตีระบบได้) อะไรบ้าง ในองค์กรเล็กๆ ก็ง่าย องค์กรใหญ่ยาก สิ่งแรกที่ทำคือ **"Asset Management"** Identify ให้ได้ว่าเรามี asset อะไรบ้าง และทำ **"Inventory checking"** พิจารณาว่าอุปกรณ์เหล่านั้นมี ค.เสี่ยงแค่ไหน สิ่งที่ควรทำเป็นไปตาม policy หรือ procedures ที่กำหนดไหม ในแต่ละปีควรประเมินว่า… (ปีนี้อาจจะลด) เดิมอย่างไร access อย่างไร ปีหน้าไม่แน่ว่า…
  - **Asset Classification:** อุปกรณ์ไหนมี ค.สำคัญกับระบบอย่างไร อันไหน critical จะได้ prioritize หรือ classify ได้ว่าใครต้องได้รับ ก.protect มากน้อย โดยจะทำ **"labeling"** (เช่น เลขครุภัณฑ์) เพื่อจดจำ ทำได้ทั้ง data และ hw
    - **Step1:** จัด ก.ว่า asset ต่างๆ เป็น category ไหน เช่น Information, sw, Physical, Service
    - **Step2:** (accountability / ค.รับผิดชอบ) เป็นของใคร ทั้ง Information, application sw
    - **Step3:** ตั้ง **criteria** เช่น confidentiality, Value, Time, Access Right (ใครทำลายได้บ้าง), Destruction
    - **Step4:** สร้าง **classification schema** ในองค์กรต้องใช้ pattern เดียวกันใน ก.classify
  - **Asset Standardization:** ทุกอย่างเป็น Standard (จัด ก.ง่ายขึ้น) (Compatibility และ Support) ↗ vendor เดิมแล้วก็ซื้อตามเลย รวมถึงกฎระเบียบ ก.หาทรัพย์สิน เช่น Hw ต้องระบุชัดเจนว่าเจ้าไหน เช่น nw trust cisco ใช้ cisco หมด (ส่วนใหญ่เป็นอยู่ใน policy)
  - **Asset Lifecycle Stage:**
    - **Procurement:** จัดซื้อจัดหา มีถึง Supply chain ใครเป็น dealer ให้เรา [อ่านไม่ออกบางส่วน] ได้มาแล้วทำ inventory
    - **Deployment:** ติดตั้งเอามาใช้งาน ตอนติดตั้งต้องมีกฎระเบียบชัดเจน Test แล้ว ติด tag barcode ต่างๆ (The asset moves from inventory to in-use)
    - **Utilization** (The longest stage): ใช้งาน ต้องเช็คเรื่อง Upgrades, patch fixes, new license (ครบทุกตัวมั้ย) (หมดอายุเมื่อไหร่), เก็บ log ไว้ใช้ audit มั้ย
    - **Maintenance:** ดูแลรักษาอุปกรณ์ให้ใช้งานได้ ตรงไหนเสีย…
    - **Disposal:** เอาออกจาก ก.ใช้งาน ต้องมี procedure บอกว่าเอาออกแล้วต้องทำอะไรบ้าง เช่น hw เก็บ data ที่สำคัญ format อย่างไร
    - [กล่อง] อันไหนไม่ใช้ให้เอาออก **ลด Attack Surface**
  - **Identify Vulnerabilities:** ถ้าเป็น hw, OS อาจใช้ Tool ใน ก.ทำ **VA scan**, เราจะรู้ช่องโหว่ได้ยังไง? (จะระบุ Threats ได้ยังไง) ตั้งคำถาม 1. ระบบอาจมีช่องโหว่อะไรบ้าง 2. ใครบ้างที่จะ exploit ช่องโหว่เพื่อ access assets 3. what are the consequence if system vulnerabilities are exploited, and assets are lost?
  - **Identify Threats:** (ภาพ: Internet → R1 → Firewall → R2 → LAN 1)
    - **The first line of defense** (Edge Router R1): ด่านแรก
    - **The second line of defense** (Firewall)
    - [กล่อง] ในแต่ละ Layer ก็ช่วยกันทำให้ arch สมบูรณ์ขึ้น อันนึงพังต้องไม่กระทบอีกอัน → **"Safeguard"**
  - **The Security Onion and The Security Artichoke:**
    - **Security Onion:** ก่อนถึง asset ตรงกลางต้องผ่านแต่ละชั้นของเปลือก ต้องผ่าน 100% ทั้งหมด
    - **Security Artichoke:** ไม่ต้องผ่านทุกอันก็ได้ ผ่านบางอันก็ถึงตัวเป้าเลย บางทีก็ถือมือถือเดินผ่านมาก็ต่อ wifi ได้แล้ว โดยเฉพาะใน mobile
- **Defense in Depth Strategies:**
  - **Layering** (create barrier of multiple defenses): ทำงานต่างๆ ให้เป็น Layer (ไม่ใช่เข้าชั้นแรกแล้วทำได้ทุกอย่าง)
  - **Limiting** (limiting access to data): reduce the possibility of a security threat ← the level of access required to do their job.
  - **Diversity:** The layers must be **different** เช่น ใช้ firewall 3 ตัวเจ้าเดียวกัน ผ่านอันนึงก็ผ่านทั้งหมด (config เดียวกันหมด อาจจะผ่านทั้งหมด)
  - **Obscurity:** ก.ปกปิด ต้องไม่บอกว่าใช้เจ้าไหน และ search หาต้องไม่เจอ (ข้อมูลโครงสร้าง nw ด้วย) (config ไม่ให้โชว์ข้อมูลเหล่านี้)
  - **Simplicity:** ค.ซับซ้อนไม่ทำให้ secure ขึ้น (แต่ need security requirement) ต้องพยายาม **"Keep it Simple"** ถ้ามัน Simple จะ hardening หรือ maintain ก็ง่าย
- **Cybersecurity Operations Management:**
  - **Configuration Management:** จัด ก.config ให้เป็น standard เดียวกันทั้งหมด ทั้ง nw, server, application โดยทำ identifying, controlling, auditing, monitoring จนได้ **"baseline"** เช่น คนเรามักใช้ server ใช้งานที่ประมาณ 60–70% ต้อง monitoring ถ้าโดน burst 80% ต้องระวัง พวก baseline config ที่ใช้ทำให้ระบบเสถียร (มีหลายแบบทั้ง OS, switch hardening template) เป็นแนวทางเดียวกันเรียกว่า **"Template"** ต้องมั่นใจว่าคนนึงทำ อีกคนทำต้องเหมือนกัน
  - **Log file:** ทำ log ว่าทำอะไร เกิดผิดพลาดตอนไหน log มี procedure ดังนี้ **Generating log file:** เก็บภายในเครื่องตัวเอง → **Transmitting log file:** อาจส่งมาที่ centraliz → **Storing log file** (reformat): เก็บ log ต่างๆ ก.เก็บอาจต้อง normaliz ให้เป็น standard เดียวกัน → **Analyzing log data** → **Disposing** (เช่น 3 ปีทำลาย): ทำลายทิ้ง ส่วนใหญ่มีกฎหมายเกี่ยวข้อง
  - **Operating System Logs** (เกิดจากเครื่องที่ให้บริการเรา จะมี log ของมันเองอยู่แล้ว): เปิด start เมื่อไหร่ ใครใช้บ้าง CPU เป็นยังไง จน.conn เป็นไง
  - **Application Security Logs:** Application Level ต้องบอก dev และปรึกษากฎหมายว่าต้องมี log อะไรบ้าง
- **Security Policies, Regulations, and Standards:**
  - **Business Policies** (ออกมาจาก C Level): ก่อนจะมี Tech **สำคัญสุด!** ต้องมี **policies** เวลา audit ตรวจสอบจะหา policies ก่อน มักใช้ third-party ตรวจว่าเราทำตาม standard ที่เราใช้มั้ย สอดคล้องกับธุรกิจและกฎหมายมั้ย, Policies define standard of correct behavior โดย policies ที่ต้องมีได้แก่
    - **Company policies:** ดูภาพรวมทั้งองค์กร จัด ก.กับผู้จ้างและลูกจ้าง
    - **Employee policies:** ตอนสัมภาษณ์เสร็จแล้วต้องเซ็นยอมรับ
    - **Security policies** (expected behavior): ต้องมีทุกองค์กร ทุกคนต้องอ่าน ต้อง sign ซึ่งระบุ set of security objective
  - **Security Policies: Benefit:** 1. ตระหนักถึง security 2. คาดหวังว่าจะเป็นยังไง 3. ได้ consistency 4. ตอบสนองต่อกฎหมาย (?) 5. เป็นหลักให้ staff ยึด | เป็นเหมือน **"baseline"** ที่ทุกคนต้องทำ โดยมักจะมี Identification and authentication policy, Password policies, Acceptable Use Policy (AUP), Remote access policy, Network maintenance policy, Incident handling procedures
  - **BYOD Policies** (เป็นต้นเหตุ Security Artichoke): **Pros:** ก็ใช้ทำงานง่าย, ลดต้นทุน / **Cons:** device หาย ข้อมูลบริษัทเป็นยังไง ถ้าเราไม่มี sw ช่วย basic สุดต้องมี policy บอกว่าใช้ข้อมูลบริษัทใน device ต้องมี ค.รับผิดชอบ user ต้องรับผิดชอบนี้ๆ, ระบุ goal ชัดเจน (ใช้เพื่ออะไร) device ไหนเอาเข้าได้บ้าง, ระบุแนวทางป้องกันหาก device ถูก compromised.
  - **Regulatory and Standards Compliance:** ใน ก.ทำธุรกิจต้องมีกฎหมายประกอบ เราต้องเอากฎเหล่านั้นมา apply กับ policies ด้วยเพื่อให้บริการได้, **"code of ethics"** (เช่น isc2) เป็นเรื่องจริยธรรม

> (อธิบายเพิ่ม) ความต่างระหว่าง Onion กับ Artichoke: แบบ Onion ต้องเจาะผ่านทุกชั้นตามลำดับจึงถึงข้อมูล ส่วนแบบ Artichoke เกิดจาก BYOD/mobile ที่เปิดช่องให้ข้ามบางชั้นไปถึงข้อมูลได้เลย ผลคือการป้องกันแบบ perimeter อย่างเดียวไม่พอ

#### 4) Module 13: Access Control

- **Access Controls:**
  - **Physical Access Control:** สร้าง Barrier จริงๆ ขึ้นมาเพื่อกัน unauthorized เข้าถึง Physical Asset ได้ตรงๆ
  - **Logical Access Control:** are the hw and sw solutions used to manage access to resources and system. เพื่อ identification, AAA
  - **Administrative Access Controls:** ก.บริหารจัดการ มีทั้ง policies and procedures บังคับทุกส่วนขององค์กร Control unauthorized access.
    - **Policies** (มักไม่ละเอียด): are **statement** of intent มักบอกกว้างๆ ไม่บอกว่าต้องทำอย่างไร ซึ่งมักจะบอกว่าใน ก.ทำสิ่งนี้ให้อ้างอิง procedure เล่มนี้ (หรือ policy เล่มย่อยนี้ๆ)
    - **Procedure:** ขั้นตอนโดยละเอียดว่าทำอะไร แบบไหน อย่างไร
    - **Data Classification** (เป็นใน policy) (ขึ้นกับ context ด้วย) (จะต้อง classify ต้องมี ค.เข้าใจเชิงเทคนิคและ Domain Expert): based on its sensitivity.
    - **Security training:** educate employees.
    - **Reviews:** ต้องรีวิว policies ทุก…ปี
- **Authentication:** verifies ว่าเป็นคนๆ นั้นจริงมั้ยจาก **identity** ส่วนใหญ่ใช้ **Something they know** (เช่น password), **Something they have** (เช่น token, card), **Something they are** (เช่น fingerprint), ปจบ.ใช้ **two factor authentication**
- **Authorization**, **Accounting**
- **What is Identification:** อะไรก็ได้ที่ **unique** ที่สามารถใช้แทนคนนั้นหรือสิ่งนั้นได้
- **Federated Identity Management (FIM):** ช่วยๆ กันเป็น Multiparty, Multiple enterprise ให้ user ใช้ same identification credentials to gain access resource, สะดวก แต่ปัญหาคือ **"cascading"** (กระทบ 1 ที่ก็กระทบที่อื่นได้ (?)) (เช่น google)
  - [กล่อง] **FIM ≠ SSO** (Single sign-on) → SSO = same organization
- **Authentication Method:**
  - **What you know:** **"different password" for different systems** / Password ควร convert ให้เป็น type เดียว เช่น string, ASCII, unicode
  - **What you have** (หรือ OTP ก็ด้วย): Smart card, Security key fob
  - **What you are:** Biometric มี 2 type — **Physiological characteristics** (เช่น fingerprint, DNA, face, hand) / **Behavioral characteristics** (เช่น pattern of behavior, voice, ท่าทาง)
  - **Multi-Factor Authentication** (least 2 methods): ใช้มากกว่า 1 methods ใน ก.authen ซึ่งลด incidence of online identity theft ได้ ขโมยได้อย่างนึงก็ยังมี something u have
- **Authorization:** อะไรทำได้ไม่ได้ (read, copy, edit, create, delete) ในมุม data มัก set attribute ซึ่งมักมาพร้อม Authen โดยมีทั้ง Authen policy หรือ Group membership policy
- **Accountability** (ใครทำอะไร ที่ไหน อย่างไร change อะไรบ้าง): ใน ก.implement ต้องมี tech, policies, procedures, education
- **Access Control Concept:**
  - **Zero Trust Security** (ไม่เหมือน login ที่เรา login): ไม่เชื่อใครเลย ยอมให้ทำก็ต่อเมื่อพิสูจน์แล้วว่าใช่ ตรวจสอบทุกครั้งเมื่อทำอะไร
    - **Zero Trust for the Workforce:** ensure only the right users and secure device can access.
    - **Zero Trust for Workloads** (มีถึง API [อ่านไม่ออกบางส่วน]): สำหรับแรงงาน มุมมอง Cloud เป็นหลัก
    - **Zero Trust for the Workplace** (อุปกรณ์เครื่องปลอดภัยทางกายภาพต่อเน็ต มีสิทธิ์มั้ย): secure access for all devices.
- **Access Control Models:**
  - **The principle of least privilege:** ให้ privilege น้อยที่สุดเท่าที่เขาต้องการใน ก.ทำงานนั้นๆ
  - **DAC** (Discretionary AC) (จะให้ใครทำอะไรก็ได้ ขึ้นกับฉัน): ใครเป็นเจ้าของข้อมูล คนนั้นมีสิทธิ์ขาด
  - **MAC** (Mandatory AC) (ใช้ใน ก.ทหาร): **"เข้มงวดสุด"** ทุกอย่าง classify แล้ว แปะ label แล้ว ระบุชัดใคร access อะไรได้บ้าง
  - **RBAC** (Role-based AC): ใช้บ่อยในองค์กร มี hierarchy ใน ก.ทำงาน (ใช้ role ดูว่าทำอะไรได้)
  - **ABAC** (Attribute-based AC) (เช่น อายุเกิน 18 ปี access ได้): ขึ้นกับ attr ของ data ว่าใครทำอะไรได้บ้าง
  - **RBAC** (Rule-based AC): ใช้ใน nw เป็นหลัก
  - **TAC** (Time-based AC): เหมือน ABAC แต่เป็นเรื่องเวลา
- **Account Management** (มักมี policy เรียกว่า Privileged AC policy ระบุว่า account ระดับไหน… (?)): **Privileged account** มีสิทธิ์สูง ก.รั่วไหลจะส่งผลร้ายแรงมาก
  - **Account Types:** เช่น guest or administration / [กล่อง] account **ห้ามแชร์กัน** / [กล่อง] ถ้า emp ลาออกให้ **disable ไม่ลบ** disable ทันทีที่ลาออกวันนั้น
  - **Administrator / Default accounts:** มี ค.เสี่ยงมาก เพราะใครๆ ก็รู้ จึงมัก disable guest ไว้
  - **Privileged Accounts:** [กล่อง] ปจบ. privileged account น้อยๆ / ตรวจสอบและทำให้ secure เสมอ
  - **File Access Control**
- **Authen Management:** ทำยังไงให้ manage ก.authen ง่ายขึ้น — **SSO** (Single sign-on), **OAuth:** มีถึง Federated, **Password vault** (เช่น key, pass, token): ที่ไว้เก็บของสำคัญ หลายที่ต้อง authen
- **Authen Protocols and Technologies:** **EAP** (Extensible), **PAP** (Password), **CHAP** (Challenge Handshake), **802.1X**, **RADIUS**, **TACACS+**, **kerberos**

> (อธิบายเพิ่ม) ชีทใช้ตัวย่อ "RBAC" กับทั้ง Role-based และ Rule-based ให้แยกจากบริบท Role-based ให้สิทธิ์ตามตำแหน่งงาน ส่วน Rule-based ให้ตามกฎ เช่น ACL ใน network สิ่งที่ต้องจำคือ MAC เข้มงวดที่สุด (ทหาร) และ DAC ยืดหยุ่นที่สุด (เจ้าของข้อมูลตัดสินใจเอง)

#### 5) Module 12: System and NW Defense

- **Physical Security:** **Barricades or fencing** (แนวป้องกัน มีขอบเขตชัดเจน) / **Biometrics** (face, retina, fingerprint) (แพงสุด (?)) / **Surveillance:** กล้องวงจรปิด / **Guards** / **RFID** (Radio Frequency Identification) **and Wireless:** asset tag
- **Application Security — Application Development:**
  - **Developing (non-prod) and testing** (แล้วต้อง meet requirement ด้าน security): environment ไม่ค่อยมีข้อจำกัด ทำยังไงให้ func ทำงานได้ มี version control work in **"sandbox"** environment.
  - **Staging** (prod) (พท.จำกัดสิทธิ์ ดูแลควบคุมอย่างดีมากกว่าช่วง dev) / มี **QA and Production**
  - **Provisioning and Deprovisioning:** ก.เตรียมทรัพยากร สำหรับ create, update …
- **Security Coding Techniques:** ต้องมี ก.ประกาศ policies ก.เขียนโค้ด (เช่น มี change management)
  - **Normalization:** ทำให้เป็น standard เดียวกัน (เช่น ensure all str มี binary representations เหมือนกัน)
  - **Store Procedure** (ไม่ใช่ทุกคนทำได้): เป็นแค่ func เอาไป store ใน DBMS
  - **Obfuscation** (เช่น ลบ indent ทำให้อ่านยาก): hides original data with random characters or data
  - **Camouflage** (พราง): replace sensitive data ด้วย data ที่คล้ายของจริง
  - **Code reuse** (แต่ถ้าไม่ up to date อาจมี zero day): ไม่ต้องเขียนใหม่ นำที่ Design มาดีแล้ว กันช่องโหว่แล้ว
  - **SDKs** (SW development kits): ช่องโหว่จาก SDKs or third-party lib can potentially affect many app.
  - **Input Validation:** ใน com มี input, output เรา control input ได้ง่ายกว่า
  - **Validating Rules:** **format**, **range:** กัน logical error (เช่น อายุติดลบ…), **size**, **consistency:** เป็นเหมือนกันทั้งระบบ, **check digit**
  - **Integrity Checks:** checksum, Hash, Version Control
- **Managing Threats to Applications:** **Server and system downtime:** **BCP** (สำคัญกว่า เน้นธุรกิจ), **DRP** (เน้น IT) / **Unauthorized access…:** ทำ policies ให้ staff to ensure facilities are secure.
- **NW Hardening — Services and Protocols:** (เสิร์ช NIST hardening เรื่องที่ต้องการ ไม่ต้องจำ (?))
  - **NW and Routing Services:** เลือกใช้ protocol ที่ปลอดภัย ทำเท่าที่ require จะ mitigate ก็ได้ (?)
  - **DHCP, RIP, ICMP:** filter ICMP requests / **DNS, DNSSEC, NTP:** ควรได้เวลาเท่าๆ กัน
  - [กล่อง] พยายามใช้ Tool ที่ secure เช่น **SSH, Secure Copy (SCP)** / **Telnet ✗ No!**
- **NW Hardening — Segmentation:** ทำเป็นส่วนๆ จัด ก.ง่าย เวลาพังไม่กระทบคนอื่น
  - **VLANs** (Virtual LANs): เครื่องมือทำ nw segment (เช่น มี 1 switch จะมองเป็น 1 LAN เดียว 30 port อาจแบ่ง 10 port เป็น VLAN 1, … และเชื่อมต่อระหว่าง switch ได้) (ให้คุยกันเฉพาะกลุ่มที่อยากให้คุยกัน) ช่วยป้องกัน sensitive data
  - **Data is protected:** limit broadcast traffic (กัน DoS คนละกลุ่มได้)
  - **DMZ**
- **Hardening Wireless and Mobile:**
  - **Wireless Device Security:** (**WPS ควร disable** จะได้ไม่โดนเข้าโดยไม่ต้องรู้ pass กดปุ่มแล้วจะ set default key [อ่านไม่ออกบางส่วน]) เลือกใช้ที่ปลอดภัย เช่น WPA2, WPA3
  - **Authentication:** **Open system authen:** เสี่ยง / **Shared key authen** (พยายามใช้ข้อ 2)
  - **Communication Method:** Wi-Fi and Bluetooth, Infrared, **NFC** (Near-field communication): เช่น บัตร MRT [อ่านไม่ออกบางส่วน]
  - **Mobile Device Protections:** ห้ามลง sw ที่ไม่ได้มาจาก Trusted source ห้าม Jailbreaking, rooting, sideloading
- **Cybersecurity Resilience — High Availability (HA):**
  - **Eliminating Single point of failure** (ทางเลือกสำรองไปอีกทางหนึ่ง (?))
  - **Provide for Reliable Crossover:** มีทางไปมากกว่า 1 ทาง
  - **Detecting Failures**
  - [กล่อง] เช่น ใช้ gateway 2 ตัว แบบ **active-active** หรือแบบ **active-standby**
  - **N+1** (Mitigate เช่น มีตัวเพิ่ม พอเสียได้ หรือซื้อประกัน)
- **Redundancy:** ต้องมีสำรอง ถ้าไม่มีสำรองลองใช้ "Mitigate technique"
  - **RAID:** Mirroring, Striping, Parity
  - **Router Redundancy**
  - **Location Redundancy:** DR, DC (คล้าย DRP)
  - **Spanning Tree:** algo ใน ก.เช็คว่ามี loop ใน nw มั้ย (→ graph) เพื่อ disable สายใน loop ที่มี priority น้อยกว่า
  - **Synchronous Reputation:** ทำทันที / (Data Center) ถ้า DC มีปัญหา ข้อมูลก็มีที่ DR แล้วให้ user ใช้ DR แทน มักใช้แบบ **Asynchronous Reputation:** ทำเป็นช่วงๆ
  - **Point-in-Time Reputation** (เช่น copy ลง harddisk): มีของเก่าเหมือนเดิม … วัน
  - **System and Storage:** ทำเพื่อเชื่อถือได้มั้ย ไว้ใจได้มั้ย (?)
- **Data Backups:** **Frequency:** ขึ้นกับ ค.สำคัญ data / **Security:** protect backups with passwords. / **Validation:** ensure the integrity data. (copy ผิดหรือ copy ไม่ครบถ้วน)
- **Power** (ไฟฟ้า): มีไฟฟ้ามาจาก 2 แหล่งมั้ย ในองค์กรมี ups มั้ย
  - **Power Excess** (ไฟเกิน): **Surge** ไฟเยอะนานๆ / **Spike** ไฟเยอะแค่แป๊บ
  - **Power Loss:** **Fault** ไฟดับแป๊บๆ / **blackout** ดับยาว
  - **Power Degradation** (ไฟตก)
  - **HVAC** (Heating, Ventilation and Air Conditioning): มีผลต่อ server
- **Embedded and Specialized Systems:** มีผลกระทบต่อ ค.มั่นคง เช่น ในโรงงานอุตสาหกรรม เรียกว่า **"SCADA"** (นึกถึง **"Stuxnet"**) ทำงานกับ hw เฉพาะเจาะจง

> (อธิบายเพิ่ม) "Reputation" ในชีทคือ **Replication** โดย Synchronous replication เขียนข้อมูลไปที่ DR พร้อมกันทันที ส่วน Asynchronous จะส่งเป็นช่วงๆ และมีโอกาสข้อมูลล่าสุดหาย การพึ่งตัวกลางตัวเดียวคือ Single point of failure ส่วน N+1 คือมีอุปกรณ์สำรองเกินจำนวนที่ต้องใช้อย่างน้อย 1 ตัว

#### 6) Cyber-Ops Part 1: SOC

- **SOC:** เป็นศูนย์รวมใน ก.บริหารจัดการ จะมี 3 สิ่งสำคัญได้แก่ **"people", "process", "technology"** ทำหน้าที่ monitor และ improve (ทำให้ดีขึ้น) security โดย preventing, detecting, analyzing, responding to cybersecurity incidents.
- **Fighters in the War Against Cybercrime — Element of a SOC:** เป็นได้ทั้งบริษัทใหญ่ๆ และ security vendor
- **People in SOC:**
  - **Tier1 Alert Analyst** (ผู้ช่วย (?)): คนที่ monitor ทำงานเป็นกะ ตรวจสอบ incident หากเกินที่ทำไม่ได้ส่ง Tier2
  - **Tier2 Incident Responder:** deep investigate หาแนวทางแก้ไข ทำไม่ได้ส่งไป Tier3
  - **Tier3 Subject Matter Expert (SME)/Hunter:** คนที่เชี่ยวชาญด้านนั้นๆ เช่น window
  - **SOC Manager** (ไม่จำเป็นต้องเป็นคนที่เก่ง Technical ก็ได้): coordinator ประสานงานกับทีมต่างๆ หรือคุยกับลูกค้า
- **Technologies in SOC:**
  - **SIEM** (Security Information and Event Management): monitoring tool (เป็น passive ไม่ take action)
  - **SOAR:** ขั้นกว่าของ SIEM พบแล้วทำงานต่อได้
- **Security vs. Availability:** **SLA:** เช่น five nines (in a year.)
- **Secure endpoints:** windows, Linux — **Linux OS:** สำคัญมากในศูนย์ SOC

> (อธิบายเพิ่ม) five nines คือ availability 99.999% ซึ่งเท่ากับ downtime ประมาณ 5.26 นาทีต่อปี ความต่างที่ต้องจำ: SIEM รวบรวมและวิเคราะห์ log แล้วแจ้งเตือน ส่วน SOAR ตอบสนองต่อเหตุการณ์อัตโนมัติด้วย playbook

#### 7) Cyber-Ops Part 2: Principles of NW Sec

- **Atker and Their Tools: Cybersec Tasks:** develop awareness, report cybercrime to authorities (หน่วยงานที่รับผิดชอบ) เพื่อกัน ก.เกิดซ้ำ [อ่านไม่ออกบางส่วน]
- **Common Threats and Atks — Type of nw Atk:** กระบวน ก.ทั่วไปของ ก.atk
  - **Reconnaissance** (get information ของเป้าหมาย): ก.รู้จักเป้าหมาย อาจจะ ping, nmap สร้าง nw map เครื่องอะไรบ้าง
  - **Access:** พยายาม access
  - **Denial of Service:** พยายามทำลายเขา
- **Protecting the NW:**
  - **Threat Intelligence** (เช่น VirusTotal, Abuse.ch, AlienVault OTX, CrowdStrike, CERT, NCSC): information ที่ได้รับ ก.วิเคราะห์ เป็นประโยชน์แล้ว เพื่อให้คนป้องกันตัวได้
  - **CVE** (Apache ver. ไหนบ้าง (?)): เน้น Product ที่มีในท้องตลาด
  - **Communication Standards:** [กล่อง] **CTI: Cyber Threat Intelligence** / **STIX:** กำหนด specifications for exchanging CTI between organizations. / **TAXII:** ทำให้เกิด exchange กันจริงๆ
- **Incident Response and Handling:**
  - **"Incident Response"** (เช่น log analysis, Forensics, Network, Reversing): เชิงเทคนิค เกิดเหตุการณ์ขึ้นแล้ว จะจัด ก.กับมันยังไง
  - **"Incident Handling"** (เช่น logistics, coordination, communication, planning): คนที่คุมส่วนใหญ่เป็น incident handling
  - **Incident Response Models — Threat Hunting:** หาเหตุก่อน handle incident หรือดูแลระบบให้ดี จะต้อง **"รู้เขารู้เรา"**
  - **Cyber Kill Chain (7 Step):**
    1. Reconnaissance
    2. Weaponization
    3. Delivery
    4. Exploitation
    5. Installation
    6. Command & Control (CnC)
    7. Actions on Objectives
  - **Diamond Model:** ก.โจมตีบางอย่างมันวิ่งไปวิ่งกลับได้ (ภาพเพชร 4 มุม: **Adversary**: ผู้ประสงค์ร้าย, **Capability**: ค.สามารถ, **Infrastructure**, **Victim**)
- **Incident Handling: CSIRT** (Computer Security Incident Response Team): ทีมที่รวบรวมหลายทีมเข้าด้วยกัน ให้บริการใน ก.แก้ไขและให้ service และ function ต่อไปเพื่อ ค.ปลอดภัยของ assets รวมถึง **"proactive"** พยายามไม่ให้เกิด incident (เกิด incident แล้วอาจจะเริ่ม containment ไม่ให้ลุกลาม เช่น หยุด nw มันไว้)
  - **Types of CSIRTs:** Internal (เช่น รพ. ธนาคาร) / National / Coordination center (ทำงานร่วมกับหลายๆ CSIRTs) / Vendor team
  - **CERT** (Computer Emergency Response Team) (แต่ไม่ **respond**): provides security awareness, best practices, ข้อมูลช่องโหว่
  - [กล่อง] **NIST 800-61** Incident Handling Guide
- **NIST Incident Response Life Cycle:**
  1. **preparation:** สร้างและมี CSIRT และ trained
  2. **Detection and Analysis:** continuous monitoring
  3. **Containment, Eradication** (ลบมันออก), **Recovery**
  4. **Post-Incident Activities:** ทำ doc
  - [กล่อง] จะรับมือได้เร็วต้องทำ procedure

> (อธิบายเพิ่ม) Incident Response คืองานเทคนิค เช่น forensics และวิเคราะห์ log ส่วน Incident Handling คืองานประสานงาน การสื่อสาร และการวางแผน ซึ่ง CSIRT ทำทั้งสองอย่าง แต่ CERT ให้ข้อมูลและ best practice โดยไม่ลงมือตอบสนองต่อเหตุเอง

#### 8) Digital Forensics

- **Cybersecurity vs. Cybercrime:**

| | Cybersecurity | Cybercrime |
|---|---|---|
| Type | target ที่ hw และ sw (เช่น Malware, Web Atk) | target ที่บุคคล (เช่น online fraud, hate speech, identity theft) |
| Victim | บริษัท หน่วยงาน รัฐบาล | Families, individuals |
| Handling | Incident Resp…, Threat Hunting, PenTest, System Hardening | Investigation, (ทางกฎหมาย) |
| Involved agencies | National Cybersecurity Agency, CERT/CSIRT | Police, TCSD, Department of Special Investigation (DSI) กรมสอบสวนคดีพิเศษ |

  - [กล่อง] สิ่งที่ cybersec กับ cybercrime มีร่วมกันคือ Ex. Ransomware, Phishing / Handling: **"Digital Forensics"**, Threat Intelligence, Awareness Training
- **What is Digital Forensics?:** ก.ตรวจพิสูจน์พยานหลักฐานดิจิทัล คือกระบวน ก.ตรวจสอบข้อมูลและพยานวัตถุที่อยู่ในรูปสื่ออิเล็กทรอนิกส์ ซึ่งเกี่ยวข้องกับ ก.กระทำ ค.ผิดหรือ ก.โจมตีทาง cyber โดยใช้หลักวิทยาศาสตร์และกฎหมาย มี 3 ขั้นตอน
  - **Acquisition** (เก็บรวมพยานหลักฐาน): เก็บผิดดำเนินคดีไม่ได้
  - **Analysis**
  - **Report:** เป็น report แล้วเอายื่นศาล
  - [กล่อง] ก.โจมตีแบบ **Water hole atk** คือโจมตีแบบตามน้ำ (บ่อ) จุดเริ่มต้นสายน้ำ — เช่น เว็บที่คนเข้าเยอะ
- **Field of Digital Forensics:**
  - **Computer Forensics:** Windows, Linux, Mac, Memory Forensics, File System Analysis
  - **Mobile Device Forensics:** Android, iOS, **Chip-off:** เอาข้อมูลออกจาก Chip
  - **Network Forensics**, **Malware Forensics**, **Log Analysis**, **Cloud Forensics**, **Social Media Analysis**, **DB Forensics**
  - **Multimedia Forensics:** Video, Audio Forensics, Voice Identification
  - **Data Recovery:** File Carving, **Hard Disk Repairing**
- **Digital Evidence:** พยานหลักฐานดิจิทัล คือข้อมูลและพยานวัตถุที่อยู่ในรูปสื่ออิเล็กทรอนิกส์หรือสื่อบันทึกข้อมูลดิจิทัล ที่เกี่ยวข้องกับ ก.กระทำผิดหรือ ก.โจมตีทาง cyber
- **Examination** (ก.ตรวจสอบ):
  - **Readiness:** ก.เตรียม ค.พร้อม บุคคล เครื่องมือและทรัพยากรต่างๆ
    - **Human Resources:** Technical Officer (เก็บหลักฐาน), Examiner (ผู้ตรวจสอบ)
    - **Equipment — Hardware:** Harddisk, Flashdrive, workstation, Disk Cloning/Imaging Tool, **Mobile Forensics Tool Kit:** ชุดเครื่องมือดึงข้อมูลและวิเคราะห์มือถือ [อ่านไม่ออกบางส่วน], **writeblocker:** คัดลอก bit by bit, block by block
    - **Equipment — Software:** FTK, MacQuisition, IEF, VMware, Antivirus / FTK Imager, EnCase, X-Ways Forensics
  - **Evaluation:** ก.ประเมินสถานการณ์และทรัพยากรที่ต้องใช้ ต้องไปที่เกิดเหตุหรือ… [อ่านไม่ออกบางส่วน]
  - **Acquisition:** เก็บหลักฐาน สภาพที่… ต้องมีผู้เชี่ยวชาญระดับใด ทำสำเนา ตรวจสอบว่าถูก ครบถ้วน
    - **Live Acquisition:** เก็บข้อมูล RAM, Network, Temp, Cache, file cloning/imaging — [กล่อง] **ตอนเปิด ห้ามปิด** / [กล่อง] **ไม่ให้เครื่องเข้า Sleep mode**
    - **Dead Acquisition:** ควรทำสำเนา 2 copy — [กล่อง] **ห้ามเปิดเครื่อง** และต้อง **ดึงปลั๊ก** ห้ามปิดเครื่องปกติ
  - **Analysis:** [อ่านไม่ออกบางส่วน]
  - **Report: Review:** **Peer review:** ตรวจกันเอง / **Legal review** / **Technical review:** ผู้เชี่ยวชาญตรวจ / **Executive review and approve:** ผู้บริหารอนุมัติ

> (อธิบายเพิ่ม) Live acquisition ต้องเก็บข้อมูลที่หายไปเมื่อปิดเครื่อง (volatile) เช่น RAM ก่อน จึงห้ามปิดเครื่อง ส่วน Dead acquisition ให้ถอดปลั๊กแทนการ shutdown ปกติ เพราะการ shutdown จะไปเขียนทับข้อมูลบนดิสก์ write blocker ใช้กันไม่ให้หลักฐานถูกแก้ไขระหว่างทำสำเนา ส่วน "Water hole" ในชีทคือ **Watering hole attack**

#### 9) Module 17: Cloud Security

- **Virtualization and Cloud Computing:** **"Virtualization"** เป็น **key** ที่ทำให้เราเอาทรัพยากรมารวมกันได้ เกิดจาก ก.integrate physical → logical (มี 2 type)
  - **Virtual machines: "hypervisor"**
    - **Hardware** (**type I hypervisor**) [ตัวอย่างอ่านไม่ออก]
    - **Hosted** (**type II hypervisor**) virtualization: เรามี OS หลักอยู่ เป็น Host OS (ภาพ: Hardware → Host OS → Hypervisor → VM1, VM2 … VMn)
    - [อ่านไม่ออกบางส่วน] virtualization ใช้ใน cloud
  - **Container** (application): [อ่านไม่ออกบางส่วน] (เช่น ใน docker) (ทำให้ย้ายที่ได้) ปัญหาคือ **elevated privileges** … and its dependencies เป็นแค่ app แล้วบอกว่าอยากใช้ Lib อะไรบ้าง
  - **VDI** (Virtual Desktop Infrastructure) (end-device แค่ต่อ nw แล้วต่อ I/O พอ): มี server ตัวนึงเก็บ image ของ desktop ต่างๆ cpu, memory อยู่ตรงนั้นหมด
  - (ภาพ stack: On Premise / IaaS / PaaS / SaaS — Application, Data, Runtime, Middleware, OS, Virtualization, Servers, Storage, Networking แสดงว่าส่วนไหนเราจัดการเอง ส่วนไหน provider จัดการ) — "**XaaS**" (anything as a service)
- **Cloud-Based Technology:**
  - **Private Cloud:** สร้าง Cloud ขึ้นเอง
  - **Public Cloud Computing:** Cloud ที่ให้คนอื่นใช้ (เช่น google cloud, aws) ต้องการ ค.ปลอดภัย
  - **Hybrid Cloud:** hosted by a service provider [อ่านไม่ออกบางส่วน]
  - **Community Cloud:** อาจจะลงทุนร่วมกัน เช่น Bank ใช้ sw ตัวเดียวกัน ต้องใช้ทรัพยากรเยอะมาก องค์กรเดียวทำไม่ได้ แต่ไม่ Public / อยู่ระหว่าง Personal กับ Private Cloud ร่วมกันเพื่อแก้ปัญหา…
  - (computing power: cloud > fog > edge) (เป็น hierarchy)
  - **Fog and Edge Computing** (Slow to fast: Cloud > fog > edge): เวลาใช้งาน cloud บางทีต้องพึ่ง nw / **Fog:** อยู่ระหว่าง Cloud กับ end-device ใกล้กว่า Cloud / **Edge:** ใกล้ end-device ที่สุด (?)
- **Top Threat of Cloud Computing** (อาจใช้ cloud computing มหาศาลไปทำ DDoS): เรื่องของ sw และ data นอกจาก physical … อาจเป็น host malware หรือใช้ทำ DDoS
  - **Data breaches** (แบบ Watering hole)
  - **Cloud misconfiguration**
  - **Poor cloud security architecture strategy**
  - **Compromised account credentials**
  - **Insider Threat**
  - **Limited cloud usage visibility:** เรามักไม่ได้มองเห็น ก.ใช้ทรัพยากรทั้งหมดของ cloud
  - **Insecure sw UI or API:** เวลาเป็นข้อมูลบน cloud มักให้ service ผ่าน API ซึ่ง expose ช่องทาง atk ได้
- [กล่อง] Cloud แต่ละเจ้าจะต้องมีมาตรฐาน ให้ SOC (เชื่อมาตรฐาน)
- **The Domains of Cloud Security:** Cloud Computing Concept and Architecture / Cloud Governance / Legal Issues / … **Cloud Security Alliance (CSA)**, it promotes best practices to provide security
- **Cloud Infrastructure Security:**
  - **IAM** (Identity, Entitlement, and Access Management)
  - **Infrastructure Security:** มี 2 layers หลักๆ — **Physical** (เช่น CPU, memory) and **logical computing:** nw and storage are combined to create a cloud.
  - **virtual infrastructure:** user ทั้งหมดไม่สามารถเข้าถึง Physical ได้ ต้องเป็น **manage by a cloud user:** user หลายคนผ่านหน้า management แล้วก็จัด resource | ก.จัด ก.ต่างๆ ใน Cloud เป็น all logical (sw) ถ้า sw ไม่ดีก็อาจเกิด **bottlenecks** ได้, ก.จัด ก.nw จากศูนย์กลาง ต้อง config device ต่างๆ ก็เป็น **"SDN"** (Software-defined network)
- **Cloud Security Responsibility: "Shared Responsibility model"**

| Security Responsibility | On-premise | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Data | Client | Client | Client | Client |
| Endpoints | Client | Client | Client | Shared |
| Identity Management | Client | Client | Shared | Shared |
| Application | Client | Client | Shared | CSP |
| Network Control | Client | Client | Shared | CSP |
| Operating System | Client | Client | CSP | CSP |
| Physical Infrastructure | Client | CSP | CSP | CSP |

- **Other Cloud Infra Security Considerations:**
  - **Company Security Policies:** policies ต่างๆ ยอมรับมั้ย ขึ้น cloud แล้วยังใช้ policies เดิมได้มั้ย เป็นไปตามที่เราต้องการมั้ย มี 2 เรื่องที่ทำได้คือ 1. เปลี่ยน policies 2. หาเจ้าใหม่ให้เหมาะกับ policies (เช่น ใช้ IAM) (เช่น ทำ **Virtual Private Cloud (VPC)**)
  - **Layered Security:** Defense-in-Depth, Microsegmentation
  - **Cloud Application Sec** (เหมือน App Sec ใน Module 12)
- **Cloud data Sec — States of Data:**
  - **Data at rest** (DB ด้วย): เลือก Cloud ที่สนับสนุน encrypted data
  - **Data in transit:** using cryptography and hashing
  - **Data in process:** Cryptography, Hashing
- **Protecting VMs:** คอย patch, update, ติดตั้ง antimalware (ถ้า IaaS พวกนี้เราต้องทำเอง, PaaS เรามักเลือกใช้ เช่น OS ที่ patch แล้วของ AWS) แต่ต้องดูว่าเราทำงาน Level ไหน
  - **Plan subnet placement:** ก.สร้าง subnet ต่างๆ เราต้องเป็นคนทำ
  - **Disable unneeded ports and services**
  - **Enforce account management and policies:** (and create user accounts with best-practice account management policies) The OS in a VM has default user accounts. **Deactivate** any default user accounts
  - **Install host-based/sw firewall and IDS/IPS**
  - **Protecting VMs from VM Sprawl Atks:** เราสร้าง VMs มากเกินไป อาจจะเกิด 1. Management ไม่ดี สร้างมาใหม่ไม่ลบเครื่องเก่า ทำให้เปลือง resource (เหมือนแตกกิ่งก้านสาขา) 2. อาจถูก Atk sprawl มาเพิ่มโดยเราไม่รู้ ซึ่งตัวที่ sprawl อาจเป็นช่องโหว่

> (อธิบายเพิ่ม) อ่านตาราง Shared Responsibility ทีละแถวจาก On-premise ไปทาง SaaS: ยิ่งไปทางขวา CSP (Cloud Service Provider) ยิ่งรับผิดชอบมากขึ้น แต่ **Data เป็นความรับผิดชอบของ Client เสมอ** ไม่ว่าจะเป็น model ใด Type I hypervisor (bare-metal) รันบน hardware โดยตรง ส่วน Type II รันบน Host OS

#### 10) Web Application Security and OWASP

- **What is Web Application:** application program that is stored on a remote server โดยมี **browser** เป็น client (run ผ่าน browser) สามารถเปิดใช้งานได้ง่าย **"สะดวก"** ควบคุม version ง่าย (เป็นจุดอ่อนอันนึง)
  - [กล่อง] พฤติกรรม ก.โจมตีจะเปลี่ยนไป แต่ **idea จะเหมือนเดิม**
- **WWW in The Past — Static Documents** (เช่น เว็บแนะนำการท่องเที่ยว): ไม่ active มีแค่ data เป็น **"one-way"**, vulnerabilities อยู่ที่ server (โจมตี server เพราะไม่มี input) และ web **ไม่มี sensitive data**
- **To day:** **highly functional** เป็น **"two-way"** flow of information between the server and browser และ customize ให้เหมาะแต่ละ user (หมายความว่าต้องเก็บข้อมูล user) (มี Atk surface เพิ่ม) **เริ่มมี sensitive data** เก็บด้วย cookie หรือบน server แสดงว่าต้องมี input ต้องมีที่เก็บ data
- **Sensitive Data:** ใน ปจบ. security ถูก shift ขึ้นมากเรื่อยๆ จาก ค.ผิดพลาดของ hw, sw, [อ่านไม่ออก] ก.ป้องกันต่างๆ ปรับเปลี่ยนจนมันแข็งแกร่งขึ้นเรื่อยๆ ใน ปจบ. สิ่งที่กลายเป็นมูลค่าและมักถูกโจมตีไม่ใช่เรื่อง computing power แต่เป็นเรื่อง **"ก.ขโมย data"** (เราจึงควรเน้นที่ sensitive data)
- **OWASP** (The open Web Application Security Project): **"nonprofit foundation"** that works to improve the security of sw. Open source sw projects และมี **"local chapter"** (กลุ่ม OWASP ที่อยู่ในแต่ละประเทศ) (เริ่มต้นเพียงแค่ web app แต่ ปจบ.ขยายไปหลายสาย)
  - **OWASP ให้:** Tools, Resource, Community and Networking, Education & Training
  - **OWASP Flagship Projects:**
    - **Tool Projects:** **OWASP Juice Shop** (เป็น site ที่มีช่องโหว่): Security floor ของ Web app ให้ลองฝึกโจมตีได้ / **OWASP ZAP** (Zap Attack Proxy): เอาไว้ scan และ atk
    - **Documentation Projects:** **OWASP Top Ten:** บอก **ค.เสี่ยง (Risk)** ที่มักเกิดขึ้น (**ไม่ใช่ vulnerability**, impacts, likelihoods) / **OWASP Web Security Testing Guide:** Guideline ใน ก.ทำ Testing **ไม่ใช่ standard** แต่คนส่วนใหญ่ (Security Consult, PenTest, inhouse) มักใช้อันนี้
    - [กล่อง] เริ่มต้นจะตรวจตาม Top Ten ก่อน แล้วใช้ Testing guide เป็นตัวจับ เขาควรมีแบบไหน อะไรบ้าง
- **OWASP TOP 10 Web Application Security Risks:** The OWASP Top 10 is a standard **awareness** document for developers and web application security. เป็น ก.รวมมาจากแต่ละ chapter (**consensus**) ดูเป็น Trend ได้
  - [กล่อง] อะไรที่ใช้ Technical Skill ก.เจาะเชิง Technic จะยากขึ้น เราเรียนรู้และใช้ sw แก้
  - (ภาพเทียบ 2021 → 2025):

| 2021 | 2025 |
|---|---|
| A01:2021-Broken Access Control | A01:2025-Broken Access Control |
| A02:2021-Cryptographic Failures | A02:2025-Security Misconfiguration |
| A03:2021-Injection | A03:2025-Software Supply Chain Failures* **(New)** |
| A04:2021-Insecure Design | A04:2025-Cryptographic Failures |
| A05:2021-Security Misconfiguration | A05:2025-Injection |
| A06:2021-Vulnerable and Outdated Components | A06:2025-Insecure Design |
| A07:2021-Identification and Authentication Failures | A07:2025-Authentication Failures |
| A08:2021-Software and Data Integrity Failures | A08:2025-Software and Data Integrity Failures |
| A09:2021-Security Logging and Monitoring Failures* | A09:2025-Logging & Alerting Failures* |
| A10:2021-Server-Side Request Forgery (SSRF)* | A10:2025-Mishandling of Exceptional Conditions **(New)** |

  (\* From the Survey; ในภาพมีลูกศร A05:2021 → A02:2025, A06:2021 → A03:2025 และ SSRF ของ 2021 ถูกรวมเข้าไปใน A01:2025)

- **OWASP TOP 10 Audience** (ใครควรรู้บ้าง): Developers, Lead developers, Architectures, Framework developers, AppSec program management (เช่น CISOs, CTOs), AppSec professionals (consultancies, tools, vendors, trainers)
  - [กล่อง] OWASP จัดยังไง? พวกที่พบบ่อยที่สุด… เราควรตรวจสอบว่าจริงมั้ย ต้องวิเคราะห์
- **The Difference Between CWE and CVE:** OWASP จัดยังไง หลักๆ แล้วเป็น report ที่เกิดจากแต่ละ chapter ช่วยกันแชร์ มี 2 ตัวที่เอามาใช้ (measure)
  - **CWE** (Common Weakness Enumeration): ก.จัดอันดับ ก.แจกแจงว่า Weakness แบบนี้พบบ่อยแค่ไหน เป็นกลุ่มไหน เป็น ก.โจมตีที่เป็น common (เช่น XSS, Injection, Path Traversal)
  - **CVE** (Common Vulnerabilities and Exposures): เจาะจงว่า sw นี้ version นี้ มี vulnerabilities แบบนี้นะ
  - [กล่อง] ควร obfuscation sw หรือซ่อน log
  - [กล่อง] **MITRE** คือองค์กรที่ให้ข้อมูล security จนถึงกฎระเบียบ มี best practice มี standard ไหนใช้
- **A01:2021-Broken Access Control:** CWEs Mapped: พบ CWE ที่เกี่ยวกับกลุ่ม broken access control … อัน / Total Occurrences / Total CVEs / Avg Weighted Exploit / Avg Weighted Impact
  - **A01: Prevention and Mitigation:** **keep in mind! "deny by default":** ปิดให้หมด พิสูจน์ตัวตนให้ได้ก่อน / **re-use:** ทำมาแล้ว สมบูรณ์ดีแล้ว ก็ใช้ซ้ำ / **Disable directory listing** / **Rate limit API**
- **A02:2021-Cryptographic Failures** (ลืมหรือใช้อัลกอที่ไม่มีประสิทธิภาพ (?)) (หรือ hard coded passwords): Missing or ineffective: data at rest controls, TLS, configuration มักพบตอนทำ **"code reviews"**, ใน ก.atk จะไม่ atk ที่ cryptographic algo (เพราะต้องใช้ resource เยอะ) จะใช้วิธี steal keys, execute MitM atk, steal clear text data (เราควรเก็บ key ไว้ที่ไหน แค่ permission strong key (?))
  - [กล่อง] ใน DB มีทั้ง column encrypt หรือ DB ทั้งก้อน encrypt แต่จุดที่หลุดคือตอน process หรือ retrieved ต้อง decrypt เราจะโดนช่วงนั้นแหละ
  - **A02: Prevention and Mitigation:** ใช้ encryption, Make Sure to encrypt all **sensitive data** at rest, up-to-date, Don't store sensitive data **unnecessarily.**, Disable caching (ปจบ. data เป็นเรื่องที่โจมตีบ่อยสุด)
- **A03: Injection:** input data ที่ส่งมาไม่ดี (ฉีด)
  - **A03: Prevention and Mitigation:** **Validation**, **Sanitization:** ปรับเปลี่ยนให้อยู่ใน format ที่ต้องการ / [กล่อง] ใช้ framework/lib ช่วยจัด ก.input / Avoid displaying detailed error message. (เช่น SQL version 3.X.X ไม่ควรบอก… ไม่ควร!)
- **A04: Insecure Design:** ทำไม่ได้คิดถึง secure design แต่แรก (ก.คิดไว้ก่อนหน้า 1 step ของเรื่อง ค.ปลอดภัย) ก.แก้ทีหลังเสีย cost มาก ต้อง **Really shift left** ลองใช้ Threat model และ Test
  - **A04: Prevention and Mitigation:** "ไม่ค.รู้ (?)", ใช้ framework/lib of secure design patterns, ใช้ secure development lifecycle, Limit resource consumption
- **A05: Security Misconfiguration:** ส่วนนึงเพราะขาดบุคลากรที่เก่งในองค์กร สำคัญจริงๆ คือช่วงนี้ Cloud มาแรง และ Cloud ก็ต้อง config (ต้นเหตุจาก insecure design)
  - **A05: Prevention and Mitigation:** อย่าใช้หลาย platform มากเกินไป, uninstall unused
- **A06: Vulnerability and Outdated Components:** เช่น lib เก่าใช้มาก แต่บริษัทปิดไปแล้ว ต้องหาวิธีรับมือ เช่น หา lib อื่นมาใช้แทน
  - **A06: Prevention and Mitigation:** ใช้ components จาก **official sources**, Remove unused, Continuously inventory ว่าใช้ตัวไหนอยู่ อัพเดทหรือยัง, Ensure components are **up to date.**
- **A07: Identification and Authentication Failures:**
  - **A07: Prevention and Mitigation:** Multi factor authen, ใช้ IAM ใน Cloud, Limit or Increasingly delay failed login (กด pass ผิดกี่ครั้ง lock), strong password
- **A08: SW and Data Integrity Failures:** เกิดจาก sw ที่ **ไม่ Trust** / **Insecure Deserialization:**
  - **Serialization** (Stream of Bytes): แปลง obj data ให้กลายเป็น format that can be used for another purposed เช่น file or DB or NW or Memory
  - **Deserialization** (integrity check ๆ): (เช่น JSON data format convert back to Java Entity Class) converts serialized data back into objs the application can use.
  - **A08: Prevention and Mitigation:** ใช้ digital signatures, ใช้ trusted repositories, ตรวจสอบ
- **A09: Security Logging and Monitoring:** เราไม่รู้ว่าเราไม่ได้ log เป็น requirement ที่ต้องมี (ลองหา best practice ทำ log)
  - **A09: Prevention and Mitigation** (log มี format ที่ดีของมัน) (เช่น nw, ac log): ทำ log และมี log ครบทุกประเภทที่ควรมี, monitoring
- **A10: Server-Side Request Forgery (SSRF):** ฝากให้เขาทำให้ / Atker ผ่าน firewall มาได้ แต่ทำอะไรไม่ได้ server ไม่ trust คนนอก แต่ trust คนใน Atker ก็ฝากคนในส่งต่อให้ server ทำ
  - **A10: Prevention and Mitigation:** separate nw, deny by default, validate input

> (อธิบายเพิ่ม) CWE คือประเภทของจุดอ่อน เช่น "SQL Injection" เป็นหมวดหมู่กว้าง ส่วน CVE คือช่องโหว่ตัวจริงที่ระบุ product และ version และมีหมายเลขเฉพาะ เช่น CVE-ปี-เลข

#### 11) SQL Injection (SQLi)

- **Retrieving hidden data:**
  ```sql
  -- https://insecure-website.com/products?category=Gifts'--
  -- This results in the SQL query:
  SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
  ```
- **Subverting application logic:**
  ```sql
  -- This causes the application to perform the following query:
  SELECT * FROM users WHERE username = 'admin'--' AND password = 'foo'
  -- Which is equivalent to:
  SELECT * FROM users WHERE username = 'admin'
  ```
  (โน้ตในชีท: input = `admin'--`)
- **Bypassing a Login:**
  ```sql
  SELECT * FROM users WHERE username = '' OR 1=1--' AND password = 'foo'
  -- Which is equivalent to: SELECT * FROM users WHERE username = '' OR 1=1
  -- Which is equivalent to: SELECT * FROM users WHERE TURE
  ```
  (โน้ตในชีท: input = `'OR 1=1--` และวงกลมที่ `*` ว่าใส่เครื่องหมาย/คอลัมน์ได้เท่าที่ต้องการ (?))
- **Retrieving data from other DB table** (ใช้ **UNION** column have similar data types):
  ```sql
  SELECT 1, 2, City FROM Customers
  UNION
  SELECT 3, 4, City FROM Suppliers
  ORDER BY City;
  ```
  ```sql
  ' UNION SELECT NULL--
  ' UNION SELECT NULL, NULL--
  ' UNION SELECT NULL, NULL, NULL--
  ```
  บางทีมั่วๆ ออกมาให้ได้ (ไล่เพิ่ม NULL จนจำนวนคอลัมน์ตรง)
- [กล่อง] ถ้าพอรู้ว่า DB เป็น version ไหน หา info มัน หา CVE แล้วใช้ **metasploit**
- DB แต่ละชนิดมีลักษณะ query ที่ต่างกัน เช่น `SELECT @@version` จัดเลยเป็น Microsoft, MySQL, ใช้ `information_schema.tables` / `information_schema.columns` เพื่อดูได้
  ```sql
  SELECT * FROM information_schema.tables
  ```
- **Blind SQLi:** ก.ทดสอบว่ามันทำ injection ได้มั้ย ลองส่งไปก่อน ถ้ามัน take time กว่าจะ response กลับมา แสดงว่า injection ของเราอาจทำงานสำเร็จก็ได้ บางทีมันทำสำเร็จแต่แค่ไม่ response ให้เราเห็น เราอาจใช้วิธีอื่น (สมมติมีช่องโหว่ directory list) SELECT dump database user ให้กลายเป็น string แล้วไปไว้ใน directory ที่เรารู้ว่ามันใช้ path directory list ได้ แล้วค่อยไปเอาจาก directory list ที่เราฝากไว้ (ใช้หลายเทคนิค)

> (อธิบายเพิ่ม) `--` คือ comment ใน SQL ทำให้ส่วนที่เหลือของ query (เช่นการเช็ค password) ไม่ถูกรัน ส่วน `OR 1=1` ทำให้เงื่อนไขเป็นจริงเสมอ ("TURE" ในชีทคือ TRUE) UNION ใช้ได้ก็ต่อเมื่อจำนวนคอลัมน์และชนิดข้อมูลตรงกัน จึงต้องไล่เพิ่ม `NULL` ทีละตัวจนไม่ error วิธีป้องกันหลักคือ parameterized query/prepared statement ร่วมกับ validation ตามที่ A03 บอก

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Half-duplex | ส่งได้ทีละทาง ความเร็วเหลือครึ่ง | One direction at a time |
| Infrastructure / Ad hoc mode | ผ่าน AP / คุยกันตรงไม่มี AP (P2P) | WLAN topologies |
| Tethering | แชร์เน็ตจากอุปกรณ์ | Sharing a device's connection |
| BSS / ESS | กลุ่มบริการชุดเดียว (SSID) / ขยายหลาย BSS | Basic / Extended Service Set |
| SSID | ชื่อ/ID ของเครือข่ายไร้สาย | Service Set Identifier |
| CSMA/CA vs CSMA/CD | หลีกเลี่ยงการชน (Wi-Fi) / ตรวจจับการชน (Ethernet) | Collision avoidance vs detection |
| RTS / CTS / ACK | ขอส่ง / อนุญาตส่ง / ยืนยันรับ | Wi-Fi handshake frames |
| FCS | ส่วนท้าย frame ใช้ตรวจ error | Frame Check Sequence |
| Beacon Frame | สัญญาณประกาศตัวของ AP | AP advertisement frame |
| Passive / Active discovery | รอรับ beacon / ส่ง probe หา AP | Client scanning modes |
| WLC / LWAP | ตัวควบคุม AP กลาง / AP ที่แค่ forward | Wireless LAN Controller / Lightweight AP |
| Rogue AP | AP ปลอม/ไม่ได้รับอนุญาต | Unauthorized access point |
| SSID Cloaking / MAC filtering | ซ่อน SSID / อนุญาตเฉพาะ MAC ที่ลงทะเบียน | Basic WLAN protections |
| Open / Shared key authentication | ไม่มีรหัส / ใช้รหัส (Personal หรือ Enterprise) | 802.11 authentication methods |
| AAA | ยืนยันตัว / ให้สิทธิ์ / บันทึกการใช้งาน | Authentication, Authorization, Accounting |
| TKIP / AES | วิธีเข้ารหัส Wi-Fi แบบเก่า / แบบใหม่ | Wi-Fi encryption modes |
| RADIUS | server กลางทำ AAA (UDP 1812/1813, 1645/1646) | Remote Authentication Dial-In User Service |
| DMZ | โซนกลางให้ public เข้าได้ แต่เข้า private ไม่ได้ | Demilitarized Zone |
| ZPF | firewall ที่ใช้ policy ตาม zone ของ interface | Zone-Based Policy Firewall |
| Stateless / Stateful firewall | ดูทีละ packet / จำ state ของ connection | Packet filtering vs state tracking |
| Application Gateway / NGFW / Transparent firewall | ดูถึง L7 / รวม IDS-IPS-VPN / ทำงานเป็นสะพาน L2 | Firewall types |
| Sensor | ชื่อเรียก IDS/IPS ในทางเทคนิค | IDS/IPS device |
| Passive mode / Inline mode | IDS ต่อขนาน / IPS ต่อขวางเส้นทาง | IDS vs IPS deployment |
| Atomic / Composite signature | single-packet / multi-packet | Signature types |
| HIPS / NIPS | IPS บนเครื่อง / IPS เป็นอุปกรณ์ในเครือข่าย | Host-based / Network-based IPS |
| ACL (Standard / Extended) | รายการกฎกรอง traffic (src IP / หลาย field) | Access Control List |
| SNMP / MIB | โปรโตคอลจัดการอุปกรณ์ / DB ข้อมูลของ agent | Simple Network Management Protocol / Management Information Base |
| NetFlow | สถิติ flow ของ traffic | Flow-based traffic statistics |
| Port Mirroring / SPAN / TAP | สำเนา traffic ไปให้ IDS | Traffic duplication |
| Syslog | server เก็บ log (UDP 514) | Logging protocol |
| NTP / Stratum | ซิงค์เวลา (port 123) / ระดับชั้นแหล่งเวลา | Network Time Protocol |
| Split / Full tunnel VPN | ส่งเฉพาะบาง traffic / ทุก traffic ผ่าน VPN | VPN modes |
| Attack surface | ช่องทางที่ผู้ไม่หวังดีโจมตีได้ | All possible entry points |
| Asset Management / Inventory / Labeling | ระบุและติดตามทรัพย์สิน | Tracking organizational assets |
| Asset Lifecycle | Procurement → Deployment → Utilization → Maintenance → Disposal | Stages of an asset |
| VA scan | สแกนหาช่องโหว่ | Vulnerability assessment |
| Security Onion / Artichoke | ต้องผ่านทุกชั้น / ข้ามบางชั้นได้ (BYOD) | Defense layer models |
| Layering / Limiting / Diversity / Obscurity / Simplicity | กลยุทธ์ defense in depth | Defense-in-depth strategies |
| Baseline / Template | ค่า config มาตรฐานที่ใช้เทียบ | Standard configuration reference |
| AUP | นโยบายการใช้งานที่ยอมรับได้ | Acceptable Use Policy |
| Code of ethics | จรรยาบรรณ (เช่น ISC2) | Professional ethics |
| Policy vs Procedure | เจตนารมณ์กว้างๆ / ขั้นตอนละเอียด | Statement of intent vs step-by-step |
| Identification / Authentication / Authorization / Accountability | ระบุตัว / ยืนยันตัว / ให้สิทธิ์ / ตรวจสอบย้อนหลัง | IAAA |
| MFA | ใช้ปัจจัยยืนยันตัวอย่างน้อย 2 แบบ | Multi-Factor Authentication |
| Physiological / Behavioral biometrics | ลักษณะทางกาย / พฤติกรรม | Biometric types |
| FIM vs SSO | ใช้ credential ข้ามองค์กร / ภายในองค์กรเดียว | Federated Identity Management vs Single Sign-On |
| Cascading | กระทบที่หนึ่งแล้วลามไปที่อื่น | Chain failure across federated systems |
| Zero Trust | ไม่เชื่อใคร ตรวจสอบทุกครั้ง | Never trust, always verify |
| Least privilege | ให้สิทธิ์น้อยที่สุดเท่าที่จำเป็น | Minimum required access |
| DAC / MAC / RBAC / ABAC / Rule-based / TAC | โมเดลควบคุมการเข้าถึง | Access control models |
| Privileged account | บัญชีสิทธิ์สูง | High-privilege account |
| Password vault | ที่เก็บรหัส/key/token | Credential manager |
| EAP, PAP, CHAP, 802.1X, TACACS+, Kerberos | โปรโตคอลยืนยันตัวตน | Authentication protocols |
| Normalization / Stored Procedure / Obfuscation / Camouflage | เทคนิค secure coding | Secure coding techniques |
| Input validation (format, range, size, consistency, check digit) | ตรวจ input | Validating rules |
| VLAN / Segmentation | แบ่งเครือข่ายเป็นส่วน | Virtual LAN / network segmentation |
| WPS | ปุ่มเชื่อม Wi-Fi ควร disable | Wi-Fi Protected Setup |
| Jailbreaking / Rooting / Sideloading | ปลดล็อก OS / ลงแอปนอก store | Mobile risks |
| High Availability / N+1 / Reliable crossover | ความพร้อมใช้สูง / สำรองเกิน 1 / มีเส้นทางสำรอง | Resilience concepts |
| RAID (Mirroring, Striping, Parity) | สำรองข้อมูลในดิสก์ | Redundant Array of Independent Disks |
| Spanning Tree | ตัด loop ในเครือข่าย L2 | STP |
| Synchronous / Asynchronous / Point-in-time replication | สำเนาทันที / เป็นช่วง / ณ จุดเวลา | Data replication types |
| Surge / Spike / Fault / Blackout / Degradation | ไฟเกินนาน / ไฟเกินแป๊บ / ดับแป๊บ / ดับยาว / ไฟตก | Power issues |
| HVAC | ระบบปรับอากาศ ส่งผลต่อ server | Heating, Ventilation, Air Conditioning |
| SCADA / Stuxnet | ระบบควบคุมอุตสาหกรรม / มัลแวร์ที่โจมตี SCADA | Industrial control systems |
| SOC / Tier 1-3 / SOC Manager | ศูนย์ปฏิบัติการ security และบทบาท | Security Operations Center |
| SIEM / SOAR | รวม-วิเคราะห์ log (passive) / ตอบสนองอัตโนมัติ | Security Information & Event Mgmt / Security Orchestration, Automation & Response |
| SLA / five nines | ข้อตกลงระดับบริการ / 99.999% | Service Level Agreement |
| Reconnaissance / Access / DoS | ขั้นตอนการโจมตี | Network attack types |
| CTI / STIX / TAXII | threat intel / รูปแบบข้อมูล / ช่องทางแลกเปลี่ยน | Cyber Threat Intelligence standards |
| Incident Response vs Handling | งานเทคนิค / งานบริหารประสานงาน | IR vs IH |
| Threat Hunting | ออกตามหาภัยก่อนเกิดเหตุ | Proactive threat search |
| Cyber Kill Chain | 7 ขั้นตอนการโจมตี | Lockheed Martin attack model |
| Diamond Model | Adversary-Capability-Infrastructure-Victim | Intrusion analysis model |
| CSIRT / CERT | ทีมรับมือเหตุ / ทีมให้ข้อมูล (ไม่ respond) | Incident response teams |
| NIST SP 800-61 / IR Life Cycle | คู่มือ / Preparation → Detection & Analysis → Containment, Eradication, Recovery → Post-Incident | Incident handling guide |
| Digital Forensics / Digital Evidence | การตรวจพิสูจน์หลักฐานดิจิทัล / หลักฐานดิจิทัล | Scientific & legal examination of digital data |
| Chip-off / File carving | ดึงข้อมูลจากชิป / กู้ไฟล์จากข้อมูลดิบ | Forensic techniques |
| Write blocker | กันการเขียนทับขณะสำเนา bit-by-bit | Read-only forensic hardware |
| Live / Dead acquisition | เก็บขณะเปิด (ห้ามปิด) / เก็บขณะปิด (ดึงปลั๊ก) | Evidence acquisition types |
| Watering hole attack | วางกับดักที่เว็บที่เป้าหมายเข้าบ่อย | Compromising frequently visited sites |
| Hypervisor Type I / Type II | รันบน hardware / รันบน Host OS | Bare-metal vs hosted |
| Container | แพ็ก app + dependencies (เช่น docker) | OS-level virtualization |
| VDI | desktop เสมือนอยู่บน server | Virtual Desktop Infrastructure |
| IaaS / PaaS / SaaS / XaaS | รูปแบบบริการ cloud | Cloud service models |
| Private / Public / Hybrid / Community cloud | รูปแบบการติดตั้ง cloud | Cloud deployment models |
| Fog / Edge computing | ประมวลผลใกล้ผู้ใช้มากขึ้น | Distributed computing tiers |
| CSA | องค์กรส่งเสริม best practice ด้าน cloud | Cloud Security Alliance |
| IAM | การจัดการตัวตนและสิทธิ์ | Identity, Entitlement, and Access Management |
| SDN | ควบคุมเครือข่ายด้วยซอฟต์แวร์จากศูนย์กลาง | Software-Defined Networking |
| Shared Responsibility model | แบ่งความรับผิดชอบ Client/CSP | Cloud security responsibility split |
| VPC / Microsegmentation | cloud ส่วนตัวเสมือน / แบ่ง segment ย่อย | Cloud network isolation |
| VM Sprawl | สร้าง VM มากเกินจนจัดการไม่ได้ | Uncontrolled VM proliferation |
| OWASP | มูลนิธิไม่แสวงกำไรด้าน web security | Open Web Application Security Project |
| OWASP Top 10 | เอกสาร awareness ความเสี่ยง web app | Top 10 web app security risks |
| CWE / CVE | ประเภทจุดอ่อน / ช่องโหว่ระบุ version | Weakness category / specific vulnerability |
| MITRE | องค์กรดูแลข้อมูล/มาตรฐาน security | Maintainer of CVE/CWE |
| Deny by default | ปิดทุกอย่างก่อน | Default-deny principle |
| Shift left | คิดเรื่อง security ตั้งแต่ต้น | Early security in SDLC |
| Serialization / Deserialization | แปลง obj เป็น byte stream / กลับเป็น obj | Object conversion |
| SSRF | หลอกให้ server ส่ง request แทน | Server-Side Request Forgery |
| SQL Injection / Blind SQLi | แทรก SQL ผ่าน input / ทดสอบโดยไม่เห็นผลตรง | SQLi attacks |
| UNION attack | ดึงข้อมูลจากตารางอื่นด้วย UNION | Cross-table data retrieval |

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | หมายเหตุ |
|---|---|---|
| RADIUS server | ทำ AAA กลางสำหรับ Wi-Fi Enterprise | UDP 1812/1813 (หรือ 1645/1646) |
| WLC | ควบคุม AP หลายตัวจากจุดเดียว, ตรวจจับ Rogue AP | Module 5 |
| Firewalls (Stateless, Stateful, App Gateway, NGFW, Host-based, Transparent, Hybrid, ZPF) | ควบคุม traffic ระหว่างเครือข่าย | Module 6 |
| Snort | Open Source NIDS/IPS | Module 6 |
| Suricata | Open Source NIDS/IPS | Module 6 |
| Zeek | Open Source NIDS/IPS | Module 6 |
| Security Onion | Open Source NIDS/IPS (ในรายการ tools) | อย่าสับสนกับโมเดล "Security Onion" (ชั้นป้องกัน) ใน Module 11 |
| OSSEC | Open Source HIDS/IPS | Module 6 |
| ACL | กรอง traffic ตามกฎ | Standard / Extended |
| SNMP (manager/agent, MIB) | monitor และ manage อุปกรณ์เครือข่าย | Module 6 |
| NetFlow | เก็บสถิติ flow | ใช้ 5 feature |
| SPAN port / Network TAP | สำเนา traffic ให้ IDS | Port Mirroring |
| Syslog server | เก็บ log ส่วนกลาง | UDP 514 |
| NTP server | ซิงค์เวลาทั้งองค์กร | port 123 |
| VPN (split / full tunnel) | เชื่อมต่อแบบเข้ารหัส | Module 6 |
| VA scan tool | หาช่องโหว่ของ hw/OS | Module 11 |
| SSH, SCP | ใช้แทน Telnet ("Telnet ✗ No!") | NW hardening |
| VLAN | แบ่ง segment เครือข่าย | NW hardening |
| RAID | สำรองข้อมูลในดิสก์ | Redundancy |
| UPS | สำรองไฟ | Power |
| SIEM | รวบรวม/วิเคราะห์ log (passive) | SOC |
| SOAR | ตอบสนองอัตโนมัติ | SOC |
| ping, nmap | Reconnaissance / สร้าง nw map | Cyber-Ops Part 2 |
| VirusTotal, Abuse.ch, AlienVault OTX, CrowdStrike, CERT, NCSC | แหล่ง Threat Intelligence | Protecting the NW |
| STIX / TAXII | มาตรฐานแลกเปลี่ยน CTI | Communication Standards |
| Disk Cloning/Imaging Tool, Write blocker, Mobile Forensics Tool Kit | hardware สำหรับ forensics | Examination – Readiness |
| FTK, FTK Imager, EnCase, X-Ways Forensics, MacQuisition, IEF | software สำหรับ forensics | Examination – Readiness |
| VMware | ใช้ใน forensics lab / virtualization | อยู่ในรายการ software forensics |
| Antivirus | อยู่ในรายการ software forensics | Examination |
| Hypervisor (Type I / II) | สร้าง VM | Module 17 |
| Docker (container) | รัน app แบบ container | Module 17 |
| AWS, Google Cloud | ตัวอย่าง public cloud | Module 17 |
| IAM, VPC | ควบคุมตัวตน / แยกเครือข่ายบน cloud | Module 17 |
| Host-based firewall, IDS/IPS, antimalware | ป้องกัน VM | Protecting VMs |
| OWASP Juice Shop | เว็บที่มีช่องโหว่ไว้ฝึกโจมตี | OWASP Tool Project |
| OWASP ZAP (Zap Attack Proxy) | scan และ attack web app | OWASP Tool Project |
| OWASP Web Security Testing Guide | แนวทางทำ testing (ไม่ใช่ standard) | Documentation Project |
| Metasploit | ใช้ exploit จาก CVE ของ DB version ที่รู้ | SQLi |
| Password vault, SSO, OAuth | จัดการ authentication | Module 13 |

### หัวข้อที่ชีทเน้น (น่าออกสอบ)

- **ตาราง 802.11 vs 802.3** โดยเฉพาะ CSMA/CA vs CSMA/CD (เน้นตัวแดง "avoidance"/"detection") และขั้นตอน **CSMA/CA 5 ขั้น (Listen → RTS → CTS → Transmit → Ack)**
- **"Beacon Frame"** (ตัวแดง) และ Discover a AP → Authenticate → Associate
- **Passive vs Active mode** ในมุม client (มีกล่อง "โดยทั่วไปตามบ้านใช้ passive")
- **RADIUS ports 1812/1813 และ 1645/1646** (ขีดเส้นใต้แดง) และ AAA / Single sign on (ไฮไลต์ชมพู)
- **Firewall "เจาะรูให้ผ่านเฉพาะที่อนุญาต"** (ตัวแดง), single point of failure, **DMZ (firewall 3 interface)** เทียบกับ Private/Public (2 interface), IOA/IOC
- **Firewall types ตาม Layer** และ **Transparent firewall = "สะพาน" L2** (ตัวแดง)
- **IDS "Passive Mode" vs IPS "Inline"** (ตัวแดง), "sensor", single-packet/multi-packet, **IPS/IDS วางหลัง firewall** (กล่องเขียว)
- **Syslog UDP 514, NTP port 123, Stratum 0/1/2** (ตัวแดง)
- **Asset Management / Inventory checking / labeling** และ **Asset Lifecycle** (Utilization = "The longest stage"), กล่อง "ลด Attack Surface"
- **Security Onion vs Security Artichoke** (BYOD เป็นต้นเหตุ Artichoke) และ "Safeguard" (กล่องเขียว)
- **Defense in Depth Strategies 5 ข้อ** โดยเฉพาะ Diversity "must be different" (ขีดเส้นใต้) และ "Keep it Simple" (ตัวแดง)
- **"baseline", "Template"** (ไฮไลต์) และ log procedure 5 ขั้น
- **Business Policies "สำคัญสุด!"** และ Security policy benefits, AUP, "code of ethics" (ตัวแดง)
- **Something they know/have/are, two factor authentication** (ขีดเส้นใต้แดง), **FIM ≠ SSO** (กล่องเขียว), "cascading" (ตัวแดง)
- **Least privilege** (ขีดเส้นใต้แดง), **MAC "เข้มงวดสุด"** และโมเดล DAC/RBAC/ABAC/TAC
- **Account management:** ห้ามแชร์ account, พนักงานลาออกให้ **disable ไม่ลบ** (กล่องเขียว)
- **Telnet ✗ No! ใช้ SSH/SCP** (กล่องเขียว), **WPS ควร disable** (ขีดเส้นใต้แดง)
- **BCP (สำคัญกว่า เน้นธุรกิจ) vs DRP (เน้น IT)** (ขีดเส้นใต้แดง)
- **active-active / active-standby, N+1, "Mitigate technique"** (กล่องเขียว ตัวแดง), Power Surge/Spike/Fault/Blackout, **SCADA / "Stuxnet"** (ตัวแดง)
- **SOC: "people", "process", "technology"** (ตัวแดง), Tier 1–3, SIEM (passive) vs SOAR
- **Cyber Kill Chain 7 Step**, **Diamond Model**, **"Incident Response" vs "Incident Handling"** (ขีดเส้นใต้แดง), **CERT "แต่ไม่ respond"** (ขีดเส้นใต้), **NIST 800-61** (กล่องเขียว) และ IR Life Cycle
- **Cybersecurity vs Cybercrime** (Type/Victim/Handling/Agencies), **DSI** (ตัวแดง)
- **Digital Forensics 3 ขั้น** และ **Live acquisition "ห้ามปิด/ไม่เข้า Sleep mode"** กับ **Dead acquisition "ดึงปลั๊ก"** (กล่องเขียวตัวแดง), write blocker, "Hard Disk Repairing", "Chip-off" (ตัวแดง)
- **"Virtualization" เป็น key, "hypervisor" Type I/II, elevated privileges ของ container** (ตัวแดง)
- **"Shared Responsibility model"** และตาราง Client/Shared/CSP (ขีดเส้นใต้แดง)
- **Top Threats of Cloud** และ **"SDN"** (ตัวแดง), VM Sprawl
- **Static (one-way) vs Today (two-way)** web และ "ก.ขโมย data" / sensitive data (ตัวแดง)
- **OWASP "nonprofit foundation", "local chapter"**, Top Ten = **Risk ไม่ใช่ vulnerability** (ตัวแดง), Testing Guide **ไม่ใช่ standard**
- **OWASP Top 10 2021 → 2025** (มีภาพเทียบในชีท) และ **CWE vs CVE**
- **A01–A10 Prevention & Mitigation** โดยเฉพาะ **"deny by default" (keep in mind!)**, A02 "sensitive data … unnecessarily", A04 "Really shift left", A06 "official sources / up to date", A08 "ไม่ Trust", A10 SSRF (ตัวแดง)
- **SQL Injection:** `'--`, `' OR 1=1--`, UNION + NULL, `@@version`, `information_schema`, Blind SQLi และ metasploit (กล่องเขียว)
