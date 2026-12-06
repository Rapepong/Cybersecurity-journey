# Digital Forensics & Web Application Security / OWASP

> อ้างอิงเลขหน้าตามไฟล์ PDF ต้นฉบับ ข้อความที่มีป้าย "(อธิบายเพิ่ม)" คือคำอธิบายเสริมสั้น ๆ ที่ไม่ได้อยู่ในสไลด์โดยตรง

---

## 1. Digital_Forensics_v2 (37 หน้า)

ผู้บรรยาย: Jakawal Ongthongkum (GCFE, GCFA, ACE, AME, ITPE, LEVA) จาก Digital Forensics Center & Cybersecurity Coordination Center (หน้า 1)

### ภาพรวม
ไฟล์นี้แนะนำงานตรวจพิสูจน์พยานหลักฐานดิจิทัล (Digital Forensics) เริ่มจากความต่างระหว่าง Cybersecurity กับ Cybercrime จากนั้นยกตัวอย่างเคสจริงในไทย (e-Banking malware, Watering hole, Ransomware) แล้วไล่สาขาย่อยของ Digital Forensics และนิยามของ Digital Evidence
ส่วนหลักคือกระบวนการ Examination 6 ขั้น (Readiness → Evaluation → Acquisition → Analysis → Report → Review) ซึ่งมีรายละเอียดเรื่อง Live/Dead acquisition, โครงสร้าง NTFS, Cloning กับ Imaging และองค์ประกอบของรายงาน ปิดท้ายด้วยปัญหาที่พบในงานจริงทั้งด้านการจัดการและด้านเทคนิค

### เนื้อหาละเอียด

#### 1) Outline (หน้า 2)
Cybersecurity and Cybercrime → What is Digital Forensics → Example Cases → Field of Digital Forensics → Digital Evidence → Digital Forensics Examination (Readiness, Evaluation, Acquisition, Analysis, Reporting, Review) → Problems

#### 2) Cybersecurity vs Cybercrime (หน้า 3) — ตารางเปรียบเทียบ
| หัวข้อ | Cybersecurity | Cybercrime / Computer crime |
|---|---|---|
| ประเภทอาชญากรรม (Type of crimes) | เป้าหมายคือเครือข่าย/ระบบคอมพิวเตอร์ ซอฟต์แวร์ หรือฮาร์ดแวร์ | เป้าหมายคือ "คน" หรือข้อมูลของคน |
| ตัวอย่าง | Malware: Worm, Virus, Trojan, Botnet; Web attack: SQL injection, DDoS, Cross-site scripting (XSS), Brute force attack | Online fraud, romance scam, cyberbullying, hate speech, child pornography trafficking, identity theft and masquerading |
| อยู่ได้ทั้งสองฝั่ง | Ransomware, Phishing | (เหมือนกัน) |
| เหยื่อ (Victims) | องค์กรและรัฐบาล (Corporations and governments) | ครอบครัวและบุคคล (Families and individuals) |
| การรับมือ (Handling) | Incident Response, Threat Hunting, Penetration Testing, System Hardening | Investigation, Legal Proceedings (Prosecution) |
| ใช้ร่วมกันทั้งสองฝั่ง | **Digital Forensics, Threat Intelligence, Awareness Training** | (เหมือนกัน) |
| หน่วยงานที่เกี่ยวข้อง | National Cybersecurity Agency, CERT/CSIRT (ThaiCERT, TB-CERT, TiCERT, TCM-CERT) | Police, Technology Crime Suppression Division (TCSD), Department of Special Investigation (DSI) |

#### 3) Crime scene (หน้า 4) — แผนภาพ
ภาพที่เกิดเหตุมีพยานหลักฐาน 2 กลุ่ม
- **Physical**: ร่างผู้เสียชีวิต, คราบเลือด, อาวุธ (ปืน/มีด), ลายนิ้วมือ, รอยเท้า
- **Digital Forensics**: มือถือ/แท็บเล็ต, คอมพิวเตอร์, กล้อง CCTV

#### 4) What is Digital Forensics? (หน้า 5)
- **ดิจิทัลฟอเรนสิกส์ (Digital Forensics)** หรือ **การตรวจพิสูจน์พยานหลักฐานดิจิทัล** คือกระบวนการตรวจสอบข้อมูลและพยานวัตถุที่อยู่ในรูปสื่ออิเล็กทรอนิกส์ ซึ่งเกี่ยวข้องกับการกระทำความผิดหรือการโจมตีทางไซเบอร์ โดยใช้**หลักวิทยาศาสตร์และกฎหมาย**
- แบ่งเป็น **3 ขั้นตอนหลัก**
  1. การเก็บรวบรวมพยานหลักฐาน (**Acquisition**)
  2. การวิเคราะห์ (**Analysis**)
  3. การรายงานผลการตรวจพิสูจน์ (**Report**)

#### 5) Example Cases (หน้า 6–9)
**เคสที่เกี่ยวกับ พ.ร.บ.ว่าด้วยการกระทำความผิดเกี่ยวกับคอมพิวเตอร์ (หน้า 6)**
- Cyber Attack เช่น DDoS, Web Defacement, Web Phishing
- ส่งไฟล์มัลแวร์ให้ผู้อื่นโดยเจตนา เช่น ส่งผ่านโปรแกรมแชท หรือหลอกให้ดาวน์โหลดผ่านลิงก์
- ขโมยข้อมูลธุรกรรมออนไลน์ (Online Banking Malware)
- ควบคุมเครื่องคอมพิวเตอร์ (Botnet)
- เข้ารหัสข้อมูลแล้วเรียกค่าไถ่ (Ransomware)
- ให้บริการดูวิดีโอออนไลน์ที่ละเมิดลิขสิทธิ์ / ใช้ซอฟต์แวร์ละเมิดลิขสิทธิ์
- แก้ไขเนื้อหาไฟล์วิดีโอ ภาพ หรือเสียง เพื่อประโยชน์ของตนเอง
- เผยแพร่ข้อมูลชั้นความลับโดยไม่ได้รับอนุญาต
- เผยแพร่ข้อมูลเท็จจนเกิดความเสียหายต่อส่วนรวม
- พยายามปลอมตัวเป็นบุคคลอื่น

**เคสอื่น ๆ (หน้า 6):** ใช้อุปกรณ์อิเล็กทรอนิกส์ประกอบการก่ออาชญากรรม, กู้ข้อมูลในฮาร์ดดิสก์ที่ถูกลบโดยไม่ได้ตั้งใจ, กู้ข้อมูลจากโทรศัพท์มือถือที่ใช้งานไม่ได้

**กรณีที่ 1: การโจมตีผู้ใช้ e-Banking ของธนาคารไทย (หน้า 7)**
1. เหยื่อใช้โปรแกรมสนทนาออนไลน์และถูกหลอกให้รันไฟล์มัลแวร์ (มีข้อความหลอกในแชทว่า "พี่ดูรูปหนูไปก่อนละกันนะคะ")
2. มัลแวร์เชื่อมต่อและส่งข้อมูลกลับไปยัง **C&C** (เครื่องของผู้ไม่หวังดี) เช่น ข้อมูล **Keylogger** และข้อมูลส่วนตัว (สไลด์มีตัวอย่าง log ที่ keylogger จับได้ เช่น URL ธนาคาร ตามด้วย Username[Tab]Password[Enter])
3. ผู้ไม่หวังดีติดต่อขอทำซิมเบอร์มือถือของเหยื่อใหม่
4. ผู้ไม่หวังดีเข้าระบบ e-Banking ด้วยบัญชีของเหยื่อ และ SMS ยืนยันการโอนเงินถูกส่งไปที่มือถือของผู้ไม่หวังดีแทน

**กรณีที่ 2: Watering hole attack (หน้า 8)**
1. เหยื่อเปิดเว็บไซต์หนังสือพิมพ์ที่มีมัลแวร์ฝังอยู่
2. มัลแวร์ถูกติดตั้งบนเครื่องของเหยื่อโดยอัตโนมัติ
3. มัลแวร์ทำงานเมื่อเหยื่อเข้าใช้ e-banking โดยแสดงโฆษณาแจกโปรแกรม antivirus บนมือถือ เหยื่อหลงเชื่อและติดตั้ง Antivirus ปลอม ทำให้ SMS ของ e-banking ถูกขโมย
4. ผู้ไม่หวังดีเข้าระบบ e-banking แล้วขโมยเงินออกจากบัญชีเหยื่อ

(อธิบายเพิ่ม) Watering hole คือการฝังมัลแวร์ไว้ในเว็บที่กลุ่มเป้าหมายเข้าใช้เป็นประจำ แล้วรอให้เหยื่อเข้ามาเอง

**กรณีที่ 3: มัลแวร์เรียกค่าไถ่ (Ransomware) (หน้า 9)**
1. ผู้ไม่หวังดีแฮกเว็บไซต์แล้วฝังมัลแวร์ไว้ หรือส่งอีเมลที่แนบไฟล์มัลแวร์ไปหาผู้ใช้
2. ผู้ใช้เข้าเว็บที่มีมัลแวร์หรือเปิดไฟล์แนบในอีเมล
3. มัลแวร์ถูกดาวน์โหลดและติดตั้งลงในเครื่อง
4. มัลแวร์ควบคุมเครื่องและเข้ารหัสไฟล์เอกสาร เช่น .doc .xls .jpg จนผู้ใช้เปิดไฟล์ไม่ได้
5. มัลแวร์ขึ้นข้อความข่มขู่หรือหลอกให้จ่ายเงินเพื่อแลกกับวิธีถอดรหัส
6. ผู้ใช้จ่ายเงินเป็นสกุลเงินจริงหรือเงินเสมือน เช่น **Bitcoin** แล้วแต่เงื่อนไขของมัลแวร์แต่ละตัว

#### 6) Field of Digital Forensics (หน้า 10–12)
- **Computer Forensics**: Windows Forensics, Linux Forensics, Mac Forensics, File System Analysis, Memory Forensics
- **Mobile Device Forensics**: Android, iOS, **Chip-off** (หน้า 11 เป็นภาพประกอบ Chip-off)
- **Malware Forensics**
- **Network Forensics**
- **Social Media Analysis**
- **Log Analysis**
- **Database Forensics**
- **Cloud Forensics**
- **Multimedia Forensics**: Video Forensics, Audio Forensics, Voice Identification
- **Data Recovery**: Hard Disk Repairing (หน้า 12 เป็นภาพประกอบ), File Carving

(อธิบายเพิ่ม) Chip-off คือการถอดชิปหน่วยความจำออกจากแผงวงจรของอุปกรณ์เพื่ออ่านข้อมูลโดยตรง ใช้เมื่อดึงข้อมูลตามวิธีปกติไม่ได้

#### 7) Digital Evidence (หน้า 13–14)
- **พยานหลักฐานดิจิทัล (Digital Evidence)** คือข้อมูลและพยานวัตถุที่เกี่ยวข้องกับการกระทำความผิดหรือการโจมตีทางไซเบอร์ อยู่ในรูปสื่ออิเล็กทรอนิกส์หรือสื่อบันทึกข้อมูลดิจิทัล และ**เปลี่ยนแปลง แก้ไข หรือถูกทำลายได้ง่าย** (หน้า 13)
- ตัวอย่างจากภาพ (หน้า 14): แผ่น CD/DVD/Blu-ray, ปากกากล้องแอบถ่าย, กล้องวงจรปิดพร้อมเครื่องบันทึก (Hikvision), กล่อง Android TV box

#### 8) Examination — 6 ขั้นตอน (หน้า 15)
| ขั้น | ความหมาย |
|---|---|
| **Readiness** | เตรียมความพร้อมด้านบุคคล เครื่องมือ และทรัพยากรต่าง ๆ |
| **Evaluation** | ประเมินสถานการณ์และทรัพยากรที่ต้องใช้ |
| **Acquisition** | เก็บรวบรวมพยานหลักฐาน ทำสำเนา และตรวจสอบว่าสำเนาถูกต้องครบถ้วนสมบูรณ์ |
| **Analysis** | วิเคราะห์ข้อมูลจากพยานหลักฐาน |
| **Report** | เขียนรายงานผลการตรวจพิสูจน์ |
| **Review** | ทบทวนรายงาน |

