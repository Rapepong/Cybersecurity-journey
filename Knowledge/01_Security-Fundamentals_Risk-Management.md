# Security Fundamentals & Risk Management (Intro, Security & Risk Management, Module 02–03)

> **หมายเหตุการอ้างอิงหน้า:** "(หน้า X)" = หน้าของไฟล์ PDF (นับจากหน้าแรกของไฟล์) ซึ่งอาจไม่ตรงกับเลขที่พิมพ์มุมสไลด์: ไฟล์ 01 หน้า PDF 44–46 พิมพ์เลข 45–47; ไฟล์ 02 หน้า PDF 20 พิมพ์เลข 21 และตั้งแต่หน้า PDF 21 เป็นต้นไปเลขมุมสไลด์ = เลขหน้า PDF + 2 (Module 02/03 เลขตรงกัน)
> ข้อความที่ผู้สรุปเพิ่มเองนอกเหนือจากในไฟล์ จะมีป้าย **(อธิบายเพิ่ม)** กำกับ
> ในสไลด์ไฟล์ 01 และ 02 มีโน้ตลายมือภาษาไทยเขียนทับอยู่หลายหน้า ซึ่งบางส่วนอ่านไม่ครบ/ขาดหาย จะสรุปเฉพาะส่วนที่อ่านได้ชัดและระบุว่าเป็น "โน้ตลายมือ"

---

## 01_IntroductionToCyberecurity (46 หน้า)

### ภาพรวม
ไฟล์แนะนำความหมายของ Cybersecurity ตามนิยามของ CISA และ NCSC, เปรียบเทียบกับ Information security / Network security, เหตุผลที่องค์กรต้องมี security และอธิบายคำศัพท์พื้นฐาน (Vulnerability, Exploit, Threat, Threat Agent, Risk, Asset, Exposure, Control) พร้อมแผนภาพความสัมพันธ์ จากนั้นยกกรณีศึกษา (case studies), แนวคิด Security Mindset (คิดแบบผู้โจมตี/ผู้ป้องกัน) และการโจมตีที่พบบ่อย (Malware, Ransomware, Botnet, DoS/DDoS, Social Engineering) ปิดท้ายด้วยข้อสอบฝึกหัด 1.1–1.3

### เนื้อหาละเอียด

#### 1. What is Cybersecurity? (หน้า 2–3)
- **US CISA (Cybersecurity and Infrastructure Security Agency)** (หน้า 3): Cybersecurity คือ "ศาสตร์/ศิลปะในการปกป้อง networks, devices และ data จาก **unauthorized access** หรือ **criminal use** และทำให้มั่นใจใน **confidentiality, integrity, availability** ของข้อมูล" → ซึ่งก็คือ **CIA Triad** (โน้ตลายมือในสไลด์เขียนกำกับไว้)
- **UK NCSC (National Cyber Security Centre)** (หน้า 3):
  - Cyber security คือวิธีที่บุคคลและองค์กร **ลดความเสี่ยง (reduce the risk)** จาก cyber attacks
  - หน้าที่หลักคือปกป้อง **devices** ที่เราใช้ และ **services** ที่เราเข้าถึงออนไลน์/ที่ทำงาน จากการถูกขโมยหรือเสียหาย (โน้ตลายมือ: ไม่ใช่แค่ device ที่ต้องปกป้อง แต่รวมถึง service ด้วย)
  - รวมถึงการป้องกัน unauthorized access ต่อข้อมูลส่วนบุคคลจำนวนมากที่เก็บบนอุปกรณ์และออนไลน์

#### 2. Related Terms (หน้า 4)
- **Information security** (นิยามจาก SANS Institute): กระบวนการและวิธีการที่ออกแบบมาเพื่อปกป้องข้อมูลที่เป็นความลับ ส่วนตัว และอ่อนไหว **ไม่ว่าจะอยู่ในรูป print (กระดาษ), electronic หรือรูปแบบอื่น** จาก unauthorized access, use, misuse, disclosure, destruction, modification หรือ disruption
- **Network security** (SANS Institute): กระบวนการใช้มาตรการป้องกันทั้ง **physical และ software** เพื่อปกป้องโครงสร้างพื้นฐานเครือข่ายจาก unauthorized access, misuse, malfunction, modification, destruction หรือ improper disclosure เพื่อสร้างแพลตฟอร์มที่ปลอดภัยให้คอมพิวเตอร์ ผู้ใช้ และโปรแกรมทำงานตามหน้าที่ที่ได้รับอนุญาต
- โน้ตลายมือ: *private* = ข้อมูลส่วนตัว ถ้าถูกเผยแพร่อาจยังไม่ส่งผลร้ายแรง; *sensitive info* = ถ้าถูกเผยแพร่จะส่งผลกระทบร้ายแรง (เช่นสูตรลับ); *measure* = มาตรการ; *countermeasure* = มาตรการตอบโต้การโจมตี

#### 3. Why is Cybersecurity Necessary? (หน้า 5–6)
- ในความเป็นจริง ไม่มีองค์กรใดตั้งขึ้นมาเพราะ "ชอบความปลอดภัย" — องค์กรมีหน้าที่อื่น เช่น หาเงิน ให้บริการ ทำการกุศล
- **แต่** เราพึ่งพาอุปกรณ์อย่างมาก (data storage, data processing, online services) และมี "คนร้าย" พยายามเข้าถึงระบบและข้อมูล
- **ดังนั้น** องค์กรต้องปกป้องระบบเพื่อให้ธุรกิจดำเนินต่อไปได้ (และไม่ต้องติดคุก — "stay out of jail")

#### 4. Cybersecurity Glossary (หน้า 7–15)
| คำ | นิยามในไฟล์ | หน้า |
|---|---|---|
| **Vulnerability** (ช่องโหว่/จุดอ่อน) | จุดอ่อนในระบบที่ทำให้ threat source สามารถ compromise ความปลอดภัยได้ | 8 |
| **Exploit** (การใช้ประโยชน์จากช่องโหว่) | การโจมตีที่ใช้ประโยชน์จาก vulnerability | 9 |
| **Threat** (ภัยคุกคาม) | อันตรายที่อาจเกิดขึ้น ซึ่งเกี่ยวข้องกับการ exploit ช่องโหว่ (โน้ต: เป็นสิ่งที่เราห้ามไม่ให้เกิดไม่ได้ เช่นห้ามคนมาแฮกไม่ได้) | 10 |
| **Threat Agent** (ผู้ก่อภัย) | สิ่ง/บุคคล (entity) ที่ฉวยประโยชน์จาก vulnerability (โน้ต: คนที่ลงมือ) | 11 |
| **Risk** (ความเสี่ยง) | **ความน่าจะเป็น (likelihood)** ที่ threat source จะ exploit vulnerability **และผลกระทบทางธุรกิจ (business impact)** ที่ตามมา | 12 |
| **Asset** (ทรัพย์สิน) | สิ่งที่มีมูลค่า เช่น สิ่งของหรือทรัพย์สินที่บุคคล ธุรกิจ หรือองค์กรเป็นเจ้าของ (โน้ต: จับต้องได้หรือไม่ได้ก็ได้) | 13 |
| **Exposure** (การเปิดเผยต่อความเสียหาย) | สถานการณ์ที่ถูกเปิดเผยต่อความสูญเสีย (an instance of being exposed to losses) | 14 |
| **Control / Countermeasure / Safeguard** | สิ่งที่นำมาใช้เพื่อ **mitigate (ลด)** ความเสี่ยงที่อาจเกิด | 15 |

- **ประเภทของ Exposure** (หน้า 14):
  - **Data exposure** — ข้อมูลอ่อนไหว (ข้อมูลส่วนบุคคล, บันทึกการเงิน, ทรัพย์สินทางปัญญา) เข้าถึงได้โดยผู้ไม่มีสิทธิ์
  - **Vulnerability exposure** — มีจุดอ่อนที่รู้กันอยู่แล้ว (known) ในระบบหรือซอฟต์แวร์
  - **Network exposure** — การเปิดทรัพยากรเครือข่าย เช่น open ports, services, devices ให้เสี่ยงต่อภัย
- **ตัวอย่าง Countermeasures** (หน้า 15): Patch Management, Intrusion Prevention Systems (IPS), Encryption, Multi-factor Authentication (MFA), Firewalls, Security Policies
  - โน้ตลายมือ: ภาษาไทย = การควบคุม, การตอบโต้, การป้องกัน (มาตรการ); ถ้าป้องกันไม่ให้เกิดได้ยิ่งดี ถ้าไม่ได้ก็ให้ลดความเสี่ยงให้อยู่ในระดับที่ยอมรับได้ (ตัวอย่างโน้ต: ห้ามพนักงานเชื่อมต่อ Wi-Fi ที่ไม่ได้รับอนุญาต)

#### 5. Relationship Diagram (หน้า 16) — จาก CISSP All-in-One Exam Guide 9th Ed.
ลำดับความสัมพันธ์ (ลูกศรตามแผนภาพ):
```
Threat agent --(Gives rise to)--> Threat --(Exploits)--> Vulnerability --(Leads to)--> Risk
Risk --(Can damage)--> Asset --(And causes an)--> Exposure
Exposure --(Can be countermeasured by a)--> Safeguard
Safeguard --(Directly affects)--> Threat agent
```
- แผนภาพ Venn ประกอบ: **Risk = จุดที่ Threat ∩ Asset ∩ Vulnerability ซ้อนทับกัน** (มีภัยคุกคาม + มีทรัพย์สินมีค่า + มีจุดอ่อน)
- โน้ตลายมือ: บางครั้งมีครบ 3 ตัวและป้องกันไม่ได้จริง (ข้อความต่อขาดหาย)

#### 6. Case Studies (หน้า 17–23)
- **Case Study 1: Amazing Mind Reader** (หน้า 18) — วิดีโอ "นักอ่านใจ" เปิดเผย "พรสวรรค์" (YouTube link ในสไลด์) (อธิบายเพิ่ม: สไลด์ไม่ได้บรรยายเนื้อหา แต่เป็นตัวอย่างเรื่องข้อมูลส่วนตัวที่ถูกเปิดเผยออนไลน์)
- **Case Study 2: Honey Stick Project (2012) by Symantec Canada** (หน้า 19–21)
  - ทำโทรศัพท์ **60 เครื่อง** "หาย" โดยตั้งใจทั่วแคนาดา (Vancouver, Calgary, Ottawa, Montreal, Halifax ฯลฯ) และเฝ้าดูว่าเกิดอะไรขึ้น
  - ใส่ข้อมูลล่อ (decoy data) เช่น บัญชีธนาคาร, เงินเดือน HR, รูปส่วนตัว, เอกสาร
  - **ไม่มี password protection** วางไว้ในที่คนพลุกพล่าน
  - ผล (ATTEMPTED ACCESS to sensitive information, หน้า 21):
    | ผลลัพธ์ | % |
    |---|---|
    | Accessed the devices | 93% |
    | Viewed corporate email | 63% |
    | Viewed personal data | 83% |
    | Clicked through to login and password screens | 72% |
    | Viewed private photos | 50% |
    | Tried to return the phones | 55% |
- **Case Study 3: Embedded Gambling Links** (หน้า 22) — ภาพผลค้นหา Google `site:go.th` พร้อมคำว่าเกี่ยวกับพนัน/บาคาร่าออนไลน์ พบหน้าเว็บโดเมน .go.th (เว็บหน่วยงานรัฐ) มีลิงก์พนันฝังอยู่ ("Wait, am I seeing things?")
- **Case Study 4: Fake Online Banking Websites** (หน้า 23) — ภาพผลค้นหาที่นำไปสู่เว็บปลอม "Bualuang iBanking" (โดเมนปลอมคล้าย bangkokbank) ขอรหัสผู้ใช้/รหัสผ่าน และ SMS แจ้งการเปิดใช้ mBanking + OTP

#### 7. Fool-proof Security? (หน้า 24–25)
- การโจมตีมีหลายรูปแบบ: ไม่จำเป็นต้องเป็น software-based หรือ network-based, ไม่จำเป็นต้อง hi-tech, ไม่ต้องแฮก laptop — แค่ขโมยแล้วถอด hard disk!
- **ไม่มี security ใดที่ 100% fool-proof** — มีจุดอ่อนเสมอ และมี "...people" เสมอ
- โน้ตลายมือ: Social Engineering คือวิธีที่ Hacker ใช้โจมตีมากที่สุด; จุดอ่อนที่สุดใน Security คือ people (คน)
- **Example: "Unbreakable" Encryption** (หน้า 25) — อ้างอิงการ์ตูน xkcd 538 (อธิบายเพิ่ม: การ์ตูนชี้ว่าแม้การเข้ารหัสแข็งแรง ผู้โจมตีอาจบังคับเอารหัสจากคนแทน — สอดคล้องกับประเด็น "people เป็นจุดอ่อน")

#### 8. Good Security & Threat Model (หน้า 26)
- กุญแจของ security ที่ดีคือ **"knowing your enemy"** — ต้องเข้าใจผู้โจมตี
- **Threat model** — ถาม 3 ข้อ:
  1. **Motives** — แรงจูงใจของเขาคืออะไร?
  2. **Capabilities** — ความสามารถของเขาคืออะไร?
  3. **Degree of access** — เขาเข้าถึงระบบได้ระดับใด?
- โน้ตลายมือ: แต่ละ context ต้องการความมั่นคงต่างกัน ขึ้นกับ Asset ของเรา

#### 9. Security Mindset (หน้า 27–29)
- **Think like an attacker (offensive):** วิธีโจมตีระบบ, หาจุดอ่อนและช่องโหว่ (loopholes)
- **Think like a defender (defensive):** วิธีปกป้องระบบ, หา countermeasures
- (โน้ตลายมือ: บางครั้งมี purple team)
- **Mind You** (หน้า 28): คิดถึงจุดอ่อนเพื่อ **improve** ระบบ ไม่ใช่เพื่อทำลาย — คิดว่าจะงัดตู้เซฟอย่างไรช่วยให้สร้างตู้เซฟที่ดีกว่า; คิดถึงช่องโหว่ของซอฟต์แวร์ช่วยให้เขียนโค้ดดีขึ้น
- **Thinking Like an Attacker** (หน้า 29):
  - Look for **weakest links**
  - Identify the **underlying assumptions**
  - **Think outside the box**
  - โน้ตลายมือเขียนถึง **CVE (Common Vulnerabilities and Exposures)** — มาตรฐานสากลใช้ระบุ จัดประเภทรายการช่องโหว่ด้าน cyber ที่เปิดเผยต่อสาธารณะใน Software และ Hardware (ตัวอย่างในโน้ต: WordPress)
- ตัวอย่าง (หน้า 30–32):
  - **Example 1: Roadblock** — คลิป Lamborghini ลอดใต้ไม้กั้นที่จอดรถเพื่อเลี่ยงค่าจอด (dailymail link)
  - **Example 2: Yet Another Roadblock** — ภาพไม้กั้นทางเข้าที่จอดรถ แต่มีรอยล้อรถอ้อมไม้กั้นไปบนสนามหญ้าทั้งสองข้าง (= ระบบป้องกันถูกเลี่ยงได้ง่าย / มองหา weakest link)
  - **Example 3: Chain** — (ภาพโซ่จาก aaronbloomfield.github.io) (อธิบายเพิ่ม: สื่อถึงหลัก "ความแข็งแรงของโซ่เท่ากับห่วงที่อ่อนที่สุด")

#### 10. Think Like a Defender (หน้า 33–34)
- **Thoroughly understand the system** — Characteristics, Functions
- **Know the situation** — Risk assessment, Threat model
- **Enforce countermeasures**
  - Technical: encryption, authentication, security devices, …
  - Non-technical: policies, laws, auditing, training, …
- **No security mechanism is free** (หน้า 34): Solution costs, Maintenance costs, Productivity loss, Efficiency loss → **ต้อง balance ระหว่าง security กับ cost** (โน้ตลายมือ: security ขัดกับความสะดวกสบาย ต้องทำ balance)

#### 11. Let's Design a System (หน้า 35) — แบบฝึกคิด
- โจทย์: ออกแบบ **software grading system**
- Design requirements: Functions, Characteristics, Users
- Think like an attacker: Weakest links? Security assumptions? Think outside the box?
- Think like a defender: Asset inventory? Security requirements? Threat model? Risk assessment? Countermeasures?

#### 12. Common Cybersecurity Attacks (หน้า 36–42)
- **Malware** (หน้า 37) — คำรวม (umbrella term) ของ malicious software: Virus, Worms, Rootkits, Spyware, Logic bombs, Trojan horses, Ransomware, Botnets
- **Ransomware — วิธีป้องกัน** (หน้า 38):
  1. Keep security patches up to date
  2. Use antimalware และอัปเดต signature
  3. Use spam filter for emails
  4. ไม่เปิดไฟล์จากแหล่งที่ไม่รู้จัก
  5. ไม่คลิกลิงก์อันตราย
  6. ระวังเมื่อเข้าเว็บที่ไม่คุ้นเคย
  7. **Back up data regularly and test data recovery**
- **Botnets** (หน้า 39, แผนภาพจาก CISSP): **Herder** ควบคุม **Bot network** (เครื่องที่ถูกยึดผ่าน worms, vulnerabilities, P2P, downloads ฯลฯ จาก Hackers) → ใช้ทำ **Spam, DDoS, Phishing, Spyware, Malware launchpad** → โจมตี **Victims**; เงิน ($) ไหลจาก Merchants / Affiliates / Web mob ไปยัง Herder
- **DoS / DDoS** (หน้า 40):
  - รูปแบบ: network-based, **Malformed packets**, **Flooding** (เช่น **SYN flooding**), Botnet, Ransomware
  - Defense: **Block malicious IP addresses**, **Router and switch rate limiting**, **Content Distribution Network** (ในสไลด์สะกด "CND")
- **Social Engineering** (หน้า 41) — นิยาม CompTIA: "การชักจูงทางจิตวิทยา (psychological manipulation) ให้เหยื่อส่งมอบข้อมูลอ่อนไหว" โดยปลอมตัวเป็นหน่วยงานที่ถูกต้อง; **มนุษย์คือหนึ่งใน weakest links**
  - **Phishing** (variants: Spear phishing, Whaling, Vishing, Smishing)
  - **Pretexting** (เช่น reverse social engineering)
  - **Scamming** (เช่น fake call centers / แก๊งคอลเซ็นเตอร์)
  - **Baiting** — แจก USB ติดเชื้อ หรือลิงก์อันตรายที่ปลอมเป็น free software download
  - **Quid pro quo** — "something for something" ผู้โจมตีเสนอบริการ/ความช่วยเหลือแลกกับข้อมูลหรือสิทธิ์เข้าถึง
  - **Tailgating** — คนมักเปิดประตูค้างไว้ให้คนข้างหลังเดินตามเข้าไป
- **Security Awareness Test: Phishing** (หน้า 42) — Phishing Quiz ของ Google (phishingquiz.withgoogle.com)

#### 13. Practice Questions (หน้า 43–46)
- **1.1** Cybersecurity กับ information security ต่างกันอย่างไร? (หน้า 43) — ตัวเลือก: A เหมือนกันทุกอย่าง / B Cybersecurity ปกป้องข้อมูลในระบบอิเล็กทรอนิกส์ ส่วน information security ปกป้องข้อมูลรูปแบบอื่นด้วย เช่นเอกสารกระดาษ / C Cybersecurity เน้นอุปกรณ์และเครือข่ายเท่านั้น ส่วน infosec เน้นเฉพาะข้อมูล / D Cybersecurity เน้นภัยทางอินเทอร์เน็ต infosec เน้นภัยกายภาพเท่านั้น — *ไฟล์ไม่มีเฉลย* (อธิบายเพิ่ม: ตามนิยาม SANS หน้า 4 ที่ว่า infosec ครอบคลุม "print, electronic, or any other form" ข้อ B สอดคล้องที่สุด)
- **1.2** ใน data science cybersecurity ช่วยปกป้องข้อมูลขั้นตอนใด? (หน้า 44–45) — **เฉลย D ถูกทุกข้อ**: ปกป้องตั้งแต่ต้นทาง (นำเข้า), ระหว่างประมวลผล, จนถึงปลายทางที่นำผลลัพธ์ไปใช้
- **1.3** ข้อใด *ไม่ใช่* ปัจจัยหลักในการสร้าง Threat model? (หน้า 46) — A แรงจูงใจ / B ความสามารถและทรัพยากร / C สถานที่ที่ผู้โจมตีพักอาศัย / D ระดับการเข้าถึงระบบ — *ไฟล์ไม่มีเฉลย* (อธิบายเพิ่ม: ตามหน้า 26 ปัจจัยคือ motives, capabilities, degree of access → คำตอบคือ C)

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Cybersecurity | ความมั่นคงปลอดภัยไซเบอร์ — ปกป้องเครือข่าย อุปกรณ์ ข้อมูล และรักษา CIA | Protecting networks, devices, data from unauthorized access/criminal use; ensuring CIA (CISA) |
| CISA | หน่วยงานความมั่นคงไซเบอร์และโครงสร้างพื้นฐานของสหรัฐฯ | US Cybersecurity and Infrastructure Security Agency |
| NCSC | ศูนย์ความมั่นคงไซเบอร์แห่งชาติของสหราชอาณาจักร | UK National Cyber Security Centre |
| CIA Triad | หลัก 3 ข้อ: ความลับ, ความถูกต้องสมบูรณ์, ความพร้อมใช้ | Confidentiality, Integrity, Availability |
| Information security | การปกป้องข้อมูลทุกรูปแบบ (กระดาษ, อิเล็กทรอนิกส์ ฯลฯ) | Protecting info in print, electronic, or any form (SANS) |
| Network security | การปกป้องโครงสร้างพื้นฐานเครือข่ายด้วยมาตรการกายภาพและซอฟต์แวร์ | Physical & software measures protecting network infrastructure (SANS) |
| SANS Institute | สถาบันที่เป็นแหล่งนิยาม infosec / network security ในไฟล์ | Security training/research organization (source of definitions) |
| Vulnerability | ช่องโหว่/จุดอ่อนของระบบ | Weakness that allows a threat source to compromise security |
| Exploit | การโจมตีที่ใช้ประโยชน์จากช่องโหว่ | An attack that makes use of a vulnerability |
| Threat | ภัยคุกคาม | Potential danger associated with exploitation of a vulnerability |
| Threat Agent | ผู้/สิ่งที่ก่อภัย | Entity that takes advantage of a vulnerability |
| Risk | ความเสี่ยง = โอกาส × ผลกระทบทางธุรกิจ | Likelihood of a threat exploiting a vulnerability + business impact |
| Asset | ทรัพย์สินที่มีมูลค่า | Something of value owned by a person/business/organization |
| Exposure | การเปิดเผยต่อความสูญเสีย | An instance of being exposed to losses |
| Data / Vulnerability / Network exposure | ประเภทของ exposure: ข้อมูลรั่ว, มีช่องโหว่ที่รู้แล้ว, เปิด port/service | Types of exposure |
| Control / Countermeasure / Safeguard | มาตรการควบคุม/ตอบโต้/ป้องกัน เพื่อลดความเสี่ยง | Put in place to mitigate potential risk |
| Patch Management | การจัดการแพตช์ | Keeping software updated with fixes |
| IPS | ระบบป้องกันการบุกรุก | Intrusion Prevention System |
| MFA | การยืนยันตัวตนหลายปัจจัย | Multi-factor Authentication |
| Threat model | แบบจำลองภัยคุกคาม (motive, capability, access) | Model of attacker motives, capabilities, degree of access |
| Security Mindset | วิธีคิดด้านความปลอดภัย (คิดแบบผู้โจมตี + ผู้ป้องกัน) | Think like attacker and defender |
| Weakest link | จุดที่อ่อนแอที่สุดในระบบ | The most vulnerable part of a system |
| CVE (จากโน้ตลายมือ) | มาตรฐานสากลระบุรายการช่องโหว่ที่เปิดเผยสาธารณะ | Common Vulnerabilities and Exposures |
| Honey Stick Project | การทดลองของ Symantec Canada 2012 ทำมือถือหาย 60 เครื่อง | Lost-phone experiment by Symantec (2012) |
| Malware | ซอฟต์แวร์อันตราย (คำรวม) | Umbrella term for malicious software |
| Virus / Worm / Rootkit / Spyware / Logic bomb / Trojan horse | ประเภทของ malware ที่ระบุในไฟล์ | Malware types listed |
| Ransomware | มัลแวร์เรียกค่าไถ่ | Malware type; defend via patches, backup, etc. |
| Botnet / Herder | เครือข่ายเครื่องที่ถูกยึด / ผู้ควบคุม botnet | Network of compromised hosts / its controller |
| DoS / DDoS | การโจมตีให้ปฏิเสธการให้บริการ / แบบกระจายจากหลายแหล่ง | (Distributed) Denial of Service |
| Malformed packets | แพ็กเก็ตที่ผิดรูปแบบ ใช้ทำ DoS | Deliberately malformed network packets |
| SYN flooding | การส่ง SYN จำนวนมากเพื่อทำ DoS | Flooding with TCP SYN requests |
| Rate limiting | จำกัดอัตราทราฟฟิกที่ router/switch | Limiting traffic rate (DoS defense) |
| Content Distribution Network (สไลด์เขียนย่อ "CND") | เครือข่ายกระจายเนื้อหา — ไฟล์ระบุเป็นวิธีป้องกัน DoS/DDoS | Content Distribution Network |
| Social Engineering | วิศวกรรมสังคม — หลอกล่อทางจิตวิทยา | Psychological manipulation to hand over sensitive info (CompTIA) |
| Phishing / Spear phishing / Whaling / Vishing / Smishing | ฟิชชิ่งและรูปแบบย่อยที่ไฟล์ระบุชื่อไว้ (อธิบายเพิ่ม: spear = เจาะจงบุคคล, whaling = เจาะจงผู้บริหาร, vishing = ทางโทรศัพท์, smishing = ทาง SMS) | Phishing variants (names only on slide) |
| Pretexting | ไฟล์ยกตัวอย่างว่าเช่น reverse social engineering (อธิบายเพิ่ม: การสร้างเรื่องราว/ข้ออ้างหลอก) | e.g., reverse social engineering |
| Scamming | การหลอกลวง เช่น แก๊งคอลเซ็นเตอร์ | e.g., fake call centers |
| Baiting | ใช้เหยื่อล่อ เช่น USB ติดเชื้อ, ลิงก์ซอฟต์แวร์ฟรี | Infected USB / disguised malicious downloads |
| Quid pro quo | แลกเปลี่ยนสิ่งตอบแทนกับข้อมูล | "Something for something" |
| Tailgating | เดินตามคนอื่นเข้าพื้นที่ควบคุม | Following others through held-open doors |
| Offensive / Defensive / Purple team | ฝ่ายโจมตี / ฝ่ายป้องกัน / ทีมผสม (จากโน้ต) | Attacker / defender mindset |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Patch Management | อัปเดตแพตช์ปิดช่องโหว่ (countermeasure) | หน้า 15, 38 |
| IPS (Intrusion Prevention System) | ป้องกันการบุกรุก | หน้า 15 |
| Encryption | เข้ารหัสข้อมูล | หน้า 15, 33 |
| MFA | ยืนยันตัวตนหลายปัจจัย | หน้า 15 |
| Firewall | กรองทราฟฟิกเครือข่าย | หน้า 15 |
| Antimalware (signature-based) | ตรวจจับมัลแวร์ ต้องอัปเดต signature | หน้า 38 |
| Spam filter | กรองอีเมลสแปม | หน้า 38 |
| Router/switch rate limiting, Block malicious IP, CDN | ป้องกัน DoS/DDoS | หน้า 40 |
| Google search operator `site:` | ค้นหาเฉพาะโดเมน (ใช้ในกรณีศึกษาลิงก์พนันบน .go.th) | `site:go.th` + คำค้นพนันออนไลน์ (หน้า 22) |
| Google Phishing Quiz | ทดสอบความตระหนักเรื่อง phishing | phishingquiz.withgoogle.com (หน้า 42) |