#### 9) Readiness (หน้า 16–22)
**Human Resources (หน้า 16)**
- **Technical Officer**: เจ้าหน้าที่เก็บพยานหลักฐาน (ลายมือในสไลด์เขียนว่า "เก็บหลักฐาน")
- **Examiner**: ผู้ตรวจพิสูจน์ (ลายมือในสไลด์เขียนว่า "ผู้ตรวจสอบ")
- แผนภาพแสดงผู้เกี่ยวข้องรอบ "พยานหลักฐานดิจิทัล" ได้แก่ ผู้เสียหาย/ผู้ต้องสงสัย → พนักงานสอบสวน → เจ้าหน้าที่เก็บพยานหลักฐาน → ผู้ตรวจพิสูจน์ → อัยการ → ศาล (วงของเจ้าหน้าที่เก็บพยานหลักฐานและผู้ตรวจพิสูจน์ถูกเน้นไว้)
- (อธิบายเพิ่ม) แผนภาพนี้คือเส้นทางที่พยานหลักฐานส่งต่อกันไปจนถึงศาล ซึ่งตรงกับแนวคิด **Chain of Custody** (การบันทึกว่าใครถือพยานหลักฐานเมื่อไร) แต่ในสไลด์ไม่ได้ใช้คำว่า Chain of Custody

**Equipment — Hardware**
- Hard Disk, Flash Drive, Workstation (หน้า 17)
- **Write Blocker**: อุปกรณ์เชื่อมพยานหลักฐานเข้ากับคอมพิวเตอร์ โดยป้องกันไม่ให้มีการเขียนข้อมูลลงในพยานหลักฐาน (หน้า 18)
- **Disk Cloning/Imaging Tool**: เครื่องมือทำสำเนาพยานหลักฐาน (หน้า 19)
- **Mobile Forensics Tool Kit**: ชุดเครื่องมือดึงและวิเคราะห์ข้อมูลจากมือถือ แท็บเล็ต ซิมการ์ด และเมมโมรี่การ์ด (หน้า 20)

**Equipment — Software (หน้า 21):** FTK Imager, MacQuisition, FTK, EnCase, X-Ways Forensics, IEF, VMware, Antivirus

**หน้า 22:** ภาพรถ Mobile Digital Forensics Lab (ห้องแล็บเคลื่อนที่ เช่น OCRCFL M-Lab ของ FBI และรถตำรวจ) สื่อว่าบางครั้งต้องตรวจ ณ ที่เกิดเหตุ

#### 10) Evaluation (หน้า 23) — เรื่องที่ต้องประเมิน
- **Crime Scene / On-Site?** ต้องไปเก็บพยานหลักฐานที่ที่เกิดเหตุหรือนอกสถานที่หรือไม่
- **On-Site Examination?** ต้องทำสำเนาหรือตรวจพิสูจน์ ณ ที่เกิดเหตุหรือไม่
- **Technical Officers / Examiner / Forensics Expert?** ต้องใช้ผู้เชี่ยวชาญระดับใด
- **Evidence Type**: ประเภทของพยานหลักฐาน
- **Evidence Specification**: รายละเอียดเฉพาะของพยานหลักฐาน
- **Disk Capacity**: ความจุของสื่อบันทึกข้อมูล
- **Time**: ระยะเวลาที่ต้องใช้ แยกตามงาน คือ
  - **Containment** การจำกัดความเสียหาย
  - **Collection** การเก็บ/บรรจุพยานหลักฐาน
  - **Imaging** การทำสำเนาพยานหลักฐาน
  - **Analysis** การวิเคราะห์ข้อมูล
  - **Recovery** การกู้คืนสภาพ

#### 11) Acquisition (หน้า 24–29)
**Live acquisition — เมื่อเครื่อง "เปิด" อยู่ (หน้า 24)**
- **RAM**: เก็บข้อมูลจาก RAM (**Volatile Data**) ก่อน เพราะอาจมีข้อมูลสำคัญ เช่น
  - Usernames and Passwords
  - List of running processes, Malware
  - Network connections
  - Open files / Contents of an open window
  - Unpacked/decrypted versions of a program
- **Logical Copy**: เก็บข้อมูลผ่าน Network หรือ copy ลงสื่อบันทึกข้อมูล ได้แก่ Active files & directories และ Temporary / Cache
- คำเตือนบนสไลด์: **"Pull the plug !!!  Don't shutdown normally"** (ดึงปลั๊กออก ห้ามสั่ง shutdown ตามปกติ)
- (อธิบายเพิ่ม) การ shutdown ตามปกติจะทำให้ระบบเขียนข้อมูลลงดิสก์ และอาจทำให้ข้อมูลหรือหลักฐานเปลี่ยนไป

**Dead acquisition — เมื่อเครื่อง "ปิด" อยู่ (หน้า 25)**
- เก็บ **Non-volatile Data** ด้วยวิธี **Cloning / Imaging**
- ทำสำเนาแบบ **bit-by-bit** จากพยานหลักฐานต้นฉบับไปยังสื่อที่เตรียมไว้
- ควรทำ **2 copy** คือ **Master copy และ Working copy**
- สิ่งที่ได้จาก Dead acquisition:
  - **Allocated space**: Active files & directories, Temporary / Cache
  - **Swap space**
  - **Unallocated space**: Deleted files, File slack, Non-partitioned
- คำเตือน: **"Don't turn ON"** (ห้ามเปิดเครื่อง)

**Logical Structures of HDD (NTFS File System) (หน้า 26)**
- **MBR (Master Boot Record)** เก็บ pointer ของ Partition 1–4
- มี **Non-partitioned Space** อยู่ทั้งก่อนและหลังพาร์ทิชัน
- ใน Partition มี **MFT (Master File Table)** ซึ่งเก็บ metadata และ pointer ของแต่ละไฟล์
- ตัวอย่าง: File 1 ขนาด 2048 bytes (2 KB) ใช้ Sector 401–404 เต็มทั้ง 4 sector (sector ละ 512 bytes) ส่วน File 2 ขนาด 1792 bytes (1.7 KB) ใช้ Sector 601–604 แต่ sector สุดท้ายใช้แค่ 256 bytes ส่วนที่เหลือคือ **File Slack**
- NTFS:
  - Windows XP: 1 sector = 512 bytes, 1 cluster = 4 sectors (2 KB)
  - Windows 7: 1 sector = 512 bytes, 1 cluster = 8 sectors (4 KB)
  - ไฟล์ต้องใช้พื้นที่เป็นจำนวนเต็ม cluster ("each file must fill x cluster")
- (อธิบายเพิ่ม) File slack คือพื้นที่ที่เหลือใน cluster สุดท้ายของไฟล์ อาจยังมีข้อมูลเก่าค้างอยู่ จึงมีค่าในการตรวจพิสูจน์

**Cloning vs Imaging (หน้า 27)**
| Cloning | Imaging |
|---|---|
| Disk to Disk | Disk to File |
| ปลายทางต้องใหญ่เท่ากันหรือใหญ่กว่า (Equal or Larger) | ปลายทางต้องใหญ่กว่าเท่านั้น (Larger only) |
| ใช้พื้นที่ว่างที่เหลือไม่ได้ | ใช้พื้นที่ว่างที่เหลือได้ |
| One to One | Many to One |
| Whole Disk | Whole Disk / Partitions |
| บีบอัดไม่ได้ | บีบอัดได้ |
| ใช้งานในคอมพิวเตอร์ได้ | ใช้งานในคอมพิวเตอร์ไม่ได้ |
| ประมวลผลในคอมพิวเตอร์ได้โดยตรง | ต้องประมวลผลด้วย forensic software เท่านั้น (Offline Analysis) |

**Copying vs Cloning of a Hard Disk (หน้า 28–29)**
- หน้า 28 "Copying of a Hard Disk": Source Disk มีทั้ง Active files (สีเขียว เช่น Newfile.doc, Cert-in_trainee.ppt, Search & seizure.pdf) และ Deleted files (สีแดง เช่น Test.doc) พร้อมค่า **MD5: f55573e2a21c4161d1eb45c014646956**
- หน้า 29 "Cloning of a Hard Disk": Destination Disk มีข้อมูลเหมือน Source ทุกบิต ทั้ง active และ deleted files
- (อธิบายเพิ่ม) การ copy ไฟล์ธรรมดาได้แค่ active files ส่วน cloning แบบ bit-by-bit ได้ทั้ง deleted files และ slack ด้วย ค่า hash (MD5) ใช้ยืนยันว่าสำเนาเหมือนต้นฉบับ

#### 12) Analysis (หน้า 30–31)
**หลักการ (หน้า 30)**
- ถ้าทำสำเนาได้ ต้องวิเคราะห์**จากสำเนาเท่านั้น**
- ถ้าทำสำเนาไม่ได้ ต้องวิเคราะห์จากต้นฉบับอย่างระมัดระวังเป็นพิเศษ และควรขอคำแนะนำจากผู้เชี่ยวชาญ
- วางแผนรูปแบบและวิธีวิเคราะห์ และประเมินเวลาที่ต้องใช้
- ตรวจความพร้อมและศึกษาวิธีใช้เครื่องมือก่อนเริ่ม
- ระหว่างวิเคราะห์ให้จดบันทึกขั้นตอนและทำ **Screen capture**
- งานแรกที่ควรทำคือ **Evidence processing and indexing** เพื่อให้ข้อมูลอยู่ในรูปแบบที่ค้นหาและวิเคราะห์ได้สะดวก
- ถ้าต้องประมวลผลนาน ให้ตั้ง **Power Option** ของ Workstation ไม่ให้เข้า Sleep mode หรือโหมดอื่นที่ทำให้เครื่องหยุดทำงาน

**เทคนิคการวิเคราะห์ (หน้า 31):** String search, Filter, Data recovery (file carving), Registry analysis, Link file analysis (recent file), Recycle bin analysis, Email analysis, Log analysis, Timeline analysis, Web browser artifact analysis, Prefetch analysis, Thumbnail analysis, Windows event log analysis, Memory analysis, Network analysis, Malware analysis, Mobile device analysis, Brute force password, Bypass password, Metadata analysis, Video / Audio Authentication, Video / Audio Enhancement, Voice Identification, Social media / link analysis, Cyber crime investigation, "Play as a hacker !!!"

#### 13) Report — องค์ประกอบของรายงาน (หน้า 32)
| ส่วน | ความหมาย |
|---|---|
| Executive summary | บทสรุปผู้บริหาร |
| Case background | ที่มาของเคส / รายละเอียดคดี |
| Case question | จุดประสงค์ที่ต้องการให้ตรวจพิสูจน์ / Keyword / ช่วงเวลาที่สนใจ |
| Evidence list | รายการพยานหลักฐานโดยละเอียด |
| Imaging & Hashing | วิธีทำสำเนาและค่า hash ของพยานหลักฐานแต่ละรายการ |
| Equipment list | รายการเครื่องมือ / ฮาร์ดแวร์ / ซอฟต์แวร์ที่ใช้ |
| Analysis method | ขั้นตอนการตรวจพิสูจน์ / วิเคราะห์ข้อมูล |
| Result | ผลการตรวจพิสูจน์ |
| Appendix | ภาคผนวก |
| Extracted Data | ข้อมูลที่คัดลอกจากพยานหลักฐาน หรือข้อมูลที่สนับสนุนผลการตรวจ |

#### 14) Review — 4 ระดับ (หน้า 33)
| ระดับ | ผู้ทบทวน / สิ่งที่ทบทวน |
|---|---|
| **Peer review** | ผู้ตรวจพิสูจน์หรือผู้ช่วยผู้ตรวจพิสูจน์ ทบทวนวิธีตรวจ ผลการตรวจ และคำผิด (บางกรณีอาจตรวจซ้ำด้วยวิธีเดิมเพื่อยืนยันผล) |
| **Technical review** | ผู้เชี่ยวชาญเชิงเทคนิค ทบทวนวิธีตรวจ ความเหมาะสมของเครื่องมือ และผลการตรวจในเชิงเทคนิค |
| **Legal review** | ผู้เชี่ยวชาญด้านกฎหมาย ทบทวนว่าผลการตรวจสอดคล้องกับวัตถุประสงค์ที่ให้ตรวจหรือไม่ ดูประเด็นสำคัญทางกฎหมาย และปัญหาที่อาจเกิดขึ้นเมื่อต้องนำเสนอในชั้นศาล |
| **Executive review and approve** | ผู้บริหารหน่วยงาน (Digital Forensic Laboratory Director) ทบทวนและอนุมัติรายงาน |

#### 15) Issues — ปัญหาที่พบ (หน้า 34–35)
**ด้านทั่วไป (หน้า 34)**
- แยกประเภทเคสระหว่าง Cybersecurity กับ Cyber Crime ได้ยาก
- ขอบเขตหรือรายละเอียดของสิ่งที่ต้องการให้ตรวจไม่ชัดเจน
- ยังไม่มีแนวทางและรูปแบบการประสานงานระหว่างหน่วยงานเมื่อต้องการข้อมูลเพิ่ม
- เจ้าหน้าที่ที่เกี่ยวข้องยังมีความรู้ความเข้าใจในการปฏิบัติงานไม่พอ
- อธิบายศัพท์เทคนิคในรายงานผลการตรวจพิสูจน์ได้ยาก

**ด้านเทคนิค (หน้า 35)**
- **Encryption**: ข้อมูลถูกเข้ารหัสไว้และไม่ได้เก็บข้อมูลจาก RAM ก่อนปิดเครื่อง ทำให้ตรวจพิสูจน์ไม่ได้
- **Increasing storage space**: สื่อบันทึกข้อมูลใหญ่ขึ้น ข้อมูลที่ต้องทำสำเนาและวิเคราะห์จึงมากขึ้น บางเคสมีข้อมูลเกิน **60 TB**
- **RAID**: ระบบตั้งค่าเป็น RAID 0, 5, 6 แต่ผู้เก็บหรือผู้ตรวจไม่รู้รายละเอียดการตั้งค่า จึงอ่านข้อมูลด้วยวิธีปกติไม่ได้ ต้องทำ **Reconstruct RAID** ซึ่งยาก ซับซ้อน และใช้เวลานาน
- **New technologies**: ระบบปฏิบัติการ ซอฟต์แวร์ และฮาร์ดแวร์พัฒนาไม่หยุด ผู้ตรวจจึงต้องเรียนรู้ตลอดเวลา
- **Anti-forensics**: มีความพยายามขัดขวางการวิเคราะห์ด้วยเครื่องมือต่าง ๆ เช่น ลบหรือแก้ไข **Metadata** ของไฟล์, เขียนข้อมูลทับจนกู้คืนไม่ได้, ทำลายพยานหลักฐานทางกายภาพ