### จุดที่น่าจะออกสอบ
- นิยาม Cybersecurity ของ **CISA** (มี CIA) vs **NCSC** (reduce risk, ปกป้อง devices + services) — หน้า 3
- ความต่าง **Information security vs Cybersecurity vs Network security** (infosec รวมข้อมูลรูปแบบกระดาษ) — หน้า 4, ข้อ 1.1
- นิยามศัพท์: **Vulnerability, Exploit, Threat, Threat Agent, Risk, Asset, Exposure, Control** และแยกให้ถูก (Threat = อันตรายที่อาจเกิด, Threat agent = ผู้ลงมือ)
- **Relationship Diagram** ลำดับ Threat agent → Threat → Vulnerability → Risk → Asset → Exposure → Safeguard → Threat agent และ Venn: Risk = Threat ∩ Asset ∩ Vulnerability — หน้า 16
- ตัวอย่าง countermeasures 6 อย่าง — หน้า 15
- **Threat model 3 ข้อ**: motives, capabilities, degree of access — หน้า 26, ข้อ 1.3
- Thinking like an attacker 3 ข้อ (weakest links, underlying assumptions, think outside the box) และ Think like a defender (understand system, know situation, enforce countermeasures technical/non-technical)
- No security is free → **ต้อง balance security กับ cost** (4 ต้นทุน)
- "No security is 100% fool-proof", **people = weakest link**
- รายการ Malware 8 ชนิด, วิธีป้องกัน Ransomware 7 ข้อ, ส่วนประกอบ Botnet, Defense DoS/DDoS
- ประเภท Social Engineering: Phishing variants (Spear/Whaling/Vishing/Smishing), Pretexting, Scamming, Baiting, Quid pro quo, Tailgating
- ตัวเลข Honey Stick Project (60 เครื่อง, 93% เข้าถึงเครื่อง, 55% พยายามคืน)

---

## 02_SecurityAndRiskmanagement (72 หน้า)

### ภาพรวม
ไฟล์แบ่งเป็น 3 ส่วนใหญ่: (1) **Fundamental Security Principles and Controls** — CIA Triad, Balanced security, Security through obscurity, Defense in depth, ประเภทและหน้าที่ของ Controls, Cybersecurity Cube และ Data states; (2) **Risk Management** — กระบวนการตาม NIST SP 800-39, risk assessment/analysis, มูลค่าทรัพย์สิน, การวิเคราะห์เชิงปริมาณ (SLE, ALE, ARO) และเชิงคุณภาพ, Control value, Total vs Residual risk, การจัดการความเสี่ยง 4 วิธี; (3) **Business Continuity and Disaster Recovery** — DRP, BCP, BCM, ขั้นตอน NIST SP 800-34 และมาตรฐานที่เกี่ยวข้อง พร้อมข้อสอบฝึกหัด 2.1–2.6

### เนื้อหาละเอียด

#### ส่วนที่ 1: Fundamental Security Principles and Controls (หน้า 2–20)