#### 16) References (หน้า 36)
SANS FOR408 (Windows Forensic Analysis), SANS FOR508 (Advanced Computer Forensics Analysis and Incident Response) และเว็บไซต์อื่น ๆ เช่น ThaiCERT

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Digital Forensics | การตรวจพิสูจน์พยานหลักฐานดิจิทัลด้วยหลักวิทยาศาสตร์และกฎหมาย (หน้า 5) | Scientific and legal examination of electronic evidence |
| Digital Evidence | พยานหลักฐานดิจิทัล อยู่ในสื่ออิเล็กทรอนิกส์ แก้ไขหรือถูกทำลายได้ง่าย (หน้า 13) | Electronic data/objects related to an offense |
| Cybersecurity (crime type) | อาชญากรรมที่เป้าหมายคือระบบ เครือข่าย ซอฟต์แวร์ หรือฮาร์ดแวร์ (หน้า 3) | Crimes targeting computer systems |
| Cybercrime / Computer crime | อาชญากรรมที่เป้าหมายคือคนหรือข้อมูลของคน (หน้า 3) | Crimes targeting humans or their data |
| CERT/CSIRT | ทีมรับมือเหตุการณ์ด้านความมั่นคงปลอดภัยคอมพิวเตอร์ เช่น ThaiCERT, TB-CERT (หน้า 3) | Computer emergency/security incident response team |
| TCSD / DSI | กองบังคับการปราบปรามการกระทำความผิดเกี่ยวกับอาชญากรรมทางเทคโนโลยี / กรมสอบสวนคดีพิเศษ (หน้า 3) | Technology Crime Suppression Division / Department of Special Investigation |
| Acquisition | การเก็บรวบรวมพยานหลักฐาน ทำสำเนา และตรวจความถูกต้องของสำเนา (หน้า 5, 15) | Collecting and duplicating evidence |
| Analysis | การวิเคราะห์ข้อมูลจากพยานหลักฐาน (หน้า 15) | Examining evidence data |
| Report | การเขียนรายงานผลการตรวจพิสูจน์ (หน้า 15) | Writing examination results |
| Readiness | การเตรียมคน เครื่องมือ และทรัพยากร (หน้า 15) | Preparation of people, tools, resources |
| Evaluation | การประเมินสถานการณ์และทรัพยากร (หน้า 15) | Assessing the situation and needs |
| Review | การทบทวนรายงาน (peer/technical/legal/executive) (หน้า 33) | Reviewing the report |
| C&C (Command and Control) | เครื่องของผู้ไม่หวังดีที่มัลแวร์ส่งข้อมูลกลับไป (หน้า 7) | Attacker server controlling malware |
| Keylogger | มัลแวร์ที่บันทึกการกดแป้นพิมพ์ (หน้า 7) | Malware that records keystrokes |
| Watering hole attack | ฝังมัลแวร์ในเว็บที่เหยื่อเข้าเป็นประจำ (หน้า 8) | Compromising a site the victims visit |
| Ransomware | มัลแวร์ที่เข้ารหัสไฟล์แล้วเรียกค่าไถ่ (หน้า 9) | Malware that encrypts files for ransom |
| Botnet | การควบคุมเครื่องคอมพิวเตอร์ของเหยื่อจำนวนมาก (หน้า 6) | Network of controlled compromised machines |
| Chip-off | เทคนิค mobile forensics ที่ถอดชิปหน่วยความจำออกมาอ่าน (หน้า 10–11) (อธิบายเพิ่ม) | Reading memory chips removed from a device |
| File Carving | การกู้ไฟล์จากข้อมูลดิบ เป็นส่วนหนึ่งของ Data Recovery (หน้า 10, 31) | Recovering files from raw data |
| Technical Officer | เจ้าหน้าที่เก็บพยานหลักฐาน (หน้า 16) | Evidence collection officer |
| Examiner | ผู้ตรวจพิสูจน์ (หน้า 16) | Forensic examiner |
| Write Blocker | อุปกรณ์ป้องกันการเขียนลงพยานหลักฐานขณะเชื่อมต่อ (หน้า 18) | Device preventing writes to evidence |
| Containment | การจำกัดความเสียหาย (หน้า 23) | Limiting damage |
| Live acquisition | การเก็บหลักฐานขณะเครื่องเปิดอยู่ เริ่มจาก RAM (หน้า 24) | Acquisition from a running system |
| Dead acquisition | การเก็บหลักฐานจากเครื่องที่ปิดอยู่ด้วย cloning/imaging (หน้า 25) | Acquisition from a powered-off system |
| Volatile Data | ข้อมูลที่หายเมื่อปิดเครื่อง เช่น ข้อมูลใน RAM (หน้า 24) | Data lost when power is off |
| Non-volatile Data | ข้อมูลที่ยังอยู่หลังปิดเครื่อง เช่น ข้อมูลในดิสก์ (หน้า 25) | Persistent data on storage |
| Logical Copy | การ copy ไฟล์/โฟลเดอร์ผ่าน network หรือสื่อบันทึก (หน้า 24) | File-level copy |
| Bit-by-bit copy | การทำสำเนาทุกบิตจากต้นฉบับ (หน้า 25) | Exact copy of every bit |
| Master copy / Working copy | สำเนาหลักที่เก็บไว้ / สำเนาสำหรับใช้วิเคราะห์ (หน้า 25) | Preserved copy / analysis copy |
| Allocated space | พื้นที่ที่ไฟล์ใช้งานอยู่ (active files, temp/cache) (หน้า 25) | Space used by existing files |
| Unallocated space | พื้นที่ว่าง ซึ่งอาจมี deleted files, file slack, non-partitioned (หน้า 25) | Space not assigned to active files |
| Swap space | พื้นที่บนดิสก์ที่ใช้แทนหน่วยความจำ (หน้า 25) | Disk area used as virtual memory |
| File Slack | พื้นที่เหลือใน cluster/sector สุดท้ายของไฟล์ (หน้า 26) | Unused space at the end of a file's last cluster |
| MBR (Master Boot Record) | ส่วนต้นของดิสก์ที่เก็บ pointer ไปยังพาร์ทิชัน (หน้า 26) | Boot sector holding partition pointers |
| MFT (Master File Table) | ตารางใน NTFS ที่เก็บ metadata และ pointer ของไฟล์ (หน้า 26) | NTFS table of file metadata |
| Sector / Cluster | หน่วยเก็บข้อมูล: sector = 512 bytes; cluster = 4 sectors (XP) หรือ 8 sectors (Win7) (หน้า 26) | Disk storage units |
| Non-partitioned Space | พื้นที่บนดิสก์ที่ไม่อยู่ในพาร์ทิชันใด (หน้า 26) | Disk area outside partitions |
| Cloning | สำเนา disk to disk แบบ one to one ใช้งานในเครื่องได้ (หน้า 27) | Disk-to-disk duplicate |
| Imaging | สำเนา disk to file บีบอัดได้ ต้องใช้ forensic software (หน้า 27) | Disk-to-file duplicate |
| Hash (MD5) | ค่าแฮชที่ใช้ยืนยันความถูกต้องของสำเนา (หน้า 28, 32) | Fingerprint value verifying integrity |
| Evidence processing and indexing | การประมวลผลและทำดัชนีข้อมูลก่อนวิเคราะห์ (หน้า 30) | Preparing evidence for search |
| Timeline analysis | การเรียงเหตุการณ์ตามเวลา (หน้า 31) | Ordering events in time |
| Prefetch analysis | วิเคราะห์ไฟล์ Prefetch ของ Windows (หน้า 31) | Analyzing Windows prefetch files |
| Registry analysis | วิเคราะห์ Windows Registry (หน้า 31) | Analyzing Windows registry |
| Link file analysis | วิเคราะห์ไฟล์ลิงก์/ไฟล์ที่เปิดล่าสุด (หน้า 31) | Analyzing recent-file shortcuts |
| Peer / Technical / Legal / Executive review | ระดับการทบทวนรายงาน 4 ระดับ (หน้า 33) | Four levels of report review |
| RAID / Reconstruct RAID | การเก็บข้อมูลแบบ RAID 0, 5, 6 / การประกอบ RAID ขึ้นใหม่เพื่ออ่านข้อมูล (หน้า 35) | Disk array / rebuilding it for reading |
| Anti-forensics | เทคนิคขัดขวางการตรวจพิสูจน์ เช่น ลบ metadata หรือเขียนทับ (หน้า 35) | Techniques that hinder forensics |
| Metadata | ข้อมูลที่อธิบายไฟล์ (หน้า 26, 31, 35) | Data about data/files |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Write Blocker (Hardware) | เชื่อมพยานหลักฐานเข้ากับคอมพิวเตอร์โดยป้องกันการเขียนข้อมูลลงไป (หน้า 18) | — (ภาพอุปกรณ์) |
| Disk Cloning/Imaging Tool (Hardware) | ทำสำเนาพยานหลักฐาน (หน้า 19) | — (ภาพอุปกรณ์) |
| Mobile Forensics Tool Kit | ดึงและวิเคราะห์ข้อมูลจากมือถือ แท็บเล็ต ซิมการ์ด เมมโมรี่การ์ด (หน้า 20) | — |
| Hard Disk, Flash Drive, Workstation | เก็บสำเนาและใช้ประมวลผล (หน้า 17) | ตั้ง Power Option ไม่ให้ Workstation เข้า Sleep (หน้า 30) |
| FTK Imager | ซอฟต์แวร์ forensic ที่อยู่ในรายการ Equipment–Software (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น (อธิบายเพิ่ม: ใช้ทำ imaging) |
| MacQuisition | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น (อธิบายเพิ่ม: ใช้เก็บข้อมูลจากเครื่อง Mac) |
| FTK | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น |
| EnCase | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น |
| X-Ways Forensics | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น |
| IEF | ซอฟต์แวร์ forensic ในรายการ (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น |
| VMware | ซอฟต์แวร์ในรายการ Equipment–Software (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น |
| Antivirus | ซอฟต์แวร์ในรายการ Equipment–Software (หน้า 21) | ชื่ออยู่ในรายการเท่านั้น |
| MD5 (hash) | ยืนยันความถูกต้องของสำเนา (หน้า 28) | `MD5: f55573e2a21c4161d1eb45c014646956` |
| Mobile Digital Forensics Lab | รถแล็บเคลื่อนที่สำหรับตรวจ ณ ที่เกิดเหตุ (หน้า 22) | — (ภาพประกอบ) |

> หมายเหตุ: ไฟล์นี้**ไม่มี** Autopsy, dd หรือคำสั่ง command line ใด ๆ

### จุดที่น่าจะออกสอบ
- ความต่างระหว่าง Cybersecurity กับ Cybercrime: เป้าหมาย เหยื่อ การรับมือ หน่วยงาน และสิ่งที่ใช้ร่วมกัน (Digital Forensics, Threat Intelligence, Awareness Training); Ransomware และ Phishing อยู่ได้ทั้งสองฝั่ง (หน้า 3)
- นิยาม Digital Forensics และ 3 ขั้นตอนหลัก: Acquisition → Analysis → Report (หน้า 5)
- นิยาม Digital Evidence และลักษณะที่ "เปลี่ยนแปลง แก้ไข หรือถูกทำลายได้ง่าย" (หน้า 13)
- ลำดับ Examination 6 ขั้น: Readiness → Evaluation → Acquisition → Analysis → Report → Review พร้อมความหมายแต่ละขั้น (หน้า 15)
- Write Blocker คืออะไร (หน้า 18)
- Live acquisition เก็บอะไรจาก RAM, คำเตือน "Pull the plug / Don't shutdown normally" กับ Dead acquisition "Don't turn ON" (หน้า 24–25)
- Dead acquisition: bit-by-bit, ทำ 2 copy (Master/Working), ข้อมูลที่ได้แบ่งเป็น allocated / swap / unallocated (หน้า 25)
- File slack และขนาด cluster ใน NTFS: XP = 4 sectors = 2 KB, Win7 = 8 sectors = 4 KB (หน้า 26)
- ตาราง Cloning vs Imaging ทั้ง 8 ข้อ (หน้า 27)
- หลัก Analysis: ต้องวิเคราะห์จากสำเนาเท่านั้น, งานแรกคือ evidence processing and indexing, ปิด sleep mode (หน้า 30)
- องค์ประกอบของรายงาน (หน้า 32) และ Review 4 ระดับ (หน้า 33)
- ปัญหาด้านเทคนิค: Encryption, storage เกิน 60 TB, RAID, New technologies, Anti-forensics (หน้า 35)
- ลำดับขั้นของเคส e-Banking / Watering hole / Ransomware (หน้า 7–9)

---

## 2. web security and OWAPS_2022 (68 หน้า)

ผู้บรรยาย: Aj. Sophon Mongkolluksamee (หน้า 1) (ชื่อไฟล์และหัวสไลด์สะกดว่า "OWAPS" แต่ที่ถูกคือ OWASP)

### ภาพรวม
ไฟล์นี้เริ่มจากความหมายของ Web Application และเหตุผลที่ความปลอดภัยของเว็บสำคัญขึ้นเมื่อเทียบกับยุคเว็บ static จากนั้นแนะนำองค์กร OWASP, Flagship Projects และความต่างระหว่าง CWE กับ CVE
ส่วนหลักคือ **OWASP Top 10 ปี 2021** (A01–A10) ซึ่งแต่ละข้อมีคำอธิบาย ตัวอย่างการโจมตี และวิธีป้องกัน ปิดท้ายด้วยเรื่อง **SQL Injection** อย่างละเอียด ทั้ง retrieving hidden data, login bypass, UNION attack, examining database, blind SQLi, batched statements และวิธีป้องกัน

### เนื้อหาละเอียด

#### 1) Outline (หน้า 2)
Web Application → OWASP → OWASP Top 10 Web Application Security Risks → SQL Injection

#### 2) Web Application (หน้า 3–7)
**What is Web Application (หน้า 3)**
- Web app คือโปรแกรมที่เก็บไว้บน remote server และส่งให้ผู้ใช้ผ่าน Internet ทาง browser interface
- **Frontend** มักเขียนด้วย HTML, CSS, Javascript ซึ่ง browser หลักรองรับ
- **Backend** ใช้ programming stack อะไรก็ได้ เช่น LAMP, MEAN
- ตัวอย่าง: webmail, online calculators, e-commerce shops
- ข้อดี: ผู้ใช้หลายคนใช้ application เวอร์ชันเดียวกันได้ และไม่ต้องติดตั้ง

**WWW in The Past (หน้า 4)**
- เว็บยุคแรกมีแต่ web sites ที่เป็นคลังเอกสาร static
- ข้อมูลไหลทางเดียว จาก server ไป browser
- ภัยคุกคามส่วนใหญ่มาจากช่องโหว่ของ web server software
- ถ้าผู้โจมตีเจาะ web server ได้ ก็มักไม่ได้ข้อมูลอ่อนไหว เพราะข้อมูลบน server เปิดให้คนทั่วไปดูอยู่แล้ว

**Today (หน้า 5)**
- เว็บส่วนใหญ่ในปัจจุบันเป็น applications ที่ทำงานได้หลากหลาย และข้อมูลไหล**สองทาง**ระหว่าง server กับ browser
- เนื้อหาถูกสร้างแบบ dynamic และมักปรับให้เข้ากับผู้ใช้แต่ละคน
- ข้อมูลที่ประมวลผลจำนวนมากเป็นข้อมูลส่วนตัวและอ่อนไหว ความปลอดภัยจึงเป็นเรื่องใหญ่

**The Ubiquitous Web (หน้า 6):** Shopping (Amazon), Social networking (Facebook), Banking (Citibank), Web search (Google), Auctions (eBay), Gambling (Betfair), Web logs (Blogger), Web mail (Gmail), Interactive information (Wikipedia)

**Sensitive Data (หน้า 7):** HR applications (payroll, recruitment, disciplinary), administrative interfaces ของโครงสร้างพื้นฐานสำคัญ (web/mail servers), collaboration software, ERP, e-mail, office applications บนเว็บ (Google Apps, Microsoft Office 365)

#### 3) OWASP (หน้า 8–12)
- **OWASP = Open Web Application Security Project** (หน้า 8)
- เป็นมูลนิธิไม่แสวงกำไร (nonprofit foundation) ที่ทำงานเพื่อเพิ่มความปลอดภัยของซอฟต์แวร์ ผ่าน open source projects ที่ชุมชนร่วมกันทำ มี local chapters หลายร้อยแห่งทั่วโลก และสมาชิกหลายหมื่นคน (หน้า 9)
- ให้บริการด้าน Tools and Resources, Community and Networking, Education & Training (หน้า 9)
- **OWASP Chapters** แบ่งตามภูมิภาค: Africa, Asia, Europe, North America, Oceania, South America, United States (หน้า 10) และมี **OWASP Thailand Chapter** (หน้า 11)
- **OWASP Flagship Projects** คือโปรเจกต์ที่พิสูจน์แล้วว่ามีคุณค่าเชิงกลยุทธ์ (หน้า 12)
  - **Tool Projects**
    - **OWASP Juice Shop**: web application ที่ตั้งใจทำให้ไม่ปลอดภัย ใช้ฝึก security training, awareness demos และ CTF
    - **OWASP ZAP (Zed Attack Proxy)**: เครื่องมือ security ฟรีที่ได้รับความนิยมสูง เหมาะกับ pen-testers, devs, QA และ CI/CD integration
  - **Documentation Projects**
    - **OWASP Top Ten**: มาตรฐานอ้างอิงของความเสี่ยงที่ร้ายแรงที่สุดของ web application (เป็น "risks" ไม่ใช่ impacts, likelihoods หรือ vulnerabilities)
    - **OWASP Web Security Testing Guide (WSTG)**: แหล่งความรู้ด้าน security testing สำหรับนักพัฒนาและผู้เชี่ยวชาญ

#### 4) OWASP Top 10 2021 — ภาพรวม (หน้า 13–16)
- OWASP Top 10 เป็นเอกสาร **awareness** มาตรฐานสำหรับนักพัฒนาและ web application security ซึ่งสะท้อน **consensus** ว่าอะไรคือความเสี่ยงที่ร้ายแรงที่สุดของ web application (หน้า 14)
- ปี 2021 มี **3 หมวดใหม่**, **4 หมวดที่เปลี่ยนชื่อหรือขอบเขต** และมีการรวมหมวดบางส่วน (หน้า 14)
- แผนภาพเทียบ 2017 กับ 2021 (หน้า 14):

| 2017 | 2021 |
|---|---|
| A01 Injection | A01 Broken Access Control |
| A02 Broken Authentication | A02 Cryptographic Failures |
| A03 Sensitive Data Exposure | A03 Injection |
| A04 XML External Entities (XXE) | A04 Insecure Design **(New)** |
| A05 Broken Access Control | A05 Security Misconfiguration |
| A06 Security Misconfiguration | A06 Vulnerable and Outdated Components |
| A07 Cross-Site Scripting (XSS) | A07 Identification and Authentication Failures |
| A08 Insecure Deserialization | A08 Software and Data Integrity Failures **(New)** |
| A09 Using Components with Known Vulnerabilities | A09 Security Logging and Monitoring Failures* |
| A10 Insufficient Logging & Monitoring | A10 Server-Side Request Forgery (SSRF) **(New)*** |

\* = From the Survey
(อธิบายเพิ่ม) ตามเส้นในแผนภาพ XSS ของปี 2017 ถูกรวมเข้า Injection และ XXE ถูกรวมเข้า Security Misconfiguration

- **ผู้ใช้ OWASP Top 10 (Audience) (หน้า 15)**: Developers, Lead developers, Architects; Framework developers (ซึ่งควรใช้ **ASVS**); AppSec program management (CISOs, CTOs); AppSec professionals (consultancies, tools, vendors, trainers)
- **OWASP ASVS (Application Security Verification Standard)**: ใช้เป็นฐานในการทดสอบ technical security controls ของ web application และเป็นรายการข้อกำหนดสำหรับ secure development (หน้า 15)
- **CWE vs CVE (หน้า 16)**: ทั้งสองเป็นมาตรฐานของ **MITRE** ซึ่งเป็นองค์กรที่ได้ทุนจากรัฐ
  - **CWE = Common Weakness Enumeration**: ว่าด้วยตัวช่องโหว่หรือจุดอ่อน **ไม่ใช่** กรณีที่เกิดในผลิตภัณฑ์หรือระบบใดระบบหนึ่ง
  - **CVE = Common Vulnerabilities and Exposures**: ว่าด้วย**กรณีเฉพาะในผลิตภัณฑ์หรือระบบ** ไม่ใช่ข้อบกพร่องพื้นฐาน
  - (อธิบายเพิ่ม) CWE คือ "ประเภท" ของจุดอ่อน ส่วน CVE คือ "ช่องโหว่จริง" ในซอฟต์แวร์เวอร์ชันหนึ่ง
- แต่ละหมวดในสไลด์มีสถิติ CWEs Mapped, Avg Weighted Exploit, Avg Weighted Impact, Total Occurrences, Total CVEs (สรุปไว้ในตารางท้ายหัวข้อ)

#### 5) OWASP Top 10 2021 — รายข้อ

##### A01:2021 — Broken Access Control (หน้า 17–19)
**คำอธิบาย (หน้า 17):** การควบคุมสิทธิ์การเข้าถึงทำงานไม่ถูกต้อง ทำให้เกิด
- การ bypass access control check
- การเข้าถึงบัญชีผู้อื่นโดยไม่ได้รับอนุญาต
- การสร้าง อ่าน แก้ไข หรือลบข้อมูลโดยไม่ได้รับอนุญาต
- **Elevation of privilege** (ยกระดับสิทธิ์)
- ผลกระทบต่อ privacy และข้อกำหนดทางกฎหมาย
- เป็นหมวดที่ใหญ่ที่สุดและสร้างความเสียหายมากที่สุด

**ตัวอย่างการโจมตี (หน้า 18):**
- แอปให้ผู้ใช้เปลี่ยนบัญชีที่ login อยู่ได้แค่แก้ส่วนหนึ่งของ URL โดยไม่มีการตรวจสอบอื่น
  `https://example.com/app/getappInfo` → `https://example.com/app/admin_getappInfo`
- ผู้โจมตีแก้พารามิเตอร์ `acct` ใน browser เป็นเลขบัญชีที่ต้องการ
  `https://example.com/app/accountInfo?acct=notmyacct`

**การป้องกัน (หน้า 19):**
- นอกจาก public resources ให้ใช้หลัก **deny by default**
- ทำ access control mechanism ครั้งเดียวแล้วใช้ซ้ำทั้งแอป
- ปิด directory listing ของ web server และอย่าให้มีไฟล์ metadata หรือ backup อยู่ใน web root
- บันทึก log เมื่อ access control ล้มเหลว และแจ้งเตือน admin
- ทำ **rate limit** ให้ API และ controller เพื่อลดความเสียหายจากเครื่องมือโจมตีอัตโนมัติ
- **JWT (JSON Web Token)** ต้องถูก invalidate ที่ server หลัง logout

##### A02:2021 — Cryptographic Failures (หน้า 20–22)
**คำอธิบาย (หน้า 20):**
- ครอบคลุมบางส่วนของ "Sensitive Data Exposure" เดิม
- การป้องกันข้อมูลขณะจัดเก็บ (data at rest) ไม่มีหรือไม่ได้ผล
- TLS ไม่มีหรือไม่ได้ผล
- การตั้งค่า (configuration) ไม่มีหรือไม่ได้ผล
- รวม CWE เรื่อง **hard coded passwords**
- ส่วนใหญ่พบระหว่าง code review หรือ static analysis
- ผู้โจมตีมักไม่ได้โจมตีตัว crypto โดยตรง แต่ขโมย key, ทำ man-in-the-middle หรือขโมยข้อมูล clear text จาก server ระหว่างส่ง หรือจากฝั่ง client เช่น browser
- เมื่อใช้ crypto ก็มักพบการสร้างและจัดการ key ที่อ่อนแอ หรือใช้ algorithm, protocol และ cipher ที่อ่อนแอ โดยเฉพาะการเก็บ password hash แบบอ่อนแอ

**ตัวอย่างการโจมตี (หน้า 21):**
- แอปเข้ารหัสเลขบัตรเครดิตด้วย automatic database encryption แต่ข้อมูลถูกถอดรหัสอัตโนมัติเมื่อดึงออกมา ช่องโหว่ SQL injection จึงดึงเลขบัตรออกมาเป็น clear text ได้
- ฐานข้อมูลรหัสผ่านเก็บ hash แบบ **unsalted** หรือ hash แบบง่าย เมื่อช่องโหว่ file upload ทำให้ผู้โจมตีได้ฐานข้อมูลไป hash ที่ไม่มี salt ทั้งหมดจะถูกเปิดเผยได้ด้วย **rainbow table** ส่วน hash ที่สร้างจากฟังก์ชันง่ายหรือเร็วเกินไปอาจถูก GPU crack ได้แม้จะใส่ salt แล้ว

**การป้องกัน (หน้า 22):**
- ลดความเสี่ยงด้วยการเข้ารหัส และเข้ารหัสข้อมูลอ่อนไหว**ทั้งหมด**ที่เก็บไว้ (at rest)
- ใช้ algorithm, protocol และ key ที่เป็นมาตรฐาน แข็งแรง และทันสมัย พร้อมจัดการ key ให้ถูกต้อง
- อย่าเก็บข้อมูลอ่อนไหวโดยไม่จำเป็น
- ปิด caching ของ response ที่มีข้อมูลอ่อนไหว

##### A03:2021 — Injection (หน้า 23–25, และหน้า 54)
**คำอธิบาย (หน้า 23):**
- เกิดเมื่อ**ข้อมูลที่ไม่น่าเชื่อถือ (untrusted data) ถูกส่งไปยัง code interpreter** ผ่าน form input หรือช่องทางส่งข้อมูลอื่นของ web application
- ข้อมูลของผู้โจมตีหลอกให้ interpreter รันคำสั่งที่ไม่ได้ตั้งใจ หรือเข้าถึงข้อมูลโดยไม่ได้รับอนุญาต
- พบบ่อยมาก โดยเฉพาะใน legacy code
- พบใน SQL, LDAP, XPath, NoSQL queries, OS commands, XML parsers, SMTP headers, expression languages และ ORM queries

**ตัวอย่างการโจมตี (หน้า 24, 54):**
```
String query = "SELECT * FROM accounts WHERE custID='" + request.getParameter("id") + "'";
```
ผู้โจมตีแก้พารามิเตอร์ `id` เป็น `' or '1'='1`
```
http://example.com/app/accountView?id=' or '1'='1
```
ผลคือ query คืนข้อมูลทุก record ในตาราง accounts แทนที่จะเป็นของลูกค้าคนเดียว กรณีร้ายแรงที่สุด ผู้โจมตีอาจเรียก stored procedures พิเศษจนยึดฐานข้อมูลได้ทั้งหมด หรืออาจยึด server ที่รันฐานข้อมูลด้วย (หน้า 54: "SQL Injection: not necessarily through forms" คือ injection ไม่จำเป็นต้องผ่าน form แต่ทำผ่าน URL ได้)

**การป้องกัน (หน้า 25):**
- Validate และ/หรือ sanitize ข้อมูลที่ผู้ใช้ส่งมา
  - **Validation** = ปฏิเสธข้อมูลที่ดูน่าสงสัย
  - **Sanitization** = ทำความสะอาดส่วนที่น่าสงสัยในข้อมูล
- DBA ตั้ง control เพื่อลดปริมาณข้อมูลที่ injection จะเปิดเผยได้
- อย่าแสดง error message ละเอียดที่เป็นประโยชน์ต่อผู้โจมตี

##### A04:2021 — Insecure Design (หน้า 26–28) [หมวดใหม่]
**คำอธิบาย (หน้า 26):**
- เป็นหมวดใหม่ที่ได้จากข้อมูล เป็นหมวดกว้าง แต่**ไม่ใช่**ถังรวมทุกอย่าง (NOT a catch all bucket)
- การออกแบบที่ไม่ปลอดภัยกระทบความปลอดภัยของแอปโดยตรง
- แก้ทีหลังแพงที่สุด (สูงถึง **100 เท่า**)
- **Shift left** อย่างจริงจัง คือนำ security เข้าไปร่วมกับทีมพัฒนาตั้งแต่ต้น
- **Threat model**: ต้องมี control ตรงไหน มีอยู่แล้วหรือยัง และทำงานได้จริงหรือไม่
- ใช้ framework ที่ดีกว่า และสร้าง "secure paved roads" ร่วมกับทีม dev
- Test ให้มาก: unit, integration และ test อื่น ๆ

**ตัวอย่างการโจมตี (หน้า 27):** workflow การกู้คืนรหัสผ่านที่ใช้ "questions and answers" ซึ่ง **NIST 800-63b**, OWASP ASVS และ OWASP Top 10 ห้ามใช้ เพราะคำตอบเหล่านี้เชื่อถือเป็นหลักฐานยืนยันตัวตนไม่ได้ (คนอื่นก็อาจรู้คำตอบ) ควรเอาโค้ดนี้ออกและเปลี่ยนเป็นการออกแบบที่ปลอดภัยกว่า

**การป้องกัน (หน้า 28):**
- ใช้ **secure development lifecycle** ร่วมกับผู้เชี่ยวชาญ AppSec เพื่อประเมินและออกแบบ security/privacy controls
- สร้างและใช้ library ของ **secure design patterns** หรือ components แบบ paved road ที่พร้อมใช้
- ทำ **threat modeling** สำหรับ authentication, access control, business logic และ key flows ที่สำคัญ
- ใส่ **plausibility checks** ในทุกชั้นของแอป (frontend ถึง backend)
- เขียน unit test และ integration test เพื่อยืนยันว่า flow สำคัญทนต่อ threat model
- จำกัดการใช้ทรัพยากรต่อผู้ใช้หรือต่อ service

##### A05:2021 — Security Misconfiguration (หน้า 29–31)
**คำอธิบาย (หน้า 29):**
- เกิดได้ในทุกชั้นของ application stack: network services, platform, web server, application server, database, frameworks, custom code, VM/containers/storage ที่ติดตั้งมาล่วงหน้า
- มักเกิดจากการใช้ **default accounts หรือ configurations**, เปิด service ที่ไม่จำเป็น, legacy options หรือแสดง error ที่ละเอียดเกินไป (verbose errors)
- ขาดการทำ security hardening ที่เหมาะสมในส่วนใดส่วนหนึ่งของ stack

**ตัวอย่างการโจมตี (หน้า 30):**
- Application server มี sample applications ที่ไม่ได้ลบออกจาก production server และแอปตัวอย่างเหล่านี้มีช่องโหว่ที่รู้กันอยู่แล้ว ถ้าแอปหนึ่งเป็น admin console และไม่ได้เปลี่ยน default account ผู้โจมตีก็ login ด้วย default password แล้วยึดระบบได้
- Cloud service provider (CSP) ตั้ง default sharing permission ให้ผู้ใช้ CSP คนอื่นเข้าถึงได้จาก Internet ทำให้ข้อมูลอ่อนไหวใน cloud storage ถูกเข้าถึงได้

**การป้องกัน (หน้า 31):** ทำ secure installation processes ดังนี้
- มี **hardening process ที่ทำซ้ำได้** เพื่อ deploy environment ใหม่ที่ถูก lock down อย่างถูกต้องได้เร็วและง่าย
- ใช้ **minimal platform** โดยไม่มี features, components, documentation หรือ samples ที่ไม่จำเป็น ถ้าไม่ใช้ให้ลบออกหรือไม่ต้องติดตั้ง
- ทบทวนและอัปเดต configuration ตาม security notes, updates และ patches ซึ่งเป็นส่วนหนึ่งของ patch management
- ใช้ **automated scanner** ตรวจว่า configuration ในทุก environment ได้ผลจริง

##### A06:2021 — Vulnerable and Outdated Components (หน้า 32–34)
**คำอธิบาย (หน้า 32):**
- นักพัฒนาใช้ components เช่น libraries และ frameworks เพื่อไม่ต้องเขียนซ้ำและได้ฟังก์ชันที่ต้องการ
- เป็น**ต้นเหตุของ breach ที่ใหญ่และเสียหายมากที่สุดตลอดกาล** ("Root course of the LARGEST and MOST COSTLY breach of all time")
- component ยอดนิยมถูกใช้ในเว็บหลายแสนแห่ง ถ้าเจอช่องโหว่ใน component เดียว เว็บหลายแสนแห่งก็อาจถูกโจมตีได้

**ตัวอย่างการโจมตี (หน้า 33):**
- component ทำงานด้วยสิทธิ์เดียวกับแอป ช่องโหว่ใน component จึงกระทบรุนแรง ช่องโหว่อาจเกิดโดยไม่ตั้งใจ (coding error) หรือโดยตั้งใจ (backdoor)
- **CVE-2017-5638**: ช่องโหว่ **remote code execution** ใน **Apache Struts 2** ที่ทำให้รันโค้ดใด ๆ บน server ได้ และถูกระบุว่าเป็นสาเหตุของ breach ใหญ่หลายครั้ง (Struts 2 = open-source web framework สำหรับ Java EE)
- อุปกรณ์ IoT มัก patch ยากหรือ patch ไม่ได้ แต่การ patch อาจสำคัญมาก เช่น อุปกรณ์การแพทย์

**การป้องกัน (หน้า 34):**
- ใช้ component จาก **official sources** ผ่าน secure links เท่านั้น
- ลบ dependencies, features, components, files และ documentation ที่ไม่ใช้
- ทำ inventory เวอร์ชันของ component ทั้งฝั่ง client และ server อย่างต่อเนื่อง
- ทำให้ component เป็นเวอร์ชันล่าสุดเสมอ แนะนำให้ใช้ **CI/CD tools** แจ้งเตือน component ที่ล้าสมัย

##### A07:2021 — Identification and Authentication Failures (หน้า 35–37)
**คำอธิบาย (หน้า 35):** ช่องโหว่ในระบบ login ทำให้ผู้โจมตีเข้าบัญชีผู้ใช้ได้ หรืออาจยึดทั้งระบบ
- รวมปัญหาเรื่อง authentication และ session management
- ผู้โจมตีนำรายการ username/password ที่หลุดจาก data breach มาใช้ script ไล่ลองกับระบบ login
- ระบบยอมให้ใช้ password ที่เป็น default อ่อนแอ หรือเป็นที่รู้จัก เช่น "Password1" หรือ "admin/admin"
- ระบบปล่อยให้ทำ brute force หรือการโจมตีอัตโนมัติอื่นได้
- ตั้งค่า session management ไม่ถูกต้อง

**ตัวอย่างการโจมตี (หน้า 36):**
- **Credential stuffing**: ใช้รายการรหัสผ่านที่รู้กันอยู่แล้ว ถ้าแอปไม่มีการป้องกันภัยอัตโนมัติหรือ credential stuffing แอปจะกลายเป็น **password oracle** ที่บอกผู้โจมตีได้ว่า credential ใดใช้ได้
- **Session timeout ตั้งไม่ถูก**: ผู้ใช้ใช้คอมพิวเตอร์สาธารณะแล้วแค่ปิดแท็บโดยไม่กด logout ผู้โจมตีมาใช้ browser เดิมอีกหนึ่งชั่วโมงต่อมา ผู้ใช้ก็ยัง login อยู่

**การป้องกัน (หน้า 37):**
- ใช้ **multi factor authentication** เพื่อป้องกันการโจมตีอัตโนมัติ, credential stuffing, brute force และการนำ credential ที่ถูกขโมยมาใช้ซ้ำ (สไลด์มีภาพ something you have / something you are / something you know)
- อย่า ship หรือ deploy พร้อม default credentials โดยเฉพาะของ admin
- ตรวจ weak password, ความยาว, ความซับซ้อน และการหมุนเวียนรหัสผ่าน
- จำกัดหรือหน่วงเวลาเพิ่มขึ้นเรื่อย ๆ เมื่อ login ผิด และ log ความล้มเหลวทั้งหมด
- ใช้ OWASP ASVS ปรับปรุง authentication
- ใช้ session manager ฝั่ง server ที่ปลอดภัยและมีมาให้ในตัว ซึ่งต้อง
  - สร้าง session ID แบบสุ่มที่มี entropy สูงใหม่หลัง login
  - ไม่ใส่ session ID ใน URL และเก็บอย่างปลอดภัย
  - invalidate session หลัง logout, idle timeout และ absolute timeout

##### A08:2021 — Software and Data Integrity Failures (หน้า 38–41) [หมวดใหม่]
**คำอธิบาย (หน้า 38):**
- ว่าด้วย integrity ของข้อมูลสำคัญทางธุรกิจหรือข้อมูลส่วนตัว
- แอปพึ่ง plugins, libraries หรือ modules จากแหล่ง, repositories หรือ CDNs ที่ไม่น่าเชื่อถือ
- software update โดยไม่ตรวจ integrity
- CI/CD pipeline ที่ไม่ปลอดภัยเปิดช่องให้มีการเข้าถึงโดยไม่ได้รับอนุญาต, โค้ดอันตราย หรือระบบถูกยึด (เช่น pipeline ที่ไม่มี check-in หรือ build checks และมี output ที่ไม่ได้ sign)

**ตัวอย่างการโจมตี (หน้า 39):**
- **Update without signing**: เราเตอร์บ้าน, set-top box, firmware ของอุปกรณ์ ฯลฯ จำนวนมากไม่ตรวจ update ผ่าน signed firmware และ firmware ที่ไม่ได้ sign กำลังเป็นเป้าหมายที่เพิ่มขึ้น
- **Insecure Deserialization**: แอป React เรียก Spring Boot microservices โดย serialize user state แล้วส่งไปกลับทุก request ผู้โจมตีสังเกตเห็น Java object signature **"r00"** (ใน base64) จึงใช้เครื่องมือ **Java Serial Killer** ทำ **remote code execution** บน application server

**Insecure Deserialization (หน้า 40):**
- **Serialization**: แปลง object ในโค้ดเป็นรูปแบบที่ใช้ทำอย่างอื่นได้ เช่น เก็บลงดิสก์หรือ stream (เช่น แปลง Java Entity class เป็น JSON)
- **Deserialization**: แปลงข้อมูลที่ serialize แล้วกลับเป็น object (เช่น JSON กลับเป็น Java Entity Class)
- แผนภาพ: Object → Stream of Bytes → File / Database / Network / Memory → Stream of Bytes → Object

**การป้องกัน (หน้า 41):**
- ใช้ **digital signatures** หรือกลไกคล้ายกันเพื่อยืนยันว่าซอฟต์แวร์หรือข้อมูลมาจากแหล่งที่ถูกต้องและไม่ถูกแก้ไข
- ให้ libraries และ dependencies เช่น npm หรือ Maven ดึงจาก **trusted repositories**
- CI/CD pipeline ต้องมี segregation, configuration และ access control ที่เหมาะสม เพื่อรักษา integrity ของโค้ดตลอด build และ deploy
- อย่าส่ง serialized data ที่ไม่ได้ sign หรือไม่ได้เข้ารหัสให้ client ที่ไม่น่าเชื่อถือ โดยไม่มี integrity check หรือ digital signature สำหรับตรวจการแก้ไขหรือการ replay

##### A09:2021 — Security Logging and Monitoring Failures (หน้า 42–44)
**คำอธิบาย (หน้า 42):**
- web application จำนวนมากไม่มีมาตรการพอที่จะตรวจจับ data breach
  - **Data breach** = การปล่อยข้อมูลลับหรือข้อมูลส่วนตัวสู่สภาพแวดล้อมที่ไม่น่าเชื่อถือ ไม่ว่าตั้งใจหรือไม่
- เวลาเฉลี่ยกว่าจะพบ breach คือประมาณ **200 วัน** หลังเกิดเหตุ ผู้โจมตีจึงมีเวลามากในการสร้างความเสียหาย
- logging สำคัญต่อการลดช่วงเวลา breach, เวลาตอบสนอง และการ clean-up
- สำคัญมากถ้าต้องการ**ดำเนินคดี** (prosecute)

**ตัวอย่างการโจมตี (หน้า 43):**
- ผู้ดูแลเว็บของผู้ให้บริการแผนสุขภาพเด็กตรวจไม่พบ breach เพราะไม่มี monitoring และ logging บุคคลภายนอกเป็นผู้แจ้งว่าผู้โจมตีเข้าถึงและแก้ไขเวชระเบียนเด็กกว่า **3.5 ล้านคน**
- สายการบินใหญ่ของอินเดียมี data breach ที่ข้อมูลส่วนตัวผู้โดยสารหลายล้านคนย้อนหลังกว่า 10 ปีหลุด (รวม passport และบัตรเครดิต) breach เกิดที่ผู้ให้บริการ cloud hosting ภายนอก ซึ่งแจ้งสายการบินหลังผ่านไประยะหนึ่ง

**การป้องกัน (หน้า 44):**
- นักพัฒนาต้องทำ logging และ monitoring ในแอป
- ทำให้ login failures, access control failures และ server-side input validation failures ถูก log พร้อม user context ที่พอระบุบัญชีที่น่าสงสัยได้ และเก็บไว้นานพอสำหรับ forensic analysis ภายหลัง
- สร้าง log ในรูปแบบที่ระบบ centralized log management นำไปใช้ได้ง่าย
- ทำ monitoring และ alerting ให้ตรวจจับและตอบสนองกิจกรรมน่าสงสัยได้ทันเวลา
- จัดทำหรือนำ **incident response and recovery plan** มาใช้

##### A10:2021 — Server-Side Request Forgery (SSRF) (หน้า 45–47) [หมวดใหม่, From the Survey]
**คำอธิบาย (หน้า 45):**
- เกิดเมื่อ web application ดึง remote resource โดย**ไม่ validate URL ที่ผู้ใช้ส่งมา**
- ผู้โจมตีบังคับให้แอปส่ง request ที่ปลอมขึ้นไปยังปลายทางที่ไม่คาดคิด แม้จะมี firewall, VPN หรือ network ACL ป้องกันอยู่

**ตัวอย่างการโจมตี (หน้า 46):** โจมตี resource ภายในที่อยู่ในเครือข่ายเดียวกับแอป
1. ผู้โจมตีหาแอปที่มีช่องโหว่ SSRF
2. ส่ง request ปลอมไปที่แอป โดยเป้าหมายคือ resource ภายใน เช่น 192.0.2.100
   ```
   GET /index.php?url=http://192.0.2.100/admin/ HTTP/1.1
   Host: example.com
   ```
3. แอปส่ง request ไปยัง resource ภายในและได้ข้อมูลกลับมา
4. แอปส่งข้อมูลกลับให้ผู้โจมตี โดยไม่ถูกตรวจจับ

**การป้องกัน (หน้า 47):**
- **ระดับ Network layer**
  - แยก functionality ที่เข้าถึง remote resource ไว้ใน network ที่แยกออกไป เพื่อลดผลกระทบ
  - ใช้ firewall policy หรือ network access control rule แบบ **"deny by default"** ให้บล็อก intranet traffic ทั้งหมด ยกเว้นที่จำเป็น
- **ระดับ Application layer**
  - sanitize และ validate input ทั้งหมดจาก client
  - บังคับ URL schema, port และปลายทางด้วย **positive allow list**
  - อย่าส่ง raw response กลับไปให้ client
  - ปิด HTTP redirections

**ตารางสถิติแต่ละหมวด (จากสไลด์)**
| หมวด | CWEs Mapped | Avg Weighted Exploit | Avg Weighted Impact | Total Occurrences | Total CVEs |
|---|---|---|---|---|---|
| A01 Broken Access Control (หน้า 17) | 34 | 6.92 | 5.93 | 318,487 | 19,013 |
| A02 Cryptographic Failures (หน้า 20) | 29 | 7.29 | 6.81 | 233,788 | 3,075 |
| A03 Injection (หน้า 23) | 33 | 7.25 | 7.15 | 274,228 | 32,078 |
| A04 Insecure Design (หน้า 26) | 40 | 6.46 | 6.78 | 262,407 | 2,691 |
| A05 Security Misconfiguration (หน้า 29) | 20 | 8.12 | 6.56 | 208,387 | 789 |

(หมวด A06–A10 ไม่มีตารางสถิติในสไลด์)

#### 6) SQL Injection (SQLi) (หน้า 48–67)
**นิยาม (หน้า 49)**
- SQL injection คือ **code injection technique** ที่ใช้ช่องโหว่ในซอฟต์แวร์ของเว็บไซต์ โดยใส่ SQL statement ลงใน web form เพื่อให้เว็บที่ออกแบบไม่ดีทำงานกับฐานข้อมูลตามที่ผู้โจมตีต้องการ
- ถ้าโจมตีสำเร็จจะสามารถ
  - อ่านข้อมูลอ่อนไหวจากฐานข้อมูล
  - แก้ไขข้อมูล (Insert/Update/Delete)
  - สั่งงาน administration ของฐานข้อมูล เช่น shutdown DBMS
  - กู้เนื้อหาไฟล์ที่อยู่บน file system ของ DBMS
  - สั่งคำสั่งไปยังระบบปฏิบัติการ
- ภาพหน้า 48 แสดงตัวอย่าง payload เช่น `badguy'; update users set password='letmein' where user='administrator'--`

**ประเภทของ SQLi (หน้า 50)**
1. **Retrieving hidden data**: แก้ query ให้คืนผลลัพธ์เพิ่มเติม
2. **Subverting application logic**: แก้ query เพื่อเปลี่ยนตรรกะของแอป
3. **UNION attacks**: ดึงข้อมูลจากตารางอื่น
4. **Examining the database**: ดึงข้อมูลเวอร์ชันและโครงสร้างของฐานข้อมูล
5. **Blind SQL injection**: ผลของ query ไม่แสดงใน response ของแอป

**(1) Retrieving hidden data (หน้า 51)**
- URL ปกติ: `https://insecure-website.com/products?category=Gifts`
- Query: `SELECT * FROM products WHERE category = 'Gifts' AND released = 1` (`released = 1` ใช้ซ่อนสินค้าที่ยังไม่วางขาย)
- โจมตี: `https://insecure-website.com/products?category=Gifts'--`
- Query ที่ได้: `SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1`
- `--` คือ comment ใน SQL ส่วนที่ตามหลังจึงถูกตัดทิ้ง ผลคือแสดงสินค้าทั้งหมดในหมวด Gifts รวมถึงสินค้าที่ยังไม่วางขาย

**(2) Subverting application logic — Bypassing a Login (หน้า 52–53)**
- Query login ปกติ: `SELECT * FROM users WHERE username = 'marcus' and password = 'secret'` ถ้ามีข้อมูลผู้ใช้คืนมา แอปจะถือว่า login สำเร็จและสร้าง session ให้
- ถ้ารู้ว่า admin ใช้ username `admin` ให้ใส่ username เป็น `admin'--` และใส่ password อะไรก็ได้
  - `SELECT * FROM users WHERE username = 'admin'--' AND password = 'foo'`
  - มีผลเท่ากับ `SELECT * FROM users WHERE username = 'admin'`
- ถ้าไม่รู้ username ของ admin: บัญชีแรกในฐานข้อมูลมักเป็น admin เพราะสร้างด้วยมือ ให้ใส่ username เป็น `' OR 1=1--`
  - `SELECT * FROM users WHERE username = '' OR 1=1--' AND password = 'foo'`
  - เท่ากับ `SELECT * FROM users WHERE username = '' OR 1=1` ซึ่งเท่ากับ `WHERE TRUE` จึงได้ login เป็น user คนแรก

**(3) SQL Injection ไม่จำเป็นต้องผ่าน form (หน้า 54)** — ตัวอย่าง `accountView?id=' or '1'='1` ผ่าน URL (ดู A03)

**(4) UNION attacks — Retrieving data from other database tables (หน้า 55–59)**
- ใช้คีย์เวิร์ด **UNION** เพื่อรัน SELECT query เพิ่มอีกชุดแล้วต่อผลเข้ากับ query เดิม (หน้า 55)
- กฎของ UNION operator (หน้า 56):
  - แต่ละ SELECT ต้องมี**จำนวนคอลัมน์เท่ากัน**
  - คอลัมน์ต้องมี**ชนิดข้อมูลใกล้เคียงกัน**
  - คอลัมน์ต้องอยู่ใน**ลำดับเดียวกัน**
  - ตัวอย่าง: `SELECT 1, 2, City FROM Customers UNION SELECT 3, 4, City FROM Suppliers ORDER BY City;`
- ตัวอย่างการโจมตี (หน้า 57–58):
  - Query เดิม: `SELECT author,title,year FROM books WHERE publisher = 'Wiley'`
  - Input: `Wiley' UNION SELECT username,password,uid FROM users--`
  - Query ที่ได้: `SELECT author,title,year FROM books WHERE publisher = 'Wiley' UNION SELECT username,password,uid FROM users--'`
  - ผลลัพธ์ (หน้า 58): ปกติได้รายการหนังสือ (Litchfield / The Database Hacker's Handbook / 2005, Anley / The Shellcoder's Handbook / 2007) แต่ query ที่ถูกโจมตีจะได้แถว `admin / r00tr0x / 0` และ `cliff / Reboot / 1` ต่อท้ายมาด้วย
- ข้อกำหนดสำคัญ 2 ข้อ (หน้า 59):
  1. ผลของทั้งสอง query ต้องมีจำนวนคอลัมน์เท่ากัน ชนิดข้อมูลเหมือนหรือเข้ากันได้ และเรียงลำดับเดียวกัน
  2. ผู้โจมตีต้องรู้ชื่อตารางเป้าหมายและชื่อคอลัมน์ที่เกี่ยวข้อง
- วิธีแก้ข้อ 1: **NULL แปลงเป็นชนิดข้อมูลใดก็ได้** จึงลองเพิ่มจำนวน NULL ไปเรื่อย ๆ จนกว่า query จะรันได้
  - `' UNION SELECT NULL--`
  - `' UNION SELECT NULL, NULL--`
  - `' UNION SELECT NULL, NULL, NULL--`

**(5) Examining the database (หน้า 60–62)**
- หาข้อมูลของฐานข้อมูลเพื่อปูทางโจมตีต่อ: ชนิดและเวอร์ชันของ DBMS, ตารางและคอลัมน์ที่มี (หน้า 60)
- Query หาเวอร์ชัน (หน้า 61):

| Database type | Query |
|---|---|
| Microsoft, MySQL | `SELECT @@version` |
| Oracle | `SELECT * FROM v$version` |
| PostgreSQL | `SELECT version()` |

  - ใช้ UNION attack ด้วย input: `' UNION SELECT @@version--`
- ดูเนื้อหาฐานข้อมูล (หน้า 62): ฐานข้อมูลส่วนใหญ่ (ยกเว้น **Oracle**) มีชุด views ชื่อ **information schema**
  - query `information_schema.tables` เพื่อดูรายชื่อตาราง
  - query `information_schema.columns` เพื่อดูคอลัมน์ในแต่ละตาราง

**(6) Blind SQL Injection (หน้า 63)**
- แอปไม่คืนผลของ query หรือรายละเอียด error ใน response
- เทคนิคคือใช้ query ที่ inject เข้าไปให้ฐานข้อมูลแสดงพฤติกรรมบางอย่างที่สังเกตได้ แล้วอนุมานข้อมูลจากพฤติกรรมนั้น
  - เปลี่ยน logic ของ query ให้ response ต่างกันตามว่าเงื่อนไขเดียวเป็นจริงหรือเท็จ
  - สั่งให้เกิด **time delay** แบบมีเงื่อนไขระหว่างประมวลผล query
  - ดึงข้อมูลออกทาง **out-of-band channel** เช่น ใส่ข้อมูลไว้ใน DNS lookup ไปยังโดเมนที่ผู้โจมตีควบคุม

**(7) SQLi Based on Batched SQL Statements (หน้า 64)**
- batch คือ SQL statement ตั้งแต่ 2 คำสั่งขึ้นไปที่คั่นด้วย `;`
- ตัวอย่าง: `SELECT * FROM Users; DROP TABLE Suppliers`

**(8) Defending against SQL Injection (หน้า 65–67)**
- ต้นเหตุของ SQLi เกือบทุกกรณีคือ**การตรวจ input ไม่ถูกต้อง** (invalid input checking) (หน้า 65)
- วิธีป้องกัน 5 ข้อ: Input Validation, Input Checking Functions, Validate Input Sources, Access Rights, Configure database error reporting
  - **Input Validation (หน้า 66)**: ตรวจ type, size, length, format และ range ของ input; ตรวจเนื้อหาของ string และรับเฉพาะค่าที่คาดไว้; ปฏิเสธ input ที่มี binary data หรือ escape sequences
  - **Input Checking Functions (หน้า 66)**: อักขระหรือคำอย่าง `;`, `--`, `select`, `insert`, `xp_` ใช้ทำ SQLi ได้ ให้ลบออกจาก input และ scan query string หาคำอย่าง "insert", "update", "delete", "drop" ว่าเป็น statement หรือเป็น input ที่ถูกต้อง
  - **Validate Input Sources (หน้า 67)**: ตรวจและยืนยันตัวตนของทุกแหล่ง input และไม่รับจากผู้ใช้หรือเว็บไซต์ที่ไม่รู้จักหรือไม่น่าเชื่อถือ
  - **Access Rights / User Permissions (หน้า 67)**: สร้างบัญชี **"low privileged"** ให้แอปใช้; ห้ามให้สิทธิ์ระดับ instance-level, database-owner หรือ schema-owner กับบัญชีฐานข้อมูล; ทำความเข้าใจ permission scheme ของฐานข้อมูล
  - **Configure database error reporting (หน้า 67)**: error reporting แบบ default มักให้ข้อมูลที่เป็นประโยชน์ต่อผู้โจมตี (ชื่อตาราง ชื่อฟิลด์) นักพัฒนาต้องตั้งค่าไม่ให้ข้อมูลเหล่านี้แสดงต่อผู้ไม่มีสิทธิ์

#### 7) References (หน้า 68)
Cloudflare (OWASP Top 10), owasp.org/www-project-top-ten, OWASP Top 10-2017 PDF, w3resource (SQL injection), Andrew van der Stock (OWASP London, YouTube)

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Web Application | โปรแกรมที่เก็บบน remote server และใช้งานผ่าน browser (หน้า 3) | App delivered over the Internet via a browser |
| Frontend / Backend | ส่วนหน้า (HTML, CSS, JS) / ส่วนหลัง (LAMP, MEAN ฯลฯ) (หน้า 3) | Client-side / server-side parts |
| OWASP | Open Web Application Security Project: มูลนิธิไม่แสวงกำไรด้านความปลอดภัยของซอฟต์แวร์ (หน้า 8–9) | Nonprofit for software security |
| OWASP Juice Shop | เว็บที่ตั้งใจทำให้มีช่องโหว่ ใช้ฝึกและทำ CTF (หน้า 12) | Intentionally insecure training web app |
| OWASP ZAP | Zed Attack Proxy: เครื่องมือ security testing ฟรี (หน้า 12) | Free web security testing proxy |
| OWASP Top 10 | เอกสาร awareness ที่รวมความเสี่ยงร้ายแรงที่สุดของ web app (หน้า 12, 14) | Standard list of critical web app risks |
| WSTG | Web Security Testing Guide: คู่มือทดสอบความปลอดภัยเว็บ (หน้า 12) | OWASP testing guide |
| ASVS | Application Security Verification Standard: มาตรฐานสำหรับทดสอบ security controls และข้อกำหนดของ secure development (หน้า 15) | Verification standard for app security |
| MITRE | องค์กรที่ได้ทุนจากรัฐ ออกมาตรฐาน CWE/CVE (หน้า 16) | Government-funded standards organization |
| CWE | Common Weakness Enumeration: ประเภทของจุดอ่อน ไม่ผูกกับผลิตภัณฑ์ใด (หน้า 16) | Catalog of weakness types |
| CVE | Common Vulnerabilities and Exposures: ช่องโหว่จริงในผลิตภัณฑ์หรือระบบเฉพาะ (หน้า 16) | Specific vulnerability instance |
| Broken Access Control | การควบคุมสิทธิ์ผิดพลาด ทำให้เข้าถึงสิ่งที่ไม่มีสิทธิ์ได้ (A01, หน้า 17) | Users act outside intended permissions |
| Elevation of privilege | การยกระดับสิทธิ์ตัวเอง (หน้า 17) | Gaining higher privileges |
| Deny by default | ปฏิเสธทุกอย่างก่อน แล้วอนุญาตเฉพาะที่จำเป็น (หน้า 19, 47) | Block unless explicitly allowed |
| Rate limit | จำกัดจำนวน request ต่อช่วงเวลา (หน้า 19) | Limiting request frequency |
| JWT | JSON Web Token: token ที่ต้อง invalidate ที่ server หลัง logout (หน้า 19) | JSON-based auth token |
| Cryptographic Failures | ความล้มเหลวด้านการเข้ารหัส เช่น ไม่มี TLS หรือใช้ algorithm อ่อนแอ (A02, หน้า 20) | Weak/missing cryptography |
| Data at rest / in transit | ข้อมูลขณะจัดเก็บ / ขณะส่ง (หน้า 20) | Stored data / data being transmitted |
| TLS | โปรโตคอลเข้ารหัสการสื่อสาร (หน้า 20) | Transport Layer Security |
| Hard coded password | รหัสผ่านที่ฝังไว้ในโค้ด (หน้า 20) | Password embedded in source code |
| Man in the middle | การดักกลางทางการสื่อสาร (หน้า 20) | Intercepting communication |
| Salt / Unsalted hash | ค่าสุ่มที่เติมก่อน hash / hash ที่ไม่เติม salt (หน้า 21) | Random value added before hashing |
| Rainbow table | ตาราง hash ที่คำนวณไว้ล่วงหน้าเพื่อ crack รหัสผ่าน (หน้า 21) | Precomputed hash lookup table |
| Injection | การส่ง untrusted data ไปยัง interpreter จนรันคำสั่งที่ไม่ตั้งใจ (A03, หน้า 23) | Untrusted data executed by interpreter |
| Validation / Sanitization | ปฏิเสธข้อมูลน่าสงสัย / ทำความสะอาดส่วนที่น่าสงสัย (หน้า 25) | Reject vs clean suspicious input |
| ORM | Object-relational mapping (หน้า 23) | Mapping objects to DB tables |
| Insecure Design | ข้อบกพร่องตั้งแต่การออกแบบ แก้ทีหลังแพงถึง 100 เท่า (A04, หน้า 26) | Flaws in design, not implementation |
| Shift left | นำ security เข้าไปตั้งแต่ช่วงต้นของการพัฒนา (หน้า 26) | Integrating security early |
| Threat modeling | วิเคราะห์ว่าต้องมี control ตรงไหนและทำงานได้หรือไม่ (หน้า 26, 28) | Identifying threats and needed controls |
| Secure development lifecycle | วงจรการพัฒนาซอฟต์แวร์ที่มี security ทุกขั้น (หน้า 28) | SDLC with security built-in |
| Plausibility checks | ตรวจความสมเหตุสมผลของข้อมูลในทุก tier (หน้า 28) | Sanity checks at each tier |
| NIST 800-63b | มาตรฐานที่ห้ามใช้ questions and answers ในการกู้รหัส (หน้า 27) | NIST digital identity guideline |
| Security Misconfiguration | ตั้งค่าความปลอดภัยผิด เช่น ใช้ default account (A05, หน้า 29) | Insecure configuration |
| Hardening | ทำให้ระบบปลอดภัยขึ้นโดยปิดสิ่งที่ไม่จำเป็น (หน้า 29, 31) | Reducing attack surface |
| Verbose errors | error message ที่ละเอียดเกินไป (หน้า 29) | Overly detailed error output |
| CSP (Cloud Service Provider) | ผู้ให้บริการคลาวด์ (หน้า 30) | Cloud service provider |
| Vulnerable and Outdated Components | ใช้ library/framework ที่มีช่องโหว่หรือล้าสมัย (A06, หน้า 32) | Using components with known flaws |
| Remote Code Execution (RCE) | การรันโค้ดใด ๆ บน server จากระยะไกล (หน้า 33, 39) | Executing arbitrary code remotely |
| Apache Struts 2 | web framework สำหรับ Java EE ที่มี CVE-2017-5638 (หน้า 33) | Java web framework |
| Backdoor | ช่องทางลับที่ฝังไว้ใน component (หน้า 33) | Hidden access mechanism |
| CI/CD | กระบวนการ build และ deploy อัตโนมัติ (หน้า 34, 38) | Continuous integration/delivery |
| Identification and Authentication Failures | ช่องโหว่ในการยืนยันตัวตนและการจัดการ session (A07, หน้า 35) | Broken login/session handling |
| Credential stuffing | ใช้รายการ username/password ที่หลุดมาไล่ลอง login (หน้า 35–36) | Automated reuse of leaked credentials |
| Password oracle | แอปที่บอกได้ว่า credential ใดถูกต้อง (หน้า 36) | System revealing credential validity |
| Brute force | ลองรหัสผ่านทุกแบบ (หน้า 35) | Exhaustive guessing |
| Multi factor authentication | ยืนยันตัวตนหลายปัจจัย (something you have/are/know) (หน้า 37) | Multiple authentication factors |
| Session ID / Entropy | รหัส session ที่ต้องสุ่มและมี entropy สูง (หน้า 37) | Session identifier randomness |
| Idle / Absolute timeout | หมดอายุเมื่อไม่ใช้งาน / หมดอายุตามเวลาสูงสุด (หน้า 37) | Session expiry types |
| Software and Data Integrity Failures | ไม่ตรวจ integrity ของ update, plugin หรือ pipeline (A08, หน้า 38) | Lack of integrity verification |
| CDN | Content delivery network (หน้า 38) | Content delivery network |
| Signed firmware | firmware ที่มี digital signature ยืนยัน (หน้า 39) | Firmware with verified signature |
| Serialization / Deserialization | แปลง object เป็น format สำหรับเก็บหรือส่ง / แปลงกลับเป็น object (หน้า 40) | Object ↔ storable format |
| Insecure Deserialization | deserialize ข้อมูลไม่น่าเชื่อถือจนถูก RCE (หน้า 39–40) | Unsafe deserialization of untrusted data |
| Digital signature | กลไกยืนยันแหล่งที่มาและ integrity ของข้อมูล (หน้า 39, 41) | Authenticity/integrity mechanism |
| Security Logging and Monitoring Failures | ไม่มี log หรือ monitoring พอจะตรวจจับ breach (A09, หน้า 42) | Insufficient detection capability |
| Data breach | ข้อมูลลับหลุดสู่สภาพแวดล้อมที่ไม่น่าเชื่อถือ (หน้า 42) | Release of confidential data |
| Centralized log management | ระบบรวม log จากหลายแหล่ง (หน้า 44) | Central log collection |
| Incident response and recovery plan | แผนรับมือและกู้คืนเหตุการณ์ (หน้า 44) | Plan for handling incidents |
| SSRF | Server-Side Request Forgery: บังคับ server ให้ส่ง request ไปยังปลายทางที่ผู้โจมตีเลือก (A10, หน้า 45) | Server tricked into making requests |
| ACL | Access control list (หน้า 45) | Network access rules |
| Positive allow list | รายการปลายทางที่อนุญาตเท่านั้น (หน้า 47) | Whitelist of permitted values |
| SQL Injection (SQLi) | การใส่ SQL statement ผ่าน input เพื่อสั่งงานฐานข้อมูล (หน้า 49) | Injecting SQL via input |
| `--` (SQL comment) | เครื่องหมาย comment ใน SQL ใช้ตัด query ส่วนที่เหลือ (หน้า 51) | SQL comment indicator |
| UNION attack | ใช้ UNION ดึงข้อมูลจากตารางอื่น (หน้า 55–59) | Appending results from another query |
| NULL (ใน UNION) | ใช้หาจำนวนคอลัมน์ เพราะแปลงเป็นชนิดข้อมูลใดก็ได้ (หน้า 59) | Type-agnostic placeholder |
| information_schema | views ที่เก็บข้อมูลตารางและคอลัมน์ (ยกเว้น Oracle) (หน้า 62) | Metadata views of a DB |
| Blind SQL injection | SQLi ที่ไม่เห็นผลลัพธ์ ต้องอนุมานจากพฤติกรรม (หน้า 63) | SQLi without visible output |
| Time delay | ใช้การหน่วงเวลาตามเงื่อนไขเพื่ออนุมานข้อมูล (หน้า 63) | Conditional delay inference |
| Out-of-band channel | ส่งข้อมูลออกทางช่องอื่น เช่น DNS lookup (หน้า 63) | Exfiltration via separate channel |
| Batched SQL statements | หลายคำสั่งที่คั่นด้วย `;` (หน้า 64) | Multiple statements separated by semicolons |
| Low privileged account | บัญชีฐานข้อมูลที่มีสิทธิ์น้อยที่สุดสำหรับแอป (หน้า 67) | Minimal-permission DB account |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| OWASP ZAP (Zed Attack Proxy) | เครื่องมือ security testing ฟรี สำหรับ pen-testers, devs, QA และ CI/CD integration (หน้า 12) | — (แนะนำชื่อเท่านั้น) |
| OWASP Juice Shop | เว็บที่มีช่องโหว่ไว้ฝึก security training, awareness demos, CTF (หน้า 12) | — |
| OWASP Top Ten / WSTG / ASVS | เอกสารอ้างอิงด้านความเสี่ยง การทดสอบ และการ verify (หน้า 12, 15) | — |
| Java Serial Killer | เครื่องมือที่ผู้โจมตีใช้ทำ RCE ผ่าน insecure deserialization (หน้า 39) | ผู้โจมตีเห็น signature "r00" (base64) แล้วใช้เครื่องมือนี้ |
| Rainbow table | ใช้ crack hash ที่ไม่มี salt (หน้า 21) | — |
| GPUs | ใช้ crack hash จากฟังก์ชันที่ง่ายหรือเร็วเกินไป (หน้า 21) | — |
| Automated scanner | ตรวจ configuration ในทุก environment (หน้า 31) | — |
| CI/CD tools | แจ้งเตือน component ที่ล้าสมัย (หน้า 34) | — |
| npm / Maven | ตัวจัดการ dependencies ที่ต้องดึงจาก trusted repositories (หน้า 41) | — |
| SQL payloads | คำสั่ง/อินพุตที่ใช้ทดสอบ SQLi ในไฟล์ (หน้า 24, 51–64) | `' or '1'='1`, `Gifts'--`, `admin'--`, `' OR 1=1--`, `Wiley' UNION SELECT username,password,uid FROM users--`, `' UNION SELECT NULL--`, `' UNION SELECT @@version--`, `SELECT * FROM v$version`, `SELECT version()`, `information_schema.tables/columns`, `SELECT * FROM Users; DROP TABLE Suppliers` |
| SSRF request | ตัวอย่าง forged request (หน้า 46) | `GET /index.php?url=http://192.0.2.100/admin/ HTTP/1.1` / `Host: example.com` |

> หมายเหตุ: ไฟล์นี้**ไม่มี** Burp Suite, sqlmap หรือคำสั่งใช้งานของ ZAP

### จุดที่น่าจะออกสอบ
- OWASP ย่อมาจากอะไร, เป็นองค์กรแบบไหน (nonprofit), Flagship Projects (Juice Shop, ZAP, Top Ten, WSTG) (หน้า 8–12)
- รายชื่อ OWASP Top 10 **2021** ทั้ง 10 ข้อตามลำดับ และหมวดใหม่ 3 หมวด: **A04 Insecure Design, A08 Software and Data Integrity Failures, A10 SSRF** (หน้า 14)
- การจับคู่ 2017 → 2021 เช่น Broken Access Control ขึ้นจากอันดับ 5 เป็นอันดับ 1, Injection ลงมาที่ 3, Sensitive Data Exposure กลายเป็น Cryptographic Failures (หน้า 14)
- ความต่าง **CWE กับ CVE** (weakness type กับ specific instance) และ MITRE (หน้า 16)
- ASVS ใช้ทำอะไร (หน้า 15)
- ตัวอย่างการโจมตีของแต่ละหมวด: แก้ `acct=notmyacct` (A01), unsalted hash กับ rainbow table (A02), `' or '1'='1` (A03), questions and answers (A04), default account / sample app (A05), CVE-2017-5638 Struts 2 (A06), credential stuffing และ session timeout (A07), unsigned firmware และ "r00" + Java Serial Killer (A08), breach ข้อมูลเด็ก 3.5 ล้านคน (A09), `url=http://192.0.2.100/admin/` (A10)
- วิธีป้องกันที่จำง่าย: deny by default, JWT invalidate หลัง logout (A01); MFA และ session ID ใหม่หลัง login (A07); digital signature (A08); positive allow list และปิด HTTP redirections (A10)
- เวลาเฉลี่ยกว่าจะพบ breach ประมาณ **200 วัน** (หน้า 42); Insecure design แก้ทีหลังแพงถึง **100 เท่า** (หน้า 26)
- Serialization กับ Deserialization ต่างกันอย่างไร (หน้า 40)
- Validation (reject) กับ Sanitization (clean) (หน้า 25)
- SQLi 5 ประเภท (หน้า 50) และการเขียน payload หรือ query ผลลัพธ์: `Gifts'--`, `admin'--`, `' OR 1=1--` (หน้า 51–53)
- กฎของ UNION (จำนวนคอลัมน์เท่ากัน ชนิดข้อมูลเข้ากันได้ ลำดับเดียวกัน) และเทคนิคใช้ `NULL` หาจำนวนคอลัมน์ (หน้า 56, 59)
- Query หาเวอร์ชันแยกตาม DB: MS/MySQL `@@version`, Oracle `v$version`, PostgreSQL `version()`; information_schema ใช้ไม่ได้กับ Oracle (หน้า 61–62)
- Blind SQLi 3 เทคนิค: เงื่อนไขจริง/เท็จ, time delay, out-of-band (DNS) (หน้า 63)
- Batched statements ที่ใช้ `;` (หน้า 64)
- ต้นเหตุของ SQLi คือ invalid input checking และวิธีป้องกัน 5 ข้อ (หน้า 65–67)