**1.1 CIA Triad** (หน้า 3) — หลักการรักษาความปลอดภัยโดยทั่วไป 3 ข้อ:
| หลัก | ความหมาย (ตามไฟล์) | Protection |
|---|---|---|
| **C: Confidentiality** การรักษาความลับ (หน้า 4) | รักษาความลับ (Secrecy) ของข้อมูล / อนุญาตเฉพาะผู้มีสิทธิ์เข้าถึง; องค์กรที่เก็บข้อมูลผู้ใช้ (โรงพยาบาล, สถาบันการเงิน) ต้องเก็บเป็นความลับ; รวมถึง **Privacy** = ความเหมาะสมในการใช้ข้อมูล — ใช้ตามวัตถุประสงค์ที่ได้รับความยินยอมเท่านั้น | Encryption, Access control, Data classification |
| **I: Integrity** บูรณภาพ (หน้า 5) | **Data Integrity:** ข้อมูลสมบูรณ์ ถูกต้อง ปราศจากการแก้ไข, ข้อมูลต้นทาง–ปลายทางต้องเหมือนกัน, ไม่โดนแก้ไขโดยไม่ได้รับอนุญาตระหว่างสื่อสาร; **System Integrity:** ระบบทำงานตรงตามวัตถุประสงค์ที่ออกแบบ ไม่ถูกดัดแปลงจนทำงานผิดเพี้ยน | Access control, Version control, Hash, MAC, and digital signature |
| **A: Availability** ความพร้อมใช้ (หน้า 6) | ผู้ใช้ที่มีสิทธิ์ใช้งานได้ในเวลาที่ต้องการ; ระบบ availability สูงคือ กำจัดคอขวด/**Single point of failure**, มีระบบสำรอง, ตรวจพบความผิดปกติได้เมื่อเกิดเหตุไม่คาดคิด | Proper environment, Redundancy, BCP (Business Continuity Plan) |

**1.2 Balanced Security** (หน้า 7) — ทรัพย์สินต่างกันต้องการระดับ C, I, A ต่างกัน ตัวอย่าง: Company trade secrets, Financial transactions, Ecommerce, Mobile banking, Organization websites, Vaccination certificates

**1.3 Security Through Obscurity** (หน้า 8–9)
- แนวคิด: ผู้โจมตีเจาะไม่ได้เพราะไม่รู้ว่าระบบทำงานอย่างไร
- สมมติฐาน: ผู้โจมตีไม่ฉลาดเท่าเรา / คิดสิ่งที่เราว่าซับซ้อนไม่ออก
- ตัวอย่าง: **ซ่อนกุญแจสำรองไว้ใต้พรมเช็ดเท้า**, **ใช้ proprietary encryption algorithm**
- **Obscurity is not Security** — ผู้เชี่ยวชาญส่วนใหญ่มองว่า **ไม่ใช่ good practice**; การพึ่งความสับสนเพื่อความปลอดภัยอันตราย (ถ้าความสับสนเพียงพอ ก็ไม่ต้องมี security professional)
- ทัศนคติที่ดีกว่า: "There are only two people in the world I trust: you and me — and I'm not so sure about you." → security ถูก compromise ได้โดยใครก็ได้ทุกเมื่อ

**1.4 Defense in Depth** (หน้า 10–12)
- ไม่ปกป้ององค์กรด้วย "smoke and mirrors" → **Build a fortress!**
- แผนภาพ (หน้า 11): Asset อยู่ตรงกลาง ล้อมด้วยชั้นป้องกันจากในออกนอก: **Virus scanners → Patch management → Rule-based access control → Account management → Secure architecture → Demilitarized zones (DMZs) → Firewalls → Virtual private networks (VPNs) → Policies and procedures → Physical security** (ชั้นนอกสุด) กันจาก Potential threat
- คำอธิบาย (หน้า 12): การรักษาความปลอดภัยแบบเป็นชั้นๆ (Layers); แต่ละวิธีมีความสามารถต่างกันและตอบโจทย์ต่างกัน; เครื่องมือแต่ละชิ้นมีจุดเด่น–จุดด้อย; การวางหลายแบบซ้อนกันช่วยชดเชยข้อเสียของแต่ละชิ้น ผู้โจมตีต้องเผชิญการป้องกันหลายรูปแบบ → โจมตีสำเร็จยาก

**1.5 Control Types — 3 categories** (หน้า 13) — Controls ใช้เพื่อลดความเสี่ยง
| ประเภท | ลักษณะ | ตัวอย่าง |
|---|---|---|
| **Administrative** | Soft controls, management-oriented | security documentation, risk management, personnel security, training |
| **Technical** | Logical controls: hardware & software | firewall, IDS, encryption, authentication mechanisms |
| **Physical** | สิ่งของ/สิ่งที่จับต้องได้ | security guards, CCTV, locks, fencing, lighting |

**1.6 Control Functionalities — 6 groups** (หน้า 14–16)
| หน้าที่ | ความหมาย | ตัวอย่าง (adm / tec / phy) |
|---|---|---|
| **Preventive** (เชิงป้องกัน) | ป้องกันไม่ให้เกิด incident | Policies (adm), biometrics (tec), fences (phy) |
| **Detective** (เชิงตรวจจับ) | ช่วยระบุกิจกรรมของ incident และผู้บุกรุก | Job rotation (adm), IDS (tec), motion detector (phy) |
| **Corrective** (เชิงแก้ไข) | แก้ไขส่วนประกอบ/ระบบหลังเกิด incident | Server images (tec), Error Correction Code (tec) |
| **Deterrent** (เชิงป้องปราม) | ทำให้ผู้โจมตีท้อ/ไม่กล้า | Lighting (phy), warning banner (tec) |
| **Recovery** (เชิงกู้คืน) | นำสภาพแวดล้อมกลับสู่การทำงานปกติ | Offsite facility (phy), data backup (tec) |
| **Compensating** (เชิงทดแทน) | มาตรการทางเลือกแทน control หลัก | Using TLS instead of VPN |

**1.7 Cybersecurity Cube** (หน้า 17) — 3 มิติ:
- **Security Principles (หลักการรักษาความปลอดภัย):** CIA Triad — Confidentiality, Integrity, Availability
- **Information States (สถานะข้อมูล):** Data in Transit (ข้อมูลระหว่างการสื่อสาร), Data at Rest (ข้อมูลที่อยู่ในที่จัดเก็บ/storage), Data in Process (ข้อมูลระหว่างการใช้งาน)
- **Countermeasures (วิธีการรับมือ):** Technology, Policy, People

**1.8 Data States** (หน้า 18)
- **Data at rest** — Encryption ระดับ file, container, database, partition, disk; อ้างอิง **NIST SP 800-111** "Guide to Storage Encryption Technologies for End User Devices"
- **Data in transit** — encryption เช่น **TLS, IPSec, VPN**
- **Data in use** — ภัย: **side channel attacks** ต่อ shared memory; ป้องกัน: secure development practice, **whole memory encryption**, และ controls อื่น เช่น access control, message integrity verification

**1.9 Practice Questions** (หน้า 19–20)
- **2.1** Cryptocurrency (สื่อกลางแลกเปลี่ยนแบบไม่มีตัวกลาง) ใช้หลักใดใน CIA น้อยที่สุด? (A Confidentiality / B Integrity / C Availability / D เท่ากันหมด) — *ไฟล์ไม่มีเฉลย*
- **2.2** Security Logs เป็น control function แบบใด? (A Preventive / B Deterrent / C Detective / D Corrective) — *ไฟล์ไม่มีเฉลย* (อธิบายเพิ่ม: log ใช้ตรวจหา/ระบุเหตุการณ์ จึงเข้านิยาม Detective หน้า 15)

#### ส่วนที่ 2: Risk Management (หน้า 21–61)

**2.1 Overview** (หน้า 22–23)
- **Risk** = ความเป็นไปได้ที่ความเสียหายจะเกิด + ผลที่ตามมาหากเกิด (ข้อความไทยในสไลด์: ความเสี่ยงคือโอกาส/ความน่าจะเป็นที่ภัยคุกคาม (Threats) จะเกิดกับทรัพย์สิน (Assets) ของเราหรือองค์กร)
- **Risk Management** = กระบวนการ ระบุและประเมินความเสี่ยง → ลดให้อยู่ในระดับที่ยอมรับได้ → ดูแลให้คงอยู่ระดับนั้น
- **ไม่มีสภาพแวดล้อมที่ปลอดภัย 100%**
- Major categories of risk (7): Physical damage, Human interaction, Equipment malfunction, Inside and outside attacks, Misuse of data, Loss of data and data breaches, Application error

**2.2 Holistic Risk Management** (หน้า 24–25)
- Security เป็นเรื่องธุรกิจ แต่ธุรกิจทำเพื่อหาเงิน ไม่ใช่เพื่อความปลอดภัยอย่างเดียว; ธุรกิจสนใจ security เมื่อกระทบ bottom line (Data breach, Malware infection, Social engineering) → นักความปลอดภัยต้องคำนวณความเสี่ยงและ map กับ business drivers
- Risk อยู่ใน context (องค์กรต่างกัน ความเสี่ยงต่างกัน)
- **Three tiers (NIST SP 800-39):**
  1. **Organizational tier** — ความเสี่ยงต่อธุรกิจโดยรวม
  2. **Business process tier** — ความเสี่ยงต่อหน้าที่หลักขององค์กร
  3. **Information systems tier** — ความเสี่ยงจากมุมมองระบบสารสนเทศ

**2.3 The Risk Management Process — 4 components (NIST SP 800-39)** (หน้า 26)
1. **Frame risk** — กำหนด context ที่กิจกรรมความเสี่ยงอื่นๆ ทั้งหมดเกิดขึ้น
2. **Assess risk** — ต้องประเมินก่อนจะลดความเสี่ยงได้
3. **Respond to risk** — จับคู่ทรัพยากรที่มีจำกัดกับชุด controls ที่จัดลำดับความสำคัญแล้ว
4. **Monitor risk** — ติดตามประสิทธิภาพของ controls ต่อเนื่อง

**2.4 Risk Assessment vs Risk Analysis** (หน้า 27–28)
- **Risk assessment** — วิธีระบุ vulnerabilities และ threats และประเมินผลกระทบ เพื่อกำหนดว่าจะใช้ security controls ที่ใด
- **Risk analysis** — การตรวจสอบองค์ประกอบของความเสี่ยงอย่างละเอียด เพื่อให้ security มี **cost-effective, relevant, timely, responsive to threats** (บอกว่า High risk หรือ Low risk)
- **4 เป้าหมายของ risk analysis:**
  1. ระบุ assets และมูลค่าต่อองค์กร
  2. หาความน่าจะเป็นที่ threat จะ exploit vulnerability
  3. หา business impact ของ threats
  4. สร้างสมดุลเชิงเศรษฐศาสตร์ระหว่างผลกระทบของ threat กับต้นทุน countermeasure
- ให้ **cost-benefit comparison** — เทียบต้นทุนรายปีของ controls กับต้นทุนความสูญเสียที่อาจเกิด

**2.5 Assessment Scoping** (หน้า 29) — รู้ก่อนว่าต้องทำอะไร: **Project sizing** (assets/threats ที่ต้องประเมิน) → **Report writing** (รายละเอียดมูลค่าทรัพย์สิน) → **Report reviewing by senior management** (ทบทวนและกำหนด scope); ส่วนใหญ่ถูกกำหนดโดย compliance requirements และงบประมาณ

**2.6 A Successful Risk Assessment** (หน้า 30) — ขั้นบันได 5 ขั้น:
1. Must be supported and directed by **senior management**
2. Define the purpose and scope of the effort
3. Appoint a team to carry out the assessment
4. Allocate time and funds to conduct it
5. Review the outcome of the risk assessment and act on the findings

**2.7 Asking the Right Questions** (หน้า 31) — 4 คำถามระหว่างประเมิน:
1. What event could occur (**threat event**)?
2. What could be the potential impact (**risk**)?
3. How often could it happen (**frequency**)?
4. What level of confidence do we have in the answers to the first three questions (**certainty**)?

**2.8 The Value of Assets** (หน้า 32–33)
- มูลค่าจริงของ asset = ความสำคัญต่อองค์กรโดยรวม ควรสะท้อนต้นทุนทั้งหมดที่ระบุได้หากทรัพย์สินเสียหาย
- ตัวอย่างคำถาม: server ราคา $4000 — นี่คือ "asset value" ใน risk assessment หรือไม่? (yes/no) (อธิบายเพิ่ม: ตามแนวในหน้า 33 และข้อ 2.4 คือไม่ใช่แค่ราคาซื้อ)
- ปัจจัยในการกำหนดมูลค่า (9 ข้อ): ต้นทุนได้มา/พัฒนา; ต้นทุนบำรุงรักษาและปกป้อง; มูลค่าต่อเจ้าของและผู้ใช้; **มูลค่าต่อฝ่ายตรงข้าม (adversaries)**; ราคาที่ผู้อื่นยินดีจ่าย; ต้นทุนทดแทนเมื่อสูญหาย; ผลกระทบต่อการดำเนินงาน/การผลิตเมื่อใช้ไม่ได้; ปัญหาความรับผิด (liability) เมื่อถูก compromise; ประโยชน์และบทบาทในองค์กร

**2.9 Loss** (หน้า 34)
- Risk = ความน่าจะเป็นที่ threat agent จะ exploit vulnerability ทำร้าย asset และผลกระทบทางธุรกิจ (loss)
- **Loss potential** — สิ่งที่บริษัทจะสูญเสียหาก threat agent exploit ช่องโหว่ (ตัวอย่าง: โอกาสเกิดอุบัติเหตุรถยนต์คือ loss potential)
- **Delayed loss** — ความสูญเสียรอง เกิดหลังการ exploit ไปนาน (ตัวอย่าง: ค่าซ่อมรถ/ค่ารักษาทันทีเป็น initial loss แต่การบาดเจ็บระยะยาวที่ต้องรักษาต่อเนื่องหรือสูญเสียรายได้ระยะยาวคือ delayed loss)

**2.10 Methodologies for Risk Assessment** (หน้า 35)
- Core components: Identify vulnerabilities → Associate threats → Calculate risk values
- ตัวอย่าง: **NIST SP 800-30 Revision 1**; **FRAP** (Facilitated Risk Analysis Process) — *แยกประเมินทีละระบบ*; **OCTAVE** (Operationally Critical Threat, Asset, and Vulnerability Evaluation) — *ดูแบบองค์รวม*; **ISO/IEC 27005**

**2.11 Risk Analysis Approaches** (หน้า 36)
- **Quantitative (เชิงปริมาณ)** — กำหนดค่าเงินและตัวเลขให้ทุกองค์ประกอบ
- **Qualitative (เชิงคุณภาพ)** — ไม่ quantify ใช้ระดับ เช่น low/medium/high หรือ green/yellow/red

**2.12 Quantitative Risk Analysis — สูตร** (หน้า 37–41)
- **SLE (Single Loss Expectancy)** (หน้า 38) — มูลค่าเงินที่สูญเสียจากเหตุการณ์เดียว
  - **SLE = Asset Value (AV) × Exposure Factor (EF)**
  - EF = เปอร์เซ็นต์ความสูญเสียที่ threat จะทำต่อ asset
- **ตัวอย่าง SLE** (หน้า 39): Data warehouse AV = $150,000; ไฟไหม้เสียหาย 25% → SLE = 150,000 × 0.25 = **$37,500**
- **ALE (Annual Loss Expectancy)** (หน้า 40) — ความสูญเสียคาดการณ์ต่อปี
  - **ALE = SLE × ARO (Annualized Rate of Occurrence)**
  - ARO = ความถี่คาดการณ์ของ threat ภายใน 12 เดือน; **ARO ≥ 0.0** (จำนวนจริงไม่เป็นลบ)
- **ตัวอย่าง ALE** (หน้า 41): ไฟไหม้ 1 ครั้งใน 10 ปี → ARO = 0.1 → ALE = (AV × EF) × ARO = 37,500 × 0.1 = **$3,750**
- **Making an Informed Decision** (หน้า 42, ตาราง CISSP):
  | Asset | Threat | SLE | ARO | ALE |
  |---|---|---|---|---|
  | Facility | Fire | $230,000 | 0.1 | $23,000 |
  | Trade secret | Stolen | $40,000 | 0.01 | $400 |
  | File server | Failed | $11,500 | 0.1 | $1,150 |
  | Data | Virus | $6,500 | 1.0 | $6,500 |
  | Customer credit card info | Stolen | $300,000 | 3.0 | **$900,000** (วงไว้ = สูงสุด ควรจัดการก่อน) |

**2.13 Subjectivity and Uncertainty** (หน้า 43)
- Quantitative ล้วนๆ ทำได้ยาก — ไม่รู้แน่ว่าไฟจะไหม้ทุก 10 ปี หรือเสียหาย 25% พอดี; ข้อมูลมาจากประวัติและประสบการณ์อุตสาหกรรม
- **Uncertainty** = ระดับที่ขาดความมั่นใจในค่าประมาณ (เป็น %) — ตัวอย่าง: confidence 30% → **uncertainty 70%**

**2.14 Results of a Quantitative Risk Analysis** (หน้า 44): มูลค่าเงินของ assets; รายการ threats สำคัญทั้งหมด; ความน่าจะเป็นของแต่ละ threat; loss potential ที่บริษัทรับได้ต่อ threat ใน 12 เดือน; recommended controls

**2.15 Qualitative Risk Analysis** (หน้า 45–48)
- ไล่ดู scenarios ต่างๆ และจัดอันดับความรุนแรงของ threats และความเหมาะสมของ countermeasures **ตามความเห็น (opinions)**
- ขั้นตอนทั่วไป (workshop/group discussion) (หน้า 46): รวมทีมที่เกี่ยวข้อง → นำเสนอ scenario ของ threat และ loss potential → แต่ละคนให้ likelihood และขนาดความเสียหาย → กลุ่มสำรวจแต่ละช่องโหว่และวิธี exploit → "expert" ตรวจ scenario ให้สมจริง → ประเมิน safeguards และเล่น scenario ต่อแต่ละ safeguard → จัดอันดับ exposure/loss possibility เป็น high/medium/low บนสเกล 1–5 หรือ 1–10
- **Example Qualitative Risk Matrix** (หน้า 47) — Likelihood × Consequences (L=Low, M=Medium, H=High, E=Extreme):
  | Likelihood \ Consequences | Insignificant | Minor | Moderate | Major | Severe |
  |---|---|---|---|---|---|
  | Almost certain | M | H | H | E | E |
  | Likely | M | M | H | H | E |
  | Possible | L | M | M | H | E |
  | Unlikely | L | M | M | M | H |
  | Rare | L | L | M | M | H |
- **Example Qualitative Risk Analysis** (หน้า 48) — Threat = Hacker accessing confidential information (สเกลคะแนนโดยบุคลากรแต่ละตำแหน่ง):
  | ผู้ประเมิน | Severity of Threat | Probability of Threat Taking Place | Potential Loss to the Company | Effectiveness of Firewall | Effectiveness of IDS | Effectiveness of Honeypot |
  |---|---|---|---|---|---|---|
  | IT manager | 4 | 2 | 4 | 4 | 3 | 2 |
  | Database administrator | 4 | 4 | 4 | 3 | 4 | 1 |
  | Application programmer | 2 | 3 | 3 | 4 | 2 | 1 |
  | System operator | 3 | 4 | 3 | 4 | 2 | 1 |
  | Operational manager | 5 | 4 | 4 | 4 | 4 | 2 |
  | **Results** | 3.6 | 3.4 | 3.6 | 3.8 | 3 | 1.4 |
  (โน้ตลายมือ: ปัญหาเดียวกัน แต่ละกลุ่มมองความรุนแรงต่างกัน)
- **Quantitative vs. Qualitative Characteristics** (หน้า 49):
  | Attribute | Quantitative | Qualitative |
  |---|---|---|
  | Requires no calculations | | X |
  | Requires more complex calculations | X | |
  | Involves high degree of guesswork | | X |
  | Provides general areas and indications of risk | | X |
  | Is easier to automate and evaluate | X | |
  | Used in risk management performance tracking | X | |
  | Allows for cost/benefit analysis | X | |
  | Uses independently verifiable and objective metrics | X | |
  | Provides the opinions of the individuals who know the processes best | | X |
  | Shows clear-cut losses that can be accrued within one year's time | X | |
- **Risk Prioritization** (หน้า 50) — กราฟ 2×2: แกน Y = Probability (risk), แกน X = Value (impact); **High/High = Urgent**, **Low/Low = Do last**, อีก 2 ช่องอยู่ระดับกลาง

**2.16 Control Selection** (หน้า 51–52)
- Control ต้อง cost-effective → ต้องทำ cost-benefit analysis
- **Control Value = ALE ก่อนใช้ control − ALE หลังใช้ control − ต้นทุน control ต่อปี**
- ตัวอย่าง: ALE ก่อน $3,750, หลัง $1,000, ต้นทุนรายปี $750 → 3,750 − 1,000 − 750 = **$2,000**
- หมายเหตุ: ต้นทุนของ control ไม่ใช่แค่ราคาสินค้า

**2.17 Total Risk vs. Residual Risk** (หน้า 53–54)
- **Residual risk** = ความเสี่ยงที่เหลืออยู่เสมอ (ไม่มีระบบปลอดภัย 100%)
- **Total risk** = ความเสี่ยงที่เผชิญหากเลือก *ไม่* ใช้ control ใดเลย (ข้อความไทยในสไลด์: ความเสี่ยงทั้งหมดก่อนใช้ control ต่างๆ)
- **Conceptual formulas (ไม่ใช่สูตรคำนวณจริง):**
  - Total Risk = Threats × Vulnerability × Asset Value
  - Residual Risk = (Threats × Vulnerability × Asset Value) × Control Gap
  - หรือ Residual Risk = Total Risk − Control
- ไม่มีบริษัทใดกำจัด threats ได้หมด คำถามคือยอมรับความเสี่ยงได้ระดับใด

**2.18 Handling Risk — 4 วิธี** (หน้า 55)
| วิธี | ความหมาย |
|---|---|
| **Avoid** (risk avoidance) | ยุติกิจกรรมที่ก่อความเสี่ยง |
| **Reduce** (risk mitigation) | ลดความเสี่ยงให้อยู่ระดับที่ยอมรับได้เพื่อทำธุรกิจต่อ |
| **Transfer** (risk transfer / risk sharing) | เช่น ซื้อประกัน |
| **Accept** | ยอมรับและอยู่กับมัน — เมื่อต้นทุน control สูงกว่ามูลค่าความสูญเสีย; *ควรพิจารณาประเด็นที่ไม่ใช่ต้นทุนด้วยก่อนยอมรับ* |

**2.19 Practice Questions** (หน้า 56–61)
- **2.3** ระหว่าง Risk assessment ข้อใด *ไม่ใช่* คำถามที่ทีมควรถาม? → **เฉลย D "ใครเป็นผู้รับผิดชอบหากทรัพย์สินเสียหาย"** — ผู้ดูแลความปลอดภัยมี *responsibility* เสนอและดำเนินการปกป้อง; ผู้บริหารระดับสูงอนุมัตินโยบายและมี **accountability** สูงสุด; A (เหตุการณ์ภัยคุกคาม), B (ผลกระทบ), C (ความถี่) เป็นคำถามในการประเมิน
- **2.4** Server 100,000 บาท + ค่าติดตั้ง 20,000 + แอนตี้ไวรัส 5,000 → asset value? → **เฉลย C 120,000 บาท** — มูลค่ารวมค่าที่จำเป็นต้องทดแทน (รวมค่าติดตั้งใหม่) แต่แอนตี้ไวรัสเป็น *มาตรการบรรเทาภัย* (control) ไม่นับเป็นมูลค่าทรัพย์สิน
- **2.5** ประโยชน์ของ Quantitative risk analysis? → **เฉลย C ผลลัพธ์ใช้อ้างอิงเลือกวิธีควบคุมได้** (เป็นมูลค่าเงิน เทียบความคุ้มค่าได้); ข้ออื่นผิดเพราะ quantitative ซับซ้อน, ข้อมูลเป็นค่าประมาณ ไม่แน่นอน และใช้ทรัพยากรมาก

#### ส่วนที่ 3: Business Continuity and Disaster Recovery (หน้า 62–72)

**3.1 Overview** (หน้า 63) — แม้พยายามเต็มที่ threat event ก็ยังอาจเกิด ต้องวางแผนรับ "สิ่งที่คิดไม่ถึง"; ภายใต้สภาวะสุดขั้ว ธุรกิจควรดำเนินต่อในระดับหนึ่ง (threshold) และฟื้นตัวเร็ว

**3.2 Terms** (หน้า 64–66)
| คำ | ความหมาย |
|---|---|
| **Disaster recovery** | เป้าหมาย: ลดผลกระทบของภัยพิบัติ/การหยุดชะงัก ต่อ Resources, Personnel, Business processes |
| **DRP (Disaster Recovery Plan)** | รับมือภัยพิบัติและผลที่ตามมา *ทันทีหลังเกิดเหตุ*; มักเน้น **IT** |
| **Continuity planning** | วิธีและขั้นตอนรับมือการหยุดชะงัก *ระยะยาว* |
| **BCP (Business Continuity Plan)** | แนวทางที่กว้างกว่า: ย้ายระบบสำคัญไปสภาพแวดล้อมอื่นระหว่างซ่อม, ส่งคนที่ใช่ไปที่ที่ใช่, ทำธุรกิจในโหมดอื่นจนกลับปกติ, ติดต่อลูกค้า/พันธมิตร/ผู้ถือหุ้นผ่านช่องทางอื่น |
| **BCM (Business Continuity Management)** | กระบวนการบริหารแบบองค์รวมที่ครอบคลุมทั้ง **DRP และ BCP**; เป้าหมาย: ให้องค์กรดำเนินธุรกิจต่อได้ภายใต้สภาวะต่างๆ |
- **Note:** บริษัทมักเปราะบางกว่าเดิม *หลัง* ภัยพิบัติ เพราะบริการด้าน security อาจใช้ไม่ได้หรือทำงานลดลง

**3.3 NIST SP 800-34 Revision 1 "Contingency Planning Guide for Federal Information Systems" — 7 ขั้น** (หน้า 67–68)
1. **Develop the continuity planning policy statement** — เขียน policy, มอบอำนาจให้บทบาทที่จำเป็น
2. **Conduct the business impact analysis (BIA)** — ระบุ functions/systems สำคัญ, ระบุ vulnerabilities/threats และคำนวณความเสี่ยง
3. **Identify controls** — ระบุและนำ controls ไปใช้
4. **Create contingency strategies** — วิธีทำให้ระบบและ functions สำคัญกลับมาออนไลน์ได้เร็ว
5. **Develop an information system contingency plan**
6. **Ensure plan testing, training, and exercises** — ทดสอบหาข้อบกพร่องใน BCP, ฝึกอบรมบุคลากร
7. **Ensure plan maintenance** — BCP ต้องเป็น **living document** ที่อัปเดตสม่ำเสมอ

**3.4 แผนภาพ BCP process (CISSP)** (หน้า 69):
- **Continuity policy:** integrate law & regulation requirements; define scope, goals, roles; management approves policy
- **BIA:** identify critical functions; identify critical resources; calculate **MTD** for resources; identify threats; calculate risks; identify backup solutions
- **Identify preventive controls:** implement controls; mitigate risk
- **Create contingency strategies:** business processes; facility; supply and technology; user and user environment; data
- **Develop BCP:** document — procedures, recovery solutions, roles and tasks, emergency response
- **Exercise, test, and drill:** test plan; improve plan; train employees
- **Maintain BCP:** integrate into change control process; assign responsibility; update plan; distribute after updating
- โน้ตลายมือ: ในมุม Cyber Sec ถ้าทำอะไรไม่ออก ให้เริ่มจากทำ policy ก่อน ให้ผู้บริหารเข้าใจแล้วทุกคนทำตาม

**3.5 Other standards** (หน้า 70): **ISO/IEC 27031:2011** (ICT readiness for business continuity); **ISO 22301:2012** (business continuity management systems); **Business Continuity Institute's Good Practice Guidelines (GPG)**; **DRI International Institute's Professional Practices for Business Continuity Planners**

**3.6 Practice Question 2.6** (หน้า 71–72) — BCP สนับสนุนหลักใดใน CIA Triad? → **เฉลย C Availability** (ธีมหลักของ BCP คือรักษาธุรกิจให้ดำเนินต่อเนื่องพร้อมให้บริการ); Accessibility ไม่ใช่หลักใน CIA Triad

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Confidentiality | การรักษาความลับ ให้เฉพาะผู้มีสิทธิ์เข้าถึง | Secrecy; only authorized access |
| Privacy | ความเป็นส่วนตัว — ใช้ข้อมูลอย่างเหมาะสมตามที่ได้รับความยินยอม | Appropriate use of data per consent |
| Integrity (Data / System) | บูรณภาพของข้อมูล / ระบบทำงานตรงตามที่ออกแบบ | Data unaltered; system works as designed |
| Availability | ความพร้อมใช้งานเมื่อผู้มีสิทธิ์ต้องการ | Accessible to authorized users when needed |
| Single point of failure | จุดเดียวที่ถ้าล้มทั้งระบบล่ม | Component whose failure stops the system |
| Redundancy | ระบบสำรอง | Duplicate components for availability |
| Data classification | การจัดชั้นความลับข้อมูล | Categorizing data by sensitivity |
| Version control | การควบคุมเวอร์ชัน (ปกป้อง integrity) | Tracking changes |
| Hash / MAC / Digital signature | กลไกตรวจสอบความถูกต้องของข้อมูล | Integrity protection mechanisms |
| Balanced security | ทรัพย์สินต่างกันต้องการระดับ CIA ต่างกัน | Varying CIA levels per asset |
| Security through obscurity | ความปลอดภัยโดยการปกปิดวิธีทำงาน (ไม่ใช่ good practice) | Relying on secrecy of design |
| Defense in depth | การป้องกันหลายชั้น | Layered security |
| DMZ | Demilitarized zone — หนึ่งในชั้นของ Defense in depth (อธิบายเพิ่ม: เขตเครือข่ายคั่นระหว่างภายใน–ภายนอก) | Demilitarized zone (defense-in-depth layer) |
| VPN | เครือข่ายส่วนตัวเสมือน | Virtual private network |
| Administrative / Technical / Physical controls | การควบคุมเชิงบริหาร / เทคนิค(ตรรกะ) / กายภาพ | 3 control categories |
| Preventive / Detective / Corrective / Deterrent / Recovery / Compensating | ป้องกัน / ตรวจจับ / แก้ไข / ป้องปราม / กู้คืน / ทดแทน | 6 control functionalities |
| Job rotation | หมุนเวียนงาน — ตัวอย่าง detective control เชิง administrative | Detective administrative control |
| Error Correction Code (ECC) | รหัสแก้ไขข้อผิดพลาด (corrective, tec) | Code that corrects data errors |
| Warning banner | ข้อความเตือน — ตัวอย่าง deterrent control เชิง technical | Deterrent technical control |
| Offsite facility | สถานที่สำรองภายนอก (recovery, phy) | Alternate site |
| Cybersecurity Cube | ลูกบาศก์ 3 มิติ: Security principles, Information states, Countermeasures | CIA × data states × technology/policy/people |
| Data at rest / in transit / in use (in process) | ข้อมูลที่จัดเก็บ / ระหว่างส่ง / ระหว่างใช้งาน | Data states |
| Side channel attack | การโจมตีผ่านช่องทางข้างเคียง (เช่น shared memory) | Attack on data in use via shared memory |
| Whole memory encryption | เข้ารหัสหน่วยความจำทั้งหมด | Protection for data in use |
| Risk | ความเสี่ยง | Possibility of damage + ramifications |
| Risk management | การบริหารความเสี่ยง | Identify, assess, reduce to acceptable level, maintain |
| Three tiers (NIST SP 800-39) | Organizational / Business process / Information systems | Risk management tiers |
| Frame / Assess / Respond / Monitor | 4 องค์ประกอบกระบวนการบริหารความเสี่ยง | NIST SP 800-39 process |
| Risk assessment | การประเมินความเสี่ยง (ระบุช่องโหว่/ภัย/ผลกระทบ เพื่อวาง control) | Identify vulns & threats, assess impact |
| Risk analysis | การวิเคราะห์องค์ประกอบความเสี่ยงอย่างละเอียด (cost-effective) | Detailed examination of risk components |
| Assessment scoping | การกำหนดขอบเขตการประเมิน | Project sizing, report writing, review |
| Asset value (AV) | มูลค่าทรัพย์สิน (รวมต้นทุนทดแทน ฯลฯ) | Value reflecting all costs if impaired |
| Loss potential | ความสูญเสียที่อาจเกิดเมื่อถูก exploit | What company would lose |
| Delayed loss | ความสูญเสียรองที่เกิดภายหลัง | Secondary loss well after exploit |
| NIST SP 800-30 Rev.1 | มาตรฐาน NIST สำหรับ risk assessment | Risk assessment guide |
| FRAP | วิธีประเมินความเสี่ยงแยกทีละระบบ | Facilitated Risk Analysis Process |
| OCTAVE | วิธีประเมินความเสี่ยงแบบองค์รวม | Operationally Critical Threat, Asset, and Vulnerability Evaluation |
| ISO/IEC 27005 | มาตรฐาน ISO ด้าน risk management | Risk assessment methodology standard |
| Quantitative risk analysis | การวิเคราะห์เชิงปริมาณ (ตัวเลข/เงิน) | Monetary/numeric values |
| Qualitative risk analysis | การวิเคราะห์เชิงคุณภาพ (ระดับ/ความเห็น) | Levels, opinions |
| SLE | ความสูญเสียต่อเหตุการณ์ = AV × EF | Single Loss Expectancy |
| EF | สัดส่วน % ความเสียหายต่อทรัพย์สิน | Exposure Factor |
| ARO | ความถี่ต่อปี (≥ 0) | Annualized Rate of Occurrence |
| ALE | ความสูญเสียต่อปี = SLE × ARO | Annual(ized) Loss Expectancy |
| Uncertainty | ระดับความไม่มั่นใจ (100% − confidence) | Degree of lacking confidence in estimate |
| Risk matrix | ตาราง Likelihood × Consequences | Qualitative risk grid |
| Risk prioritization | จัดลำดับความเสี่ยง (Urgent / Do last) | Probability vs impact |
| Control value | มูลค่าความคุ้มค่าของ control | ALE before − ALE after − annual control cost |
| Total risk | ความเสี่ยงทั้งหมดก่อนใช้ control | Risk without any controls |
| Residual risk | ความเสี่ยงที่หลงเหลือ | Risk left after controls |
| Control gap | ช่องว่างที่ control ยังไม่ครอบคลุม | Used in residual risk formula |
| Risk avoidance / mitigation / transfer / acceptance | หลีกเลี่ยง / ลด / โอน (ประกัน) / ยอมรับ | 4 ways to handle risk |
| Responsibility vs Accountability | ความรับผิดชอบในการปฏิบัติ vs ภาระความรับผิดชอบสูงสุด (ผู้บริหาร) | From Q2.3 |
| Disaster recovery / DRP | การกู้คืนจากภัยพิบัติ / แผน (เน้น IT ทันทีหลังเหตุ) | Disaster Recovery Plan |
| Continuity planning / BCP | แผนความต่อเนื่องทางธุรกิจ (ระยะยาว กว้างกว่า) | Business Continuity Plan |
| BCM | การบริหารความต่อเนื่องทางธุรกิจ ครอบคลุม DRP+BCP | Business Continuity Management |
| BIA | การวิเคราะห์ผลกระทบทางธุรกิจ | Business Impact Analysis |
| MTD | (อยู่ในแผนภาพ BIA) (อธิบายเพิ่ม: Maximum Tolerable Downtime — เวลาหยุดชะงักสูงสุดที่ทนได้) | Calculated for resources in BIA |
| NIST SP 800-34 Rev.1 | คู่มือ Contingency Planning 7 ขั้น | Contingency Planning Guide for Federal Information Systems |
| NIST SP 800-111 | คู่มือการเข้ารหัสที่จัดเก็บบนอุปกรณ์ผู้ใช้ | Guide to Storage Encryption Technologies for End User Devices |
| ISO/IEC 27031:2011 | แนวทาง ICT readiness for business continuity | BC ICT readiness |
| ISO 22301:2012 | มาตรฐานระบบบริหารความต่อเนื่องทางธุรกิจ | BCM systems standard |
| GPG (BCI) | แนวปฏิบัติที่ดีของ Business Continuity Institute | Good Practice Guidelines |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Encryption (file/container/database/partition/disk level) | ปกป้อง Confidentiality / Data at rest | หน้า 4, 18 |
| TLS, IPSec, VPN | เข้ารหัส Data in transit; TLS ใช้เป็น compensating control แทน VPN | หน้า 16, 18 |
| Access control, Data classification | ปกป้อง C และ I | หน้า 4–5 |
| Version control | ปกป้อง Integrity | หน้า 5 |
| Hash, MAC, Digital signature | ตรวจสอบ Integrity | หน้า 5 |
| Firewall, IDS, Authentication | Technical controls (IDS = detective) | หน้า 13, 15 |
| Virus scanners, Patch management, Rule-based access control, Account management, DMZ, VPN | ชั้นใน Defense in depth | หน้า 11 |
| Biometrics, CCTV, Locks, Fencing, Lighting, Motion detector, Security guards | Physical/technical controls | หน้า 13, 15–16 |
| Server images, Data backup, Offsite facility | Corrective/Recovery controls | หน้า 15–16 |
| Honeypot | ถูกประเมินประสิทธิภาพในตัวอย่าง qualitative analysis | หน้า 48 |
| Security Logs | ฟังก์ชัน control (ข้อ 2.2) | หน้า 20 |
| Frameworks: NIST SP 800-39, 800-30, 800-34, 800-111, FRAP, OCTAVE, ISO/IEC 27005, 27031, ISO 22301 | กรอบ/มาตรฐานบริหารความเสี่ยงและ BCP | หน้า 18, 25–26, 35, 67–70 |
| สูตรคำนวณ | SLE = AV×EF, ALE = SLE×ARO, Control Value | หน้า 38–41, 51–52 |

### จุดที่น่าจะออกสอบ
- **CIA Triad** — ความหมาย + Protection ของแต่ละตัว (C: Encryption/Access control/Data classification; I: Access control/Version control/Hash-MAC-Digital signature; A: Proper environment/Redundancy/BCP)
- **Security through obscurity ไม่ใช่ security** + ตัวอย่าง (กุญแจใต้พรม, proprietary encryption)
- **Defense in depth** — ความหมายและลำดับชั้นในแผนภาพ
- **3 Control types** และ **6 Control functionalities** + ตัวอย่าง (จับคู่ เช่น IDS/Security logs/Job rotation = Detective; Lighting/Warning banner = Deterrent; TLS แทน VPN = Compensating; Backup = Recovery)
- **Cybersecurity Cube** 3 มิติ และ **Data states** + การป้องกันแต่ละสถานะ
- **NIST SP 800-39**: 3 tiers และ 4 components (Frame, Assess, Respond, Monitor)
- ต่างระหว่าง **Risk assessment vs Risk analysis**, 4 goals of risk analysis
- ขั้นของ Successful risk assessment (เริ่มจาก senior management) และ 4 คำถาม (threat event, impact, frequency, certainty)
- ปัจจัยการกำหนด **Asset value** + โจทย์ข้อ 2.4 (ไม่รวมค่าแอนตี้ไวรัส = 120,000)
- **คำนวณ SLE, ALE, Control Value** (ตัวอย่าง $150,000 × 0.25 = $37,500; × 0.1 = $3,750; 3,750−1,000−750 = $2,000) — แปลงความถี่เป็น ARO (1 ครั้ง/10 ปี = 0.1)
- **Uncertainty** = 100% − confidence
- **Quantitative vs Qualitative** — ตารางคุณลักษณะหน้า 49 และ risk matrix หน้า 47
- FRAP (ทีละระบบ) vs OCTAVE (องค์รวม)
- **Total risk vs Residual risk** + conceptual formulas
- **4 วิธีจัดการความเสี่ยง** (Avoid, Reduce, Transfer, Accept) + ตัวอย่าง
- **DRP vs BCP vs BCM** และ **7 ขั้น NIST SP 800-34** (BIA อยู่ขั้นที่ 2), BCP เป็น living document
- BCP สนับสนุน **Availability** (ข้อ 2.6); Accessibility ไม่ใช่ส่วนของ CIA
- Responsibility (ผู้ดูแล) vs Accountability (ผู้บริหารสูงสุด) — ข้อ 2.3

---

## Cybersecurity Essentials 3.0 — Module 02: Securing Networks (18 หน้า)

### ภาพรวม
Module 2 (Cisco) อธิบายหลักการ network security แบ่งเป็น 2 หัวข้อ: **2.1 Current State of Affairs** (เครือข่ายเป็นเป้าหมาย, เหตุผลของ network security, attack vectors, data loss vectors) และ **2.2 Who is Attacking Our Network?** (threat/vulnerability/attack surface/exploit/risk, 4 กลยุทธ์จัดการความเสี่ยง, ประเภท hacker และวิวัฒนาการของ threat actors, cybercriminals, cybersecurity tasks, IOC/IOA, และการแบ่งปันข้อมูลภัยคุกคามของ CISA)

### เนื้อหาละเอียด

#### Module Objectives (หน้า 2)
- Module Objective: Explain network security principles
- Topics: **Current State of Affairs** — อธิบาย threats, vulnerabilities, attacks ในโดเมนต่างๆ; **Who is Attacking Our Network?** — อธิบายวิวัฒนาการของ network threats

#### 2.1 Current State of Affairs (หน้า 3–7)
- **Networks Are Targets** (หน้า 4): (โน้ตลายมือบนหัวสไลด์ อ่านได้บางส่วน: เกี่ยวกับ attack surface ที่ attacker ใช้) เครือข่ายถูกโจมตีเป็นประจำ; **Kaspersky** (สไลด์สะกด Kapersky) มี **Cyberthreat Real-Time Map** แสดงการโจมตีปัจจุบัน โดยข้อมูลมาจากผลิตภัณฑ์ของ Kaspersky ทั่วโลก; มีเครื่องมือคล้ายกันค้นได้ด้วยคำว่า "cyber threat maps"
- **Reasons for Network Security** (หน้า 5):
  - Network security เกี่ยวข้องโดยตรงกับ **business continuity**
  - การเจาะระบบอาจรบกวน e-commerce, ทำข้อมูลธุรกิจหาย, คุกคาม privacy, ทำลาย integrity ของข้อมูล
  - ผลคือสูญรายได้, ถูกขโมยทรัพย์สินทางปัญญา, ถูกฟ้องร้อง, แม้แต่คุกคามความปลอดภัยสาธารณะ
  - ต้องอาศัยความเฝ้าระวัง (vigilance) ของผู้เชี่ยวชาญ
  - ตัวอย่างเครื่องมือช่วย: **Cisco Talos Intelligence Group website**, **Cisco Product Security Incident Response Team (PSIRT)**
- **Vectors of Network Attacks** (หน้า 6):
  - **Attack vector** = เส้นทางที่ threat actor ใช้เข้าถึง server, host หรือ network
  - มาได้ทั้ง **ภายใน (internal)** และ **ภายนอก (external)**
  - ผู้ใช้ภายใน (พนักงาน) อาจตั้งใจหรือไม่ตั้งใจ: ขโมย/คัดลอกข้อมูลลับไปยัง removable media, email, messaging; compromise servers/อุปกรณ์เครือข่ายภายใน; ตัดการเชื่อมต่อสำคัญจนเครือข่ายล่ม; เสียบ USB ติดเชื้อกับเครื่ององค์กร
  - **Internal threats อาจสร้างความเสียหายมากกว่า external threats**
- **Data Loss** (หน้า 7) — Data loss vectors:
  | Vector | คำอธิบาย |
  |---|---|
  | **Email/Social Networking** | vector ที่พบบ่อยที่สุด คือ instant messaging และ social media — อีเมล/IM ที่ถูกดักอาจเปิดเผยข้อมูลลับ |
  | **Unencrypted Devices** | laptop องค์กรที่ถูกขโมยมักมีข้อมูลลับ ถ้าไม่เข้ารหัส ขโมยดึงข้อมูลได้ |
  | **Cloud Storage Devices** | เก็บบน cloud มีประโยชน์ แต่ข้อมูลอาจหลุดถ้า access ถูก compromise จาก security settings ที่อ่อน |
  | **Removable Media** | พนักงานโอนข้อมูลลง USB โดยไม่ได้รับอนุญาต หรือ USB ที่มีข้อมูลสำคัญสูญหาย |
  | **Hard Copy** | ต้องทำลายข้อมูลให้ถูกวิธี เช่น **shred** เอกสารลับ มิฉะนั้นขโมยอาจเก็บรายงานที่ทิ้งไปได้ |
  | **Improper Access Control** | **Passwords คือ first line of defense** — รหัสผ่านถูกขโมยหรืออ่อนทำให้เข้าถึงข้อมูลได้ง่าย |

#### 2.2 Who is Attacking Our Network? (หน้า 8–18)
- **Threat, Vulnerability, and Risk** (หน้า 9) — ผู้โจมตีต้องการ assets (data, intellectual property, servers, computers, smartphones, tablets ฯลฯ)
  | Term | Explanation |
  |---|---|
  | **Threat** | อันตรายที่อาจเกิดต่อ asset เช่น data หรือ network |
  | **Vulnerability** | จุดอ่อนในระบบหรือการออกแบบที่ threat อาจ exploit |
  | **Attack surface** | ผลรวมของช่องโหว่ทั้งหมดในระบบที่ผู้โจมตีเข้าถึงได้ — จุดต่างๆ ที่ผู้โจมตีเข้ามาและดึงข้อมูลออกไปได้ |
  | **Exploit** | กลไกที่ใช้ vulnerability เพื่อ compromise asset; มี **remote exploit** (ทำผ่านเครือข่าย ไม่ต้องมีสิทธิ์/บัญชีในระบบเป้าหมายก่อน) และ **local exploit** (ผู้โจมตีมีสิทธิ์ user/admin ในระบบอยู่แล้ว — *ไม่จำเป็นต้องมี physical access*) |
  | **Risk** | ความน่าจะเป็นที่ threat หนึ่งจะ exploit vulnerability ของ asset และเกิดผลที่ไม่พึงประสงค์ |
- **4 Risk Management Strategies** (หน้า 10):
  | Strategy | Explanation |
  |---|---|
  | **Risk acceptance** | เมื่อต้นทุนการจัดการความเสี่ยงสูงกว่าต้นทุนของความเสี่ยงเอง — ยอมรับและไม่ทำอะไร |
  | **Risk avoidance** | หลีกเลี่ยงโดยกำจัดกิจกรรม/อุปกรณ์ที่ก่ออันตราย — แต่ประโยชน์จากกิจกรรมนั้นก็หายไปด้วย |
  | **Risk reduction** | ลดการเผชิญหรือผลกระทบของความเสี่ยง — **ใช้มากที่สุด**; ต้องประเมินต้นทุนความสูญเสีย, กลยุทธ์ลดความเสี่ยง และประโยชน์จากกิจกรรม |
  | **Risk transfer** | โอนความเสี่ยงบางส่วนหรือทั้งหมดให้บุคคลที่สาม เช่น **บริษัทประกัน** |
- **Hacker vs. Threat Actor** (หน้า 11–12)
  - คำว่า "hacker" มีหลายความหมาย: โปรแกรมเมอร์เก่งที่พัฒนา/ปรับปรุงโปรแกรม; ผู้เชี่ยวชาญเครือข่ายที่ใช้ทักษะทำให้เครือข่ายไม่ถูกโจมตี; ผู้พยายามเข้าถึงอุปกรณ์บนอินเทอร์เน็ตโดยไม่ได้รับอนุญาต; ผู้รันโปรแกรมเพื่อทำให้เครือข่ายช้า/ใช้ไม่ได้ หรือทำลายข้อมูลบน server
  - **White hat** — ethical hacker ใช้ทักษะเพื่อสิ่งดี ถูกจริยธรรมและกฎหมาย เช่น ทำ **penetration tests** เพื่อหาช่องโหว่
  - **Grey hat** — ทำผิดกฎหมาย/ไม่ถูกจริยธรรม แต่ไม่ใช่เพื่อประโยชน์ส่วนตัวหรือสร้างความเสียหาย เช่น เจาะระบบโดยไม่ได้รับอนุญาตแล้วเปิดเผยช่องโหว่ต่อสาธารณะ
  - **Black hat** — อาชญากรไร้จริยธรรม เจาะระบบเพื่อผลประโยชน์ส่วนตัวหรือเจตนาร้าย
- **Evolution of Threat Actors** (หน้า 13):
  | Threat Actor | Explanation |
  |---|---|
  | **Script kiddies** | เกิดช่วงปี 1990s — วัยรุ่น/ผู้ไม่มีประสบการณ์ ใช้ scripts, tools, exploits ที่มีอยู่แล้วสร้างความเสียหาย มักไม่ใช่เพื่อเงิน |
  | **Vulnerability brokers** | มักเป็น grey hat ที่ค้นหา exploits แล้วรายงาน vendor บางครั้งเพื่อรางวัล |
  | **Hacktivists** | grey hat ที่รวมตัวประท้วงแนวคิดการเมือง/สังคม — โพสต์บทความ วิดีโอ, leak ข้อมูลลับ, ทำ **DDoS** |
  | **Cybercriminals** | black hat ทำงานอิสระหรือให้องค์กรอาชญากรรมไซเบอร์ ขโมยเงินหลายพันล้านดอลลาร์ต่อปี |
  | **State-sponsored** | ขโมยความลับรัฐบาล, รวบรวมข่าวกรอง, ก่อวินาศกรรมเครือข่ายรัฐบาลต่างชาติ กลุ่มก่อการร้าย และบริษัท; ประเทศส่วนใหญ่มีส่วนร่วมบ้าง; เป็น white หรือ black hat ขึ้นกับมุมมอง |
- **Cybercriminals** (หน้า 14): มีแรงจูงใจหาเงินด้วยทุกวิธี; มักได้รับเงินทุนจากองค์กรอาชญากรรม; ดำเนินการใน **underground economy** ซื้อขาย exploits/tools, ข้อมูลส่วนบุคคล และทรัพย์สินทางปัญญาที่ขโมยมา; เป้าหมายคือธุรกิจขนาดเล็ก ผู้บริโภค องค์กรใหญ่ และอุตสาหกรรม
- **Cybersecurity Tasks** (หน้า 15): (โน้ตลายมือ: "ทำ checklist", "Shared responsibility") threat actors เล็ง end devices ที่มีช่องโหว่ของผู้ใช้บ้าน SMB และองค์กรใหญ่; ต้องสร้าง cybersecurity awareness; **Cybersecurity is a shared responsibility**; องค์กรต้องปฏิบัติ cybersecurity tasks ตาม checklist ในภาพ: Trustworthy IT vendor, Security software up-to-date, Regular penetration tests, Backup to cloud and hard disk, Periodically change WIFI password, Security policy up-to-date, Enforce use of strong passwords, Two factor authentication
- **Cyber Threat Indicators** (หน้า 16):
  - **IOC (Indicators of Compromise)** — การแบ่งปัน IOC ป้องกันการโจมตีได้มาก; IOC เช่น ลักษณะของไฟล์มัลแวร์, IP address ของ server ที่ใช้โจมตี, ชื่อไฟล์, การเปลี่ยนแปลงลักษณะเฉพาะของซอฟต์แวร์บนเครื่อง; ช่วยระบุว่าเกิดอะไรขึ้นในการโจมตีและสร้างการป้องกัน
  - **IOA (Indicators of Attack)** — เน้น **แรงจูงใจ** และวิธีที่ผู้โจมตีใช้/จะใช้เจาะช่องโหว่; สนใจ **กลยุทธ์** ของผู้โจมตี → สร้างแนวทาง **proactive** แทนการตอบสนองต่อภัยเดี่ยว; ป้องกันกลยุทธ์ได้ = ป้องกันการโจมตีในอนาคตที่ใช้กลยุทธ์เดียวกัน
- **Threat Sharing and Building Cybersecurity Awareness** (หน้า 17–18):
  - **CISA** นำการแบ่งปันข้อมูลแบบอัตโนมัติให้องค์กรรัฐและเอกชน **ฟรี** ผ่านระบบ **AIS (Automated Indicator Sharing)** — แบ่งปัน attack indicators ระหว่างรัฐบาลสหรัฐฯ กับเอกชนทันทีที่ยืนยันภัยได้
  - CISA และ **NCSA (National Cyber Security Alliance)** จัดแคมเปญประจำปีทุก **เดือนตุลาคม** ชื่อ **"National Cybersecurity Awareness Month" (NCASM)** — หัวข้อ: Social media safety, Updating privacy settings, Awareness of device app security, Keeping software up-to-date, Safe online shopping, Wi-Fi safety, Protecting customer data
  - ธีมปีนี้ (ตามสไลด์): **"Building a Cyber Strong America"** — เสริมความแข็งแกร่งโครงสร้างพื้นฐานต่อภัยไซเบอร์ (resilience and security) (ลิงก์ cisa.gov/cybersecurity-awareness-month)

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Network security | ความปลอดภัยของเครือข่าย เกี่ยวข้องกับ business continuity | Protecting networks; tied to business continuity |
| Cyberthreat Real-Time Map | แผนที่แสดงการโจมตีแบบเรียลไทม์ (Kaspersky) | Interactive live attack map |
| Attack vector | เส้นทางที่ผู้โจมตีใช้เข้าถึงระบบ (ภายใน/ภายนอก) | Path to access a server, host, or network |
| Internal / External threat | ภัยจากภายใน (อาจเสียหายมากกว่า) / ภัยจากภายนอก | Threat origin |
| Data loss | ข้อมูลรั่วไหล/สูญหาย | Loss of data through vectors |
| Data loss vectors | Email/Social, Unencrypted devices, Cloud, Removable media, Hard copy, Improper access control | Common ways data is lost |
| Threat | อันตรายที่อาจเกิดต่อ asset | Potential danger to an asset |
| Vulnerability | จุดอ่อนในระบบ/การออกแบบ | Weakness a threat could exploit |
| Attack surface | ผลรวมช่องโหว่ทั้งหมดที่ผู้โจมตีเข้าถึงได้ | Total sum of accessible vulnerabilities |
| Exploit (remote / local) | กลไกใช้ช่องโหว่; ระยะไกลไม่ต้องมีบัญชี / ภายในมีสิทธิ์อยู่แล้ว | Mechanism to leverage a vulnerability |
| Risk | ความน่าจะเป็นที่ threat จะ exploit ช่องโหว่และเกิดผลเสีย | Likelihood of undesirable consequence |
| Risk acceptance / avoidance / reduction / transfer | ยอมรับ / หลีกเลี่ยง / ลด (ใช้มากสุด) / โอน | 4 risk management strategies |
| Hacker | แฮกเกอร์ (หลายความหมาย) | Varied meanings |
| Threat actor | ผู้ก่อภัยคุกคาม | Entity carrying out attacks |
| White / Grey / Black hat | แฮกเกอร์สายขาว (ถูกกฎหมาย) / เทา / ดำ (อาชญากร) | Hacker categories |
| Penetration test | การทดสอบเจาะระบบ | Authorized attack to find vulnerabilities |
| Script kiddies | มือใหม่ใช้เครื่องมือสำเร็จรูป (1990s) | Inexperienced actors using existing tools |
| Vulnerability brokers | grey hat ที่หา exploit แล้วรายงาน vendor เพื่อรางวัล | Discover and report exploits |
| Hacktivists | grey hat ประท้วงการเมือง/สังคม | Politically/socially motivated |
| Cybercriminals | black hat หาเงิน | Financially motivated |
| State-sponsored | แฮกเกอร์ที่รัฐสนับสนุน | Government-backed actors |
| Underground economy | เศรษฐกิจใต้ดินซื้อขาย exploits/ข้อมูล | Black market for exploits/data |
| Shared responsibility | ความปลอดภัยเป็นความรับผิดชอบร่วมกันของทุกคน | All users must practice |
| IOC | ตัวบ่งชี้ว่าระบบถูกเจาะแล้ว | Indicators of Compromise |
| IOA | ตัวบ่งชี้การโจมตี เน้นแรงจูงใจและกลยุทธ์ (proactive) | Indicators of Attack |
| CISA | หน่วยงานความมั่นคงไซเบอร์สหรัฐฯ | Cybersecurity and Infrastructure Security Agency |
| AIS | ระบบแบ่งปันตัวบ่งชี้การโจมตีอัตโนมัติ | Automated Indicator Sharing |
| NCSA | พันธมิตรความมั่นคงไซเบอร์แห่งชาติ (สหรัฐฯ) | National Cyber Security Alliance |
| NCASM | เดือนรณรงค์ความตระหนักด้านไซเบอร์ (ตุลาคม) | National Cybersecurity Awareness Month |
| Cisco Talos | กลุ่มข่าวกรองภัยคุกคามของ Cisco | Talos Intelligence Group |
| PSIRT | ทีมตอบสนองเหตุด้านความปลอดภัยผลิตภัณฑ์ของ Cisco | Product Security Incident Response Team |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Kaspersky Cyberthreat Real-Time Map | แสดงการโจมตีเครือข่ายปัจจุบันแบบ interactive | ค้นหา "cyber threat maps" (หน้า 4) |
| Cisco Talos Intelligence Group website | ช่วยพัฒนาและใช้เทคนิคลดภัยคุกคาม (threat intelligence) | หน้า 5 |
| Cisco PSIRT | ทีม/แหล่งข้อมูลตอบสนองเหตุความปลอดภัยผลิตภัณฑ์ | หน้า 5 |
| CISA AIS (Automated Indicator Sharing) | แบ่งปัน attack indicators รัฐ–เอกชน ฟรี | หน้า 17 |
| Cybersecurity checklist (2FA, strong passwords, pen test, backup ฯลฯ) | งาน cybersecurity ที่องค์กรควรทำ | หน้า 15 |

### จุดที่น่าจะออกสอบ
- **Attack vector** นิยาม และ **internal threats อาจเสียหายมากกว่า external** + ตัวอย่างสิ่งที่พนักงานทำได้
- **Data loss vectors 6 ประเภท** — vector ที่พบบ่อยที่สุด = Email/IM/social media; Passwords = first line of defense; Hard copy ต้อง shred
- นิยาม **Threat / Vulnerability / Attack surface / Exploit / Risk** (โดยเฉพาะ attack surface และ remote vs local exploit — local ไม่จำเป็นต้องมี physical access)
- **4 risk management strategies** — Risk reduction ใช้มากที่สุด; Transfer = ประกัน; Acceptance เมื่อต้นทุนจัดการสูงกว่าความเสี่ยง
- **White / Grey / Black hat** + ตัวอย่าง grey hat (เจาะแล้วเปิดเผยช่องโหว่)
- **Evolution of threat actors 5 ประเภท** (Script kiddies 1990s, Vulnerability brokers, Hacktivists ใช้ DDoS, Cybercriminals, State-sponsored)
- **IOC vs IOA** (IOC = หลักฐานการเจาะ เช่น hash/IP/ชื่อไฟล์; IOA = แรงจูงใจ/กลยุทธ์ → proactive)
- **CISA + AIS**, NCSA, **NCASM เดือนตุลาคม**
- Cybersecurity is a **shared responsibility**

---

## Cybersecurity Essentials 3.0 — Module 03: Attacking the Foundation (25 หน้า)

### ภาพรวม
Module 3 (Cisco) อธิบายว่าจุดอ่อนของ TCP/IP ทำให้เกิดการโจมตีเครือข่ายได้อย่างไร แบ่ง 3 หัวข้อ: **3.1 IP PDU Details** (โครงสร้าง header IPv4/IPv6), **3.2 IP Vulnerabilities** (ICMP attacks, DoS/DDoS, amplification/reflection — Smurf, IP/MAC address spoofing, MiTM, session hijacking) และ **3.3 TCP and UDP Vulnerabilities** (TCP header, บริการของ TCP, three-way handshake, SYN flood, TCP reset, TCP session hijacking, UDP และ UDP flood)

### เนื้อหาละเอียด

#### Module Objectives (หน้า 2)
- Module Objective: Explain how TCP/IP vulnerabilities enable network attacks
- Topics: IP PDU Details (IPv4/IPv6 header structure), IP Vulnerabilities, TCP and UDP Vulnerabilities

#### 3.1 IP PDU Details (หน้า 3–7)
- **IPv4 and IPv6** (หน้า 4):
  - IP เป็น **Layer 3 connectionless protocol** — ส่ง packet จาก host ไปปลายทางผ่านเครือข่ายที่เชื่อมกัน
  - **ไม่ได้ออกแบบให้ติดตาม/จัดการ flow ของ packets** — ถ้าต้องการ ทำโดย **TCP ที่ Layer 4**
  - **IP ไม่ตรวจสอบว่า source IP address มาจากต้นทางนั้นจริง** → ผู้โจมตีส่ง packet ด้วย **spoofed source IP** และแก้ไขฟิลด์อื่นใน header ได้ → นักวิเคราะห์ต้องเข้าใจฟิลด์ใน header
- **The IPv4 Packet Header** (หน้า 5–6):
  | Field | คำอธิบาย (ตามไฟล์) |
  |---|---|
  | **Version** | 4 bits ค่า **0100** = IPv4 |
  | **Internet Header Length (IHL)** | 4-bit field; header ขั้นต่ำ **20 bytes** |
  | **Differentiated Services (DS/DiffServ)** | 8 bits กำหนด priority; 6 bits แรก = **DSCP**, 2 bits สุดท้าย = **ECN** |
  | **Total length** | ความยาว packet (header + data) ขนาด 2 bytes → สูงสุด **65,535 bytes** (จริงๆ เล็กกว่านี้มาก) |
  | **Identification, Flag, Fragment offset** | ใช้ **fragment** และประกอบ (reassemble) packet เมื่อเส้นทางรองรับขนาดไม่ได้ |
  | **Time-to-Live (TTL)** | 8 bits จำกัดอายุ packet; ลดลง 1 ทุก router; ถึง 0 → router ทิ้ง packet และส่ง **ICMP Time Exceeded** กลับไปที่ source |
  | **Protocol** | 8 bits ระบุ protocol ชั้นถัดไป (ชนิด payload) |
  | **Header checksum** | ค่าคำนวณจาก header เพื่อตรวจ error ระหว่างส่ง |
  | **Source IPv4 Address** | 32 bits — **เป็น unicast เสมอ** |
  | **Destination IPv4 Address** | 32 bits |
  | **Options and Padding** | 0 ถึงพหุคูณของ 32 bits; ถ้าไม่ครบเติม 0 (padding) |
- **The IPv6 Packet Header** (หน้า 7):
  | Field | คำอธิบาย |
  |---|---|
  | **Version** | 4 bits ค่า **0110** = IPv6 |
  | **Traffic Class** | 8 bits เทียบเท่า DS ของ IPv4 |
  | **Flow Label** | 20 bits — packets ที่มี flow label เดียวกันได้รับการจัดการแบบเดียวกันจาก router |
  | **Payload Length** | 16 bits ความยาวส่วนข้อมูล |
  | **Next Header** | 8 bits เทียบเท่า Protocol ของ IPv4 |
  | **Hop Limit** | 8 bits แทน TTL; ลด 1 ทุก router; ถึง 0 → ทิ้ง และส่ง **ICMPv6 Time Exceeded** |
  | **Source IPv6 Address** | 128 bits |
  | **Destination IPv6 Address** | 128 bits |

#### 3.2 IP Vulnerabilities (หน้า 8–15)
- **ภาพรวมการโจมตี IP** (หน้า 9):
  | IP Attack | Description |
  |---|---|
  | **ICMP attacks** | ใช้ ICMP echo (ping) ค้นหา subnets/hosts ในเครือข่ายที่ป้องกัน, ทำ DoS flood, แก้ routing table ของ host |
  | **DoS attacks** | ทำให้ผู้ใช้ที่ถูกต้องเข้าถึงข้อมูลหรือบริการไม่ได้ |
  | **DDoS attacks** | เหมือน DoS แต่โจมตีพร้อมกันประสานกันจาก **หลายเครื่องต้นทาง** |
  | **Address spoofing attacks** | ปลอม source IP เพื่อทำ blind หรือ non-blind spoofing |
  | **Man-in-the-middle (MiTM)** | แทรกตัวระหว่างต้นทาง–ปลายทาง เพื่อ monitor, capture, control การสื่อสารแบบโปร่งใส — แอบฟัง หรือแก้ไข packet แล้วส่งต่อ |
  | **Session hijacking** | เข้าถึงเครือข่ายทางกายภาพแล้วใช้ MiTM ยึด session |
- **ICMP Attacks** (หน้า 10–11):
  - ICMP ส่ง diagnostic messages และรายงาน error เมื่อ routes/hosts/ports ใช้ไม่ได้; **ping** = ICMP echo request ที่ผู้ใช้สร้างเพื่อตรวจ connectivity
  - ผู้โจมตีใช้ ICMP ทำ **reconnaissance และ scanning** — map network topology, หา host ที่ active, **OS fingerprinting**, หาสถานะ firewall; และใช้ทำ DoS/DDoS (เช่น **ICMP flood**)
  | ICMP Message | การใช้โจมตี |
  |---|---|
  | **ICMP echo request and echo reply** | Host verification และ DoS attacks |
  | **ICMP unreachable** | Network reconnaissance และ scanning attacks |
  | **ICMP mask reply** | Map internal IP network |
  | **ICMP redirects** | หลอก host ให้ส่ง traffic ทั้งหมดผ่านอุปกรณ์ที่ถูกยึด → สร้าง **MiTM** |
  | **ICMP router discovery** | ฉีด route ปลอม (bogus route entries) เข้า routing table ของเป้าหมาย |
  - โน้ตลายมือ (หน้า 11): ข้าง echo — แก้ด้วย firewall ปิด ping ได้; ข้าง mask reply — ใช้ทำ mapping; ข้าง router discovery — เกี่ยวกับ gateway/router ในเครือข่าย
  - การป้องกัน: ใช้ **ICMP ACL filtering** เข้มงวดที่ขอบเครือข่าย (network edge) เพื่อกัน ICMP probing จากอินเทอร์เน็ต; **Firewalls และ IDS** ควรตรวจจับและแจ้งเตือนนักวิเคราะห์
- **Video — Amplification, Reflection, and Spoofing Attacks** (หน้า 12) — อธิบาย amplification/reflection/spoofing และความต่าง non-blind vs blind spoofing
- **Amplification and Reflection Attacks** (หน้า 13): ผู้โจมตีใช้เทคนิค amplification และ reflection สร้าง DoS — ตัวอย่างคือ **Smurf attack**: (1) ผู้โจมตีส่ง **ICMP echo request ที่ source = IP ของเหยื่อ** ไปยังเครือข่าย → (2) หลาย host ส่ง **ICMP echo replies (destination = IP ของเหยื่อ)** กลับไปท่วมเหยื่อ (โน้ตลายมือข้าง Smurf attack: "มี Tool")
- **Address Spoofing Attacks** (หน้า 14–15):
  - **IP address spoofing** — สร้าง packet ที่ source IP ปลอม เพื่อซ่อนตัวตนหรือปลอมเป็นผู้ใช้ที่ถูกต้อง
  - **Non-blind spoofing** — ผู้โจมตี *เห็น* traffic ระหว่าง host กับเป้าหมาย ใช้ตรวจ reply packet จากเหยื่อ
  - **Blind spoofing** — ผู้โจมตี *มองไม่เห็น* traffic; ใช้ใน **DoS attacks**
  - **MAC address spoofing** — เมื่อผู้โจมตีอยู่ในเครือข่ายภายใน เปลี่ยน MAC ของตนให้ตรงกับ MAC ของเป้าหมาย → **switch เขียนทับ CAM table entry** ผูก MAC นั้นกับพอร์ตใหม่ (ตัวอย่างภาพ: Server MAC AABBCC อยู่ Port 1, ผู้โจมตีปลอม AABBCC ที่ Port 2) → switch ส่ง frames ของเป้าหมายไปยังผู้โจมตี
  - โน้ตลายมือ (หน้า 15): switch ทำงานที่ Layer 2 ใช้ MAC address; แก้ MAC table

#### 3.3 TCP and UDP Vulnerabilities (หน้า 16–25)
- **TCP Segment Header** (หน้า 17) — อยู่ถัดจาก IP header; ฟิลด์ (bits): Source Port (16), Destination Port (16), Sequence Number (32), Acknowledgment Number (32), Header Length (4), Reserved (6), **Control Bits (6)**, Window (16), Checksum (16), Urgent (16), Options (0 or 32 if any), แล้วต่อด้วย Application Layer Data; header ส่วนหลัก = **20 Bytes** (โน้ตลายมือที่ Control Bits: SYN / ACK / TERMINATE)
- **TCP Services** (หน้า 18):
  - **Reliable delivery** — ใช้ acknowledgments รับประกันการส่ง; ไม่ได้ ACK ทันเวลา → retransmit; การรอ ACK อาจทำให้ล่าช้ามาก
  - **Flow control** — แก้ปัญหาข้างต้นโดย ACK หลาย segment พร้อมกันแทนทีละ segment
  - **Stateful communication** — เกิดระหว่าง **TCP three-way handshake** ซึ่งเปิด connection ก่อนส่งข้อมูล
- **Three-way handshake** (หน้า 19, ภาพ):
  1. Client ส่ง **SYN** (SEQ=100, CTL=SYN)
  2. Server ส่ง **SYN, ACK** (SEQ=300, ACK=101, CTL=SYN,ACK)
  3. Client ส่ง **ACK** → Established (SEQ=101, ACK=301, CTL=ACK)
- **TCP Attacks** (หน้า 20–21):
  - **TCP SYN Flood attack** — exploit three-way handshake: ผู้โจมตีส่ง SYN จำนวนมากด้วย **spoofed source IP แบบสุ่ม** → เป้าหมายตอบ SYN-ACK ไปยัง IP ปลอมและรอ ACK → ไม่มีคำตอบกลับ → เป้าหมายรับผู้ใช้จริงไม่ได้เพราะเต็มไปด้วย **half-open TCP connections** (โน้ตลายมือ: server รับ request แล้วต้องจองหน่วยความจำ (memory) ไว้รอ จน memory เต็ม)
  - **TCP reset attack** — TCP ปิด connection ปกติด้วย **four-way exchange** (คู่ FIN และ ACK จากแต่ละฝั่ง); แต่ connection จะถูกตัดทันทีเมื่อได้รับ **RST bit** → ผู้โจมตีส่ง spoofed packet ที่มี TCP RST ไปยังปลายทางหนึ่งหรือทั้งสอง
  - **การปิด session แบบ four-way** (หน้า 21, ภาพ host A–B 4 ขั้น): (1) client ไม่มีข้อมูลแล้ว ส่ง **FIN** → server ส่ง **ACK** (ปิด session client→server) → (2) server ส่ง **FIN** → (3) client ตอบ **ACK**
  - **TCP session hijacking** — ผู้โจมตียึด host ที่ authenticate แล้วขณะสื่อสารกับเป้าหมาย; ต้อง **spoof IP ของ host หนึ่ง, ทำนาย sequence number ถัดไป, และส่ง ACK** ไปยังอีก host; ถ้าสำเร็จ **ส่งข้อมูลได้แต่รับข้อมูลจากเป้าหมายไม่ได้**
- **UDP Segment Header and Operation** (หน้า 22–23):
  - UDP ใช้โดย **DNS, DHCP, TFTP, NFS, SNMP** และแอป real-time เช่น media streaming, **VoIP**
  - เป็น **connectionless** transport protocol, overhead ต่ำกว่า TCP มาก (ไม่มี retransmission, sequencing, flow control), segment structure เล็กกว่า TCP
  - หมายเหตุ: UDP แบ่งข้อมูลเป็น **datagrams** แต่นิยมเรียกรวมว่า "segment"
  - "Unreliable" ไม่ได้แปลว่าแอปที่ใช้ UDP ไม่น่าเชื่อถือหรือ UDP ด้อยกว่า — หมายถึงฟังก์ชันเหล่านั้นไม่มีใน transport layer ต้องทำที่อื่นถ้าต้องการ
  - เหมาะกับ simple request/reply เช่น **DHCP** (ถ้าใช้ TCP จะสร้าง traffic ไม่จำเป็น; ถ้าไม่ได้คำตอบ อุปกรณ์จะส่งคำขอซ้ำเอง)
- **UDP Attacks** (หน้า 24–25):
  - UDP **ไม่มี encryption โดยค่าเริ่มต้น** → ใครก็เห็น แก้ไข และส่งต่อ traffic ได้
  - การแก้ข้อมูลทำให้ **16-bit checksum** เปลี่ยน แต่ checksum เป็น **optional** ไม่ได้ใช้เสมอ; ถ้าใช้ ผู้โจมตีก็คำนวณ checksum ใหม่ใส่ header ได้ → ปลายทางเห็นว่า checksum ตรงโดยไม่รู้ว่าถูกแก้ (การโจมตีนี้ไม่ค่อยพบ)
  - **UDP Flood Attacks** — ใช้ทรัพยากรเครือข่ายจนหมด; ใช้เครื่องมือเช่น **UDP Unicorn** หรือ **Low Orbit Ion Cannon** ส่ง UDP จำนวนมาก (มักจาก spoofed host) ไปยัง server ใน subnet; โปรแกรมกวาดทุกพอร์ตหาพอร์ตที่ปิด ทำให้ server ตอบ **ICMP port unreachable** → เกิด traffic กิน bandwidth ส่วนใหญ่ → ผลคล้าย DoS

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| PDU (ในหัวข้อ "IP PDU Details") | (อธิบายเพิ่ม: Protocol Data Unit — หน่วยข้อมูลของโปรโตคอลในแต่ละชั้น) | IP PDU = IP packet header details |
| IP (IPv4 / IPv6) | โปรโตคอล Layer 3 แบบ connectionless | Internet Protocol |
| Connectionless | ไม่สร้างการเชื่อมต่อ/ไม่ติดตาม flow | No session setup or flow tracking |
| Spoofed source IP | IP ต้นทางปลอม (IP ไม่ตรวจสอบต้นทาง) | Forged source address |
| Version (0100 / 0110) | ฟิลด์ระบุเวอร์ชัน IPv4/IPv6 | 4-bit version field |
| IHL | ความยาว header IPv4 (ขั้นต่ำ 20 bytes) | Internet Header Length |
| DS / DiffServ, DSCP, ECN | ฟิลด์ priority 8 bits (DSCP 6 bits + ECN 2 bits) | Differentiated Services |
| Total length | ความยาว packet สูงสุด 65,535 bytes | IP packet length |
| Fragmentation (Identification, Flag, Fragment offset) | การแบ่ง/ประกอบ packet | Splitting/reassembling packets |
| TTL | อายุ packet ลด 1 ต่อ router | Time-to-Live |
| ICMP Time Exceeded | ข้อความเมื่อ TTL/Hop limit = 0 | Sent when packet discarded |
| Protocol / Next Header | ระบุโปรโตคอลชั้นบน (IPv4 / IPv6) | Upper-layer protocol identifier |
| Header checksum | ค่าตรวจ error ของ header | Error detection on header |
| Traffic Class | เทียบเท่า DS ใน IPv6 | IPv6 priority field |
| Flow Label | 20 bits ให้ router จัดการ packet กลุ่มเดียวกันแบบเดียวกัน | IPv6 flow identifier |
| Payload Length | ความยาวข้อมูล IPv6 (16 bits) | IPv6 payload size |
| Hop Limit | แทน TTL ใน IPv6 | IPv6 TTL equivalent |
| ICMP | โปรโตคอลส่งข้อความวินิจฉัย/แจ้ง error | Internet Control Message Protocol |
| Ping (echo request/reply) | ทดสอบ connectivity | ICMP echo |
| Reconnaissance / Scanning | การสำรวจ/สแกนเครือข่าย | Information gathering |
| OS fingerprinting | ระบุระบบปฏิบัติการของ host | Identifying host OS |
| ICMP unreachable / mask reply / redirects / router discovery | ข้อความ ICMP ที่ถูกใช้โจมตี (ดูตาราง) | ICMP abuse types |
| ACL | รายการควบคุมการเข้าถึง (กรอง ICMP ที่ขอบเครือข่าย) | Access Control List |
| IDS | ระบบตรวจจับการบุกรุก | Intrusion Detection System |
| DoS / DDoS | ปฏิเสธการให้บริการ / แบบกระจายหลายแหล่ง | (Distributed) Denial of Service |
| Amplification / Reflection | ขยายปริมาณ / สะท้อน traffic ไปยังเหยื่อ | DoS techniques |
| Smurf attack | ส่ง ICMP echo request ปลอม source เป็นเหยื่อ ให้หลาย host ตอบกลับท่วมเหยื่อ | ICMP amplification/reflection attack |
| IP address spoofing | ปลอม source IP | Forging source IP |
| Non-blind spoofing | ผู้โจมตีเห็น traffic | Attacker can see replies |
| Blind spoofing | ผู้โจมตีไม่เห็น traffic (ใช้ใน DoS) | Attacker cannot see replies |
| MAC address spoofing | ปลอม MAC ให้ตรงเป้าหมาย | Forging MAC address |
| CAM table | ตาราง MAC–port ของ switch (ถูกเขียนทับ) | Switch MAC address table |
| MiTM | การโจมตีแบบคนกลาง | Man-in-the-middle |
| Session hijacking | การยึด session | Taking over a session |
| TCP | โปรโตคอล Layer 4 แบบ reliable, stateful | Transmission Control Protocol |
| Control Bits (flags) | 6 bits: เช่น SYN, ACK, FIN, RST | TCP flags |
| Sequence / Acknowledgment Number | หมายเลขลำดับ / ตอบรับ (32 bits) | TCP sequencing fields |
| Window | ขนาดหน้าต่าง (16 bits) ใช้ใน flow control | TCP window size |
| Reliable delivery | ส่งแน่นอนด้วย ACK + retransmit | TCP service |
| Flow control | ACK หลาย segment พร้อมกัน | TCP service |
| Stateful communication | สื่อสารแบบมีสถานะผ่าน handshake | TCP service |
| Three-way handshake | SYN → SYN-ACK → ACK | TCP connection setup |
| Four-way exchange (FIN/ACK) | การปิด connection ปกติ | TCP connection teardown |
| SYN Flood | ส่ง SYN ปลอมจำนวนมาก ทำให้ half-open connections เต็ม | TCP handshake exploitation |
| Half-open connection | connection ที่รอ ACK สุดท้าย | Incomplete handshake |
| TCP reset attack (RST) | ส่ง RST ปลอมเพื่อตัด connection | Spoofed RST to terminate |
| TCP session hijacking | spoof IP + เดา sequence number + ส่ง ACK; ส่งได้แต่รับไม่ได้ | Taking over authenticated TCP session |
| UDP | โปรโตคอล transport แบบ connectionless overhead ต่ำ | User Datagram Protocol |
| Datagram | หน่วยข้อมูลของ UDP | UDP data unit |
| DNS, DHCP, TFTP, NFS, SNMP, VoIP | บริการ/แอปที่ใช้ UDP | UDP-based protocols/apps |
| UDP checksum (16-bit, optional) | ค่าตรวจสอบที่ไม่บังคับ ถูกคำนวณใหม่ได้ | Optional integrity check |
| UDP flood | ส่ง UDP จำนวนมากให้ server ตอบ ICMP port unreachable จน bandwidth เต็ม | UDP-based DoS |
| ICMP port unreachable | ข้อความตอบเมื่อพอร์ตปิด | Reply to closed UDP port |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| `ping` (ICMP echo request) | ตรวจ connectivity; ผู้โจมตีใช้ค้นหา host/subnet, ทำ ICMP flood | หน้า 9–10 |
| ICMP ACL filtering | กรอง ICMP ที่ network edge กัน probing จากอินเทอร์เน็ต | หน้า 11 |
| Firewalls / IDS | ตรวจจับการโจมตี ICMP และแจ้งเตือน | หน้า 11 |
| UDP Unicorn | เครื่องมือทำ UDP flood | หน้า 25 |
| Low Orbit Ion Cannon | เครื่องมือทำ UDP flood | หน้า 25 |
| Wikipedia ICMP (อ้างอิง) | แหล่งข้อมูลเพิ่มเติมเรื่อง ICMP | en.wikipedia.org/wiki/Internet_Control_Message_Protocol (หน้า 11) |

### จุดที่น่าจะออกสอบ
- IP เป็น **Layer 3 connectionless**, **ไม่ตรวจสอบ source IP** → spoofing ได้; การจัดการ flow เป็นหน้าที่ TCP (Layer 4)
- ฟิลด์ IPv4 header: Version **0100**, header ขั้นต่ำ **20 bytes**, DS = DSCP (6) + ECN (2), Total length สูงสุด **65,535 bytes**, **TTL** → ICMP Time Exceeded, Source IP เป็น unicast เสมอ, address **32 bits**
- ฟิลด์ IPv6: Version **0110**, Traffic Class ≈ DS, **Flow Label 20 bits**, Payload Length 16 bits, Next Header ≈ Protocol, **Hop Limit ≈ TTL**, address **128 bits**
- ตาราง **IP attacks 6 ประเภท** และตาราง **ICMP messages ที่ถูกใช้โจมตี** (redirects → MiTM; router discovery → bogus routes; mask reply → map network; unreachable → recon/scanning; echo → host verification/DoS)
- **Smurf attack** = amplification + reflection (ICMP echo request ที่ source = IP เหยื่อ)
- **Blind vs Non-blind spoofing** (blind ใช้ใน DoS) และ **MAC spoofing → CAM table ถูกเขียนทับ**
- **TCP three-way handshake** (ค่า SEQ/ACK ตามภาพ) และ **four-way FIN/ACK teardown**
- **SYN flood** (half-open connections), **TCP reset** (RST ปลอม), **TCP session hijacking** (spoof IP + predict sequence number + ACK; ส่งได้แต่รับไม่ได้)
- บริการ TCP 3 อย่าง: Reliable delivery, Flow control, Stateful communication
- UDP: connectionless, ใช้กับ DNS/DHCP/TFTP/NFS/SNMP/VoIP, ไม่มี encryption, checksum เป็น optional และคำนวณใหม่ได้
- **UDP flood** — เครื่องมือ UDP Unicorn / Low Orbit Ion Cannon, ทำให้ server ตอบ ICMP port unreachable จน bandwidth หมด
