# Labs: Cryptography / John the Ripper / RSA / CTF Challenge

> สรุปจากไฟล์แล็บ 5 ไฟล์ เพื่อใช้ทบทวนสอบ อ้างอิงเลขหน้าจากไฟล์ PDF จริง
> หมายเหตุ: ไฟล์ `.docx` ที่ชื่อเดียวกัน (Challenge, Cryptography Lab, Lab_John, RSA DemonstrationLab) คือ **ไฟล์ต้นฉบับ Word ของรายงานฉบับเดียวกันกับ PDF** เนื้อหาเหมือนกันทุกอย่าง

---

## Challenge (10 หน้า)

### ภาพรวม
โจทย์ CTF 3 ข้อ ครอบคลุม 3 แนวทาง:
1. **Decoding/Cryptography** – ถอดรหัสข้อความซ้อนหลายชั้นด้วย CyberChef
2. **Steganography / PDF forensics** – หาข้อความซ่อนในไฟล์ PDF
3. **OSINT** – สืบหาข้อมูลของ IP address จากแหล่งข้อมูลสาธารณะ

### ขั้นตอนและเนื้อหาละเอียด

**Challenge 1: Uncover the original message (หน้า 1–2)**
- โจทย์: ใช้ CyberChef (`https://gchq.github.io/CyberChef/`) ถอดข้อความต้นฉบับจากไฟล์ `basic.txt` (ข้อความ cipher ยาวเป็น Base64 ลงท้ายด้วย `...2OCA2OSA2MQ==`)
- วิธีทำ (หน้า 2): วาง cipher text ลงในช่อง Input แล้วประกอบ Recipe เรียงชั้นตามลักษณะการเข้ารหัส (คาดเดาทีละชั้น):
  1. `From Base64` (Alphabet `A-Za-z0-9+/=`, ติ๊ก Remove non-alphabet chars)
  2. `From Decimal` (Delimiter = Space)
  3. `From Base64`
  4. `From Binary` (Delimiter = Space, Byte Length = 8)
- **ผลลัพธ์ (flag):** `CTF101{•••}`

**Challenge 2: Secret Meeting Note (หน้า 3–7)**
- โจทย์: หาข้อความซ่อนในไฟล์ `secret-meeting-notes.pdf` ทำทั้งหมดบน **Kali Linux** (path `~/Downloads/Challenge`)
- ขั้นตอน (ตามเลขข้อในไฟล์):
  1. (หน้า 3) ยืนยันว่าเป็นไฟล์ PDF จริง (เช็ค signature):
     ```bash
     file secret-meeting-notes.pdf
     # => secret-meeting-notes.pdf: PDF document, version 1.3, 4 page(s)
     ```
  2. (หน้า 3) ดูโครงสร้าง byte ต้นไฟล์ หา hidden data:
     ```bash
     xxd secret-meeting-notes.pdf | head -2
     # ขึ้นต้น 2550 4446 2d31 ... (%PDF-1.3)
     ```
     อ้างอิงตาราง magic number `25 50 44 46 2D` = `%PDF-` จาก List of file signatures (Wikipedia)
  3. (หน้า 3) grep หาคำที่น่าสนใจ:
     ```bash
     strings secret-meeting-notes.pdf | grep -iE "flag|ctf|pass|key|encrypt"
     ```
  4. (หน้า 4) ตรวจ object ภายใน PDF (ซ่อน data ใน Streams/attachments) มองหา `/ObjStm`, `/JS`, `/FlateDecode`, `/EmbeddedFile`:
     ```bash
     pdf-parser secret-meeting-notes.pdf
     pdf-parser secret-meeting-notes.pdf | grep /FlateDecode
     ```
     (พบ `/FlateDecode` จำนวนมาก และพบว่ามี 26 stream objects – หน้า 5)
  5. (หน้า 5) เปิด 2 Terminal เพื่อไล่ดู object ทีละตัว:
     ```bash
     pdf-parser.py -f -o <object_number> secret-meeting-notes.pdf
     ```
  6. (หน้า 5–6) **Object 39** เป็น CMap object map character code → Unicode codepoint (เช่น `<21>` → `U+2820`, `<22>` → `U+2807`, `<23>` → `U+2815`):
     ```bash
     pdf-parser -f -o 39 secret-meeting-notes.pdf
     ```
     ค่า Unicode ที่ได้อยู่ใน block **Braille Patterns (U+2800–U+28FF)**
  7. (หน้า 6–7) Copy stream จาก object 39 ไปตีความด้วย ChatGPT → ได้เป็น **Braille pattern** แปลได้ว่า **"Looking closely is worth it"**
  8. (หน้า 7) แปลง PDF เป็น text เพื่อหา pattern เพิ่ม:
     ```bash
     pdftotext secret-meeting-notes.pdf pdftotext.txt
     xdg-open pdftotext.txt
     ```
     (เปิดดูพบเนื้อหา meeting note ปกติ เช่น "Encrypted Deployment and Temporal Analysis Meeting", Date: May 28 2024, Attendees codename Falcon/Sparrow/Wolf — ไม่มี Braille pattern เพิ่ม)
  9. (หน้า 8–9) กลับไปสำรวจ object ต่อ พบ CMap อีกครั้งที่ **Object 45** นำ mapping ไปตีความด้วย ChatGPT
- **ข้อความที่ถอดได้จาก Object 45:** `Encrypted DlomTasimg` (ไฟล์ระบุว่าน่าจะเป็น typo ของ "Encrypted something")

**Challenge 3: OSINT (หน้า 9–10)**
- โจทย์: ได้ IP `70.34.255[.]28` ให้ใช้ OSINT หาว่าเกี่ยวข้องกับ threat actor ใด
- ขั้นตอน:
  1. ระบุ Geolocation ด้วย **IPinfo.io** ได้ JSON: `hostname = 70.34.255.28.vultrusercontent.com`, city Warsaw/Poland, ASN `AS20473` (The Constant Company, LLC, type = hosting), `is_hosting: true`, ไม่ใช่ proxy/tor/vpn
  2. (ไฟล์ระบุเพิ่มว่า) IP ชี้ตำแหน่ง Ashburn, Virginia, USA – ISP **Comcast Cable Communications, LLC**
  3. ตรวจ **WHOIS** พบว่า IP เป็นของ Comcast จัดสรรให้ user ทั่วไป
  4. ตรวจประวัติด้วย **VirusTotal** → **ไม่พบว่า IP นี้ทำกิจกรรมอันตราย / ไม่สามารถระบุ threat actor ได้ชัดเจน**
  - (อธิบายเพิ่ม) ข้อมูลในไฟล์ขัดแย้งกันเอง: IPinfo บอก Warsaw/Vultr(The Constant Company) แต่ตอนท้ายสรุปเป็น Ashburn/Comcast — สรุปสุดท้ายคือหา threat actor ที่ชัดเจนไม่ได้

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| CTF (Capture The Flag) | การแข่งขัน/โจทย์หา "flag" ที่ซ่อนไว้ | Security challenge where you find a hidden flag |
| Flag | ข้อความลับที่เป็นคำตอบของโจทย์ | Secret string proving a challenge is solved |
| Base64 | การ encode ข้อมูล binary เป็นตัวอักษร ASCII | Binary-to-text encoding scheme |
| Steganography | การซ่อนข้อความไว้ในไฟล์อื่น (เช่น PDF) | Hiding data inside another file |
| File signature / Magic number | ไบต์ต้นไฟล์ที่บอกชนิดไฟล์ (`%PDF`) | Leading bytes identifying file type |
| Stream / `/FlateDecode` | data ที่ถูกบีบอัดใน object ของ PDF | Compressed data stream in a PDF object |
| CMap | ตารางจับคู่ character code → Unicode ใน PDF | Maps character codes to Unicode in PDF |
| Braille Patterns (U+2800–U+28FF) | บล็อก Unicode ของอักษรเบรลล์ | Unicode block for Braille characters |
| OSINT | การสืบหาข้อมูลจากแหล่งเปิดสาธารณะ | Open-Source Intelligence |
| Geolocation / WHOIS | หาตำแหน่ง/เจ้าของของ IP | Locate / find owner of an IP |

### เครื่องมือ (Tools) ที่ใช้
| Tool | ใช้ทำอะไร | คำสั่งที่ใช้ในไฟล์ |
|---|---|---|
| CyberChef | ถอด cipher หลายชั้น (Challenge 1) | Recipe: From Base64 → From Decimal → From Base64 → From Binary |
| Kali Linux | ระบบที่ใช้ทำ Challenge 2 | — |
| `file` | เช็คชนิดไฟล์ | `file secret-meeting-notes.pdf` |
| `xxd` | ดู hex dump ต้นไฟล์ | `xxd secret-meeting-notes.pdf \| head -2` |
| `strings` + `grep` | หาคำที่ซ่อนในไฟล์ | `strings ... \| grep -iE "flag\|ctf\|pass\|key\|encrypt"` |
| `pdf-parser` / `pdf-parser.py` | แยกดู object/stream ใน PDF | `pdf-parser -f -o 39 secret-meeting-notes.pdf` |
| `pdftotext` | แปลง PDF เป็น text | `pdftotext secret-meeting-notes.pdf pdftotext.txt` |
| ChatGPT | ช่วยตีความ CMap/Braille mapping | — |
| IPinfo.io | หา geolocation ของ IP | — |
| WHOIS | หาเจ้าของ IP | — |
| VirusTotal | เช็คประวัติอันตรายของ IP | — |

### จุดที่น่าจะออกสอบ
- การประกอบ Recipe ของ CyberChef แบบหลายชั้น (รู้ว่า From Base64/From Decimal/From Binary ทำอะไร)
- flag ข้อ 1: `CTF101{•••}`
- การ forensics PDF: `file`, `xxd`, `strings|grep`, `pdf-parser`, `pdftotext` และความหมายของ `/FlateDecode`, CMap, obj X 0
- เรื่อง Braille Patterns block (U+2800–U+28FF) ใช้ซ่อนข้อความ
- OSINT: IPinfo.io / WHOIS / VirusTotal ใช้ทำอะไร, ASN / hosting provider / threat-actor attribution

---

## Cryptography Lab (13 หน้า)

### ภาพรวม
แล็บ **Exploring Encryption with CyberChef** ฝึกใช้เทคนิคเข้ารหัสพื้นฐานบน CyberChef 5 แบบ (Caesar/ROT13, XOR, Base64, AES, PGP) และตอบคำถามเปรียบเทียบข้อดี-ข้อเสียของแต่ละวิธี

### ขั้นตอนและเนื้อหาละเอียด

**Exercise 1: Caesar Cipher (ROT13) (หน้า 2)**
- ค้น "ROT13" ลาก operation มาวาง → พิมพ์ "The quick brown fox" → Bake
- Recipe ในภาพใส่ ROT13 สองชั้น (เข้ารหัสแล้ว decrypt กลับ) → Output กลับเป็น "The quick brown fox" (ROT13 ทำซ้ำ 2 ครั้งได้ข้อความเดิม)

**Exercise 2: XOR Encryption (หน้า 3)**
- ค้น "XOR" → ใส่ Key = `secret` (Scheme = Standard, HEX), Input = "Hello world"
- Output เป็นค่า XOR; ใช้ Key เดิม XOR ซ้ำ → ถอดกลับได้ "Hello world"

**Exercise 3: Base64 Encoding (หน้า 4)**
- Recipe `To Base64` → Input "Hello World" → Output `SGVsbG8gV29ybGQ=`
- เพิ่ม `From Base64` ต่อ → Output กลับเป็น "Hello World"

**Exercise 4: Advanced Encryption (AES) (หน้า 5)**
- Hint ในโจทย์: "What is Fork operation?"
- Input เป็น 4 บรรทัด ciphertext เช่น `U6cA0twJSNzilOOdU/rtFA==` ฯลฯ
- Key = `2b7e151628aed2a6abf7158809cf4f3c`, IV = `2b7e151628aed2a6abf7158809cf4f3c`
- Recipe: `Fork` (split/merge delimiter = `\n`) → `From Base64` → `Remove null bytes` → `AES Decrypt` (Mode CBC, Input Raw, Output Raw)
- **ผลลัพธ์ที่ decrypt ได้ (flags):**
  - `DI{•••}`
  - `DI{•••}`
  - และข้อความ `Congratulations on finishing the challenge! :)`
  - (บางบรรทัดขึ้น "Unable to decrypt input with these parameters." เพราะ Fork ทำให้แต่ละบรรทัดถอดแยกกัน)

**Exercise 5: Public Key Cryptography – PGP (หน้า 6–10)**
- `Generate PGP Key Pair` (RSA 1024, Name และ email ของผู้ทำแล็บ) → ได้ PGP Public key + Private key block (Keybase OpenPGP v2.1.15) (หน้า 6–8)
- `PGP Encrypt`: ใส่ public key + ข้อความ → ได้ PGP MESSAGE block (หน้า 9)
- `PGP Decrypt`: ใส่ private key + ciphertext → ถอดได้ข้อความอธิบาย PGP = Hybrid Cryptography (รวม symmetric + asymmetric) (หน้า 10)
- (หมายเหตุ: ไม่ขอคัดลอกคีย์ PGP เต็ม ๆ ของนักศึกษาลงในสรุปนี้ — เป็นคีย์ที่ generate ในแล็บ)

**คำตอบ Discussion Questions (หน้า 11–12):**
- ข้อดี/ข้อเสียแต่ละวิธี:
  - **ROT13:** ง่าย เร็ว ไม่ต้องใช้กุญแจ / แต่เป็นแค่การซ่อน ไม่ใช่เข้ารหัสจริง
  - **XOR:** ง่าย เร็ว ใช้ logical op ถอดกลับง่าย / ความปลอดภัยขึ้นกับ Key ถ้า Key สั้น/ซ้ำจะโดน known-plaintext หรือ frequency analysis (ถ้า Key ยาวเท่าข้อความและไม่ซ้ำ = One-time pad จะปลอดภัยมากแต่จัดการ Key ยาก)
  - **Base64:** มาตรฐานสากล แปลง binary เป็น ASCII ได้ / เป็นแค่ encoding ไม่ใช่ encryption ถอดกลับง่าย ขนาดโตขึ้น ~33%
  - **AES:** ปลอดภัยสูง (symmetric ที่ดีที่สุดปัจจุบัน) เร็ว ใช้ทรัพยากรน้อย / ต้องแลก shared secret key อย่างปลอดภัย ถ้า key หลุดถอดได้หมด
  - **PGP:** ปลอดภัยสูง Hybrid (AES+RSA) ไม่ต้องแลกกุญแจล่วงหน้า รองรับ Digital Signature / ขั้นตอนยุ่งยาก ใช้ทรัพยากรเยอะ ไม่เหมาะเข้ารหัสข้อมูลใหญ่ทั้งก้อน
- **ความซับซ้อนของ Key มีผลต่อความปลอดภัยอย่างไร:** Key ยิ่งซับซ้อน/ยาว ยิ่งปลอดภัย (brute-force ยากขึ้น) แต่แลกมากับความยุ่งยากในการจัดการ Key
- **ทำไมต้องใช้ strong encryption ในงานจริง:** ยุคปัจจุบันมีข้อมูล sensitive จำนวนมาก การใช้ weak encryption ทำให้เกิดความไม่มั่นคง/ไม่ปลอดภัย

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| ROT13 / Caesar cipher | รหัสแทนที่เลื่อนตัวอักษร (ROT13 = เลื่อน 13) | Substitution cipher shifting letters |
| XOR cipher | เข้ารหัสด้วยการ XOR ข้อความกับ key | Encrypt by XOR-ing plaintext with a key |
| One-time pad | XOR ด้วย key ยาวเท่าข้อความและใช้ครั้งเดียว ปลอดภัยสมบูรณ์ | Perfectly secure cipher with random key = message length |
| Known-plaintext attack | โจมตีเมื่อรู้ทั้ง plaintext และ ciphertext | Attack using known plaintext–ciphertext pairs |
| Encoding vs Encryption | encode แปลงรูปแบบ (ถอดง่าย) ≠ encrypt เข้ารหัสลับ | Format conversion vs secret protection |
| AES (CBC mode) | Symmetric block cipher ยอดนิยม โหมด CBC ใช้ IV | Symmetric block cipher; CBC chains blocks with IV |
| Key / IV | กุญแจเข้ารหัส / ค่าเริ่มต้นสุ่มของ CBC | Secret key / Initialization Vector |
| Fork (CyberChef) | แยก input เป็นหลายส่วนแล้วประมวลผลแต่ละส่วนแยกกัน | Splits input and runs the rest of the recipe on each part |
| Symmetric vs Asymmetric | ใช้ key เดียวกัน vs public/private key | Same key both ways vs public/private key pair |
| PGP / Hybrid encryption | รวม symmetric + asymmetric + digital signature | Combines symmetric & public-key crypto |
| Digital Signature | ยืนยันตัวตนผู้ส่งและความถูกต้องของข้อมูล | Verifies sender identity & integrity |

### เครื่องมือ (Tools) ที่ใช้
| Tool | ใช้ทำอะไร | คำสั่ง/Operation ที่ใช้ในไฟล์ |
|---|---|---|
| CyberChef | เครื่องมือหลักทั้งแล็บ | ROT13, XOR, To/From Base64, Fork, Remove null bytes, AES Decrypt, Generate PGP Key Pair, PGP Encrypt, PGP Decrypt |

### จุดที่น่าจะออกสอบ
- ROT13 ทำซ้ำ 2 ครั้งได้ข้อความเดิม (เลื่อน 13 × 2 = 26)
- Base64 ของ "Hello World" = `SGVsbG8gV29ybGQ=` และข้อโต้ว่า encoding ≠ encryption
- การถอด AES ต้องใช้ Key+IV และหน้าที่ของ **Fork** operation (ถอดหลายบรรทัดพร้อมกัน); flags `DI{•••}`, `DI{•••}`
- ความต่าง Symmetric (AES) vs Asymmetric (RSA/PGP) และแนวคิด Hybrid ของ PGP
- One-time pad ปลอดภัยสมบูรณ์เพราะอะไร / ปัญหาของ XOR key สั้น

---

## Introduction to John (20 หน้า — เลกเชอร์แนะนำ John the Ripper)

### ภาพรวม
สไลด์บรรยายแนะนำเครื่องมือ **John the Ripper (JtR)** ว่าใช้ security auditing และ password recovery อย่างไร ครอบคลุมประวัติ ความสามารถ หลักการทำงาน ชนิดการโจมตี การป้องกัน และคำสั่งพื้นฐาน พร้อม outline ของแล็บ hands-on (ซึ่งทำจริงในไฟล์ Lab_John)

### ขั้นตอนและเนื้อหาละเอียด
- **Introduction (หน้า 2):** คนมักตั้ง password ง่าย ⇒ ถูก crack ง่าย ใช้ JtR หา password จาก hash ที่หลุด
- **Password Storage (หน้า 3):** เพิ่มความปลอดภัยด้วย **salt**
- **Background & History (หน้า 4):** พัฒนาโดย Solar Designer ปี 1996, open-source; เวอร์ชัน Community / Pro / **Jumbo (Jumbo John)** — Kali ติดตั้ง Jumbo John มาให้แล้ว
- **John the Ripper (หน้า 5):** password cracker เร็ว; รองรับ Dictionary / Brute-force / Hybrid attack; รองรับหลาย hash (MD5, SHA, NTLM ฯลฯ); รันบน CPU/GPU
- **Key Features (หน้า 6):** Wordlist Mode, Incremental Mode (brute-force กำหนด charset ได้), Rule-Based (prepend/append), รองรับ hash format หลายชนิด
- **How JtR Works (หน้า 7):** 1) เดา password แล้ว hash 2) เทียบกับ target hash 3) ถ้าตรง = cracked (เป็น one-way ไม่ใช่ reverse)
- **Common Attacks (หน้า 8):** Dictionary (wordlist), Brute-Force/Incremental (ลองทุก combination – ช้าสุดแต่ครบสุด), Single Crack (ใช้ข้อมูล user เช่น username/ชื่อ)
- **Best Practices & Defenses (หน้า 9):** ตั้ง password แข็งแรง, ใช้ **salt**, ใช้ hashing algorithm สมัยใหม่ที่ช้า เช่น **Argon2, scrypt, bcrypt**
- **Wordlists (หน้า 10):** Kali เก็บ wordlist ที่ `/usr/share/wordlists`; **RockYou.txt** มาจาก data breach ของ RockYou.com ปี 2009 มีกว่า 32 ล้าน password
- **Basic Syntax (หน้า 11):**
  ```bash
  john [options] [file path]
  john --wordlist=/usr/share/wordlists/rockyou.txt hash_to_crack.txt
  ```
- **Basic Usage (หน้า 12):**
  ```bash
  john --help                              # ดูวิธีใช้
  john --list=formats | grep -i MD5        # ดู hash format ที่รองรับ
  john --wordlist=rockyou.txt hash.txt     # crack
  john --show hash.txt                     # ดู password ที่ crack ได้
  john --restore                           # ทำ session ที่ค้างต่อ
  ```
- **Hands-On outline (หน้า 13–20):** upload `John-the-Ripper-The-Basics.zip` ลง Kali แล้ว unzip; แต่ละ Task:
  - Task04 basic hashes (ใช้ `python hash-id.py` ระบุชนิด)
  - Task05 Windows NTHash/NTLM (SAM database)
  - Task06 `/etc/shadow` + `unshadow`, sha512crypt
  - Task07 Single mode (prepend username กับ hash)
  - Task09 zip2john, Task10 rar2john, Task10/11 ssh2john (id_rsa)

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| John the Ripper (JtR) | เครื่องมือ crack password จาก hash | Password cracking tool |
| Jumbo John | เวอร์ชันขยายยอดนิยม (มากับ Kali) | Extended community version of JtR |
| Hash | ค่าที่ได้จาก one-way function ของ password | One-way fingerprint of data |
| Salt | สตริงสุ่มเติมก่อน hash กัน rainbow table | Random value added before hashing |
| Dictionary attack | ลอง password จาก wordlist | Try passwords from a wordlist |
| Brute-force / Incremental | ลองทุก combination | Try all character combinations |
| Single Crack Mode | เดาจากข้อมูล user (username/GECOS) | Guess from user info |
| Rule-based cracking | ดัดแปลงคำใน wordlist (prepend/append) | Mutate wordlist entries with rules |
| RockYou.txt | wordlist ชื่อดังจาก breach ปี 2009 | Famous leaked password list |
| Argon2 / scrypt / bcrypt | hashing algorithm ช้า ทนทาน brute-force | Slow, brute-force-resistant hashes |

### เครื่องมือ (Tools) ที่ใช้
| Tool | ใช้ทำอะไร | คำสั่งที่ใช้ในไฟล์ |
|---|---|---|
| John the Ripper | crack password | `john --wordlist=... hash.txt`, `john --show`, `john --list=formats`, `john --restore` |
| hash-id.py | ระบุชนิดของ hash | `python hash-id.py` |
| RockYou.txt | wordlist สำหรับ dictionary attack | `/usr/share/wordlists/rockyou.txt` |

### จุดที่น่าจะออกสอบ
- หลักการทำงาน JtR: hash แล้วเทียบ (ไม่ได้ reverse hash)
- 3 ชนิดการโจมตี: Dictionary / Brute-force (Incremental) / Single Crack — ต่างกันอย่างไร
- บทบาทของ salt และทำไมป้องกัน rainbow table / ทำให้ dictionary attack ยากขึ้น
- RockYou.txt คืออะไร มาจากไหน / path wordlist ใน Kali
- คำสั่งพื้นฐาน `--wordlist`, `--show`, `--single`, `--format`, `--list=formats`

---

## Lab_John (15 หน้า)

### ภาพรวม
แล็บ hands-on ของ John the Ripper บน Kali Linux ทำครบทุก Task: crack hash ทั่วไป, NTLM, `/etc/shadow`, single mode, zip, rar, และ SSH key — พร้อมบันทึกคำสั่ง ชนิด hash และ password ที่ crack ได้

### ขั้นตอนและเนื้อหาละเอียด

**Cracking Basic Hashes – Task04 (หน้า 1–2)**
- ใช้ `python hash-id.py` ระบุชนิด hash แล้ว crack ทีละไฟล์
- ตารางผล:

| ไฟล์ | Type of hash | cracked value |
|---|---|---|
| hash1.txt (`2e728dd31fb5949bc39cac5a9f066498`) | Raw-MD5 | `biscuit` |
| hash2.txt | Raw-SHA1 | `kangeroo` |
| hash3.txt | Raw-SHA256 | `microphone` |
| hash4.txt | whirlpool | `colossal` |

- คำสั่งตัวอย่าง:
  ```bash
  cat hash1.txt
  john --list=formats | grep -iF "md5"
  john --format=Raw-MD5 --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
  john --show --format=Raw-MD5 hash1.txt
  # ถ้า rockyou ยังเป็น .gz: sudo gzip -d /usr/share/wordlists/rockyou.txt.gz
  ```

**Cracking Windows Authentication Hashes – Task05 (หน้า 3–4)**
- NTHash/NTLM: Windows เก็บใน SAM database / Active Directory (NTDS.dit); สร้างจาก MD4 ของ password ที่ encode UTF-16-LE; ยาว 32 hex (128-bit); **ไม่มี salt** จึง vulnerable ต่อ rainbow table
- hash ตัวอย่าง `5460C85BD858A11475115D2DD3A82333`
- คำสั่ง / ผล:
  ```bash
  cat ntlm.txt
  john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt ntlm.txt
  john --show ntlm.txt
  ```
  - Type = **NT**, cracked value = **`mushroom`**

**Cracking Hashes from /etc/shadow – Task06 (หน้า 5–7)**
- ต้องรวม `/etc/passwd` กับ `/etc/shadow` ด้วย `unshadow` ก่อน; field password hash ใน shadow เป็นรูป `$id$salt$hashed` (หรือ `$id$rounds=XXXX$salt$hashed`)
- รหัส `$id$`: `$1$`=md5crypt, `$2a$/$2y$/$2b$`=bcrypt, `$5$`=sha256crypt, `$6$`=sha512crypt (default ของ Linux)
- คำสั่ง / ผล:
  ```bash
  unshadow local_passwd local_shadow > unshadowed.txt
  john --format=sha512crypt --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
  john --show unshadowed.txt
  ```
  - root password = **`1234`**

**Single Crack Mode – Task07 (หน้า 8–9)**
- Single mode สร้าง wordlist จากข้อมูล user (username, GECOS, home path) ไม่ง้อ rockyou; ต้อง prepend username ให้ hash เป็นรูป `username:hash`
- hash07.txt = `7bf6d9bb82bed1302f331fc6b816aada` (32 hex → Raw-MD5) แก้เป็น `joker:7bf6d9bb82bed1302f331fc6b816aada`
- คำสั่ง / ผล:
  ```bash
  cat hash07.txt
  john --single --format=raw-md5 hash07.txt
  john --show --format=Raw-MD5 hash07.txt
  ```
  - joker password = **`Jok3r`**

**Cracking Password Protected Zip – Task09 (หน้า 9–11)**
```bash
zip2john secure.zip > zip_hash.txt
cat zip_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt
john --show zip_hash.txt
unzip secure.zip
cd Zippy && ls && cat flag.txt
```
- password = **`pass123`**; ข้างใน zip มีโฟลเดอร์ `Zippy` → `flag.txt` = `THM{•••}`

**Cracking Password-Protected RAR – Task10 (หน้า 12–13)**
```bash
rar2john secure.rar > rar_hash.txt
cat rar_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
john --show rar_hash.txt
unrar x secure.rar
cat flag.txt
```
- password = **`password`**; ข้างในมี `flag.txt` = `THM{•••}`

**Cracking SSH Key Passwords – Task11 (หน้า 14–15)**
```bash
file id_rsa
ssh2john id_rsa > id_rsa.hash
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa.hash
john --show id_rsa.hash
xdg-open id_rsa
```
- passphrase ของ private key `id_rsa` = **`mango`**

> (หมายเหตุ: password และ flag เหล่านี้เป็นค่าตัวอย่างของแล็บที่ crack ได้ ไม่ใช่รหัสบัญชีจริง)

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Raw-MD5 / Raw-SHA1 / Raw-SHA256 / whirlpool | ชนิด hash ดิบ (ไม่มี salt) | Unsalted hash formats |
| NTHash / NTLM | hash password ของ Windows (MD4 ของ UTF-16-LE, ไม่มี salt) | Windows password hash format |
| SAM / NTDS.dit | ที่เก็บ hash ใน Windows / AD | Windows / Active Directory password store |
| `/etc/shadow` / `/etc/passwd` | ไฟล์เก็บ hash / ข้อมูล user ใน Linux | Linux password hash / user info files |
| unshadow | รวม passwd+shadow ให้ John อ่านได้ | Combine passwd & shadow for John |
| sha512crypt (`$6$`) | hashing แบบมี salt+rounds บน Linux | Salted SHA-512 crypt (Linux default) |
| `$id$salt$hashed` | รูปแบบ field hash ใน shadow | Shadow hash field format |
| GECOS | ฟิลด์ข้อมูลผู้ใช้ใน passwd (ใช้ใน single mode) | User info field used by single mode |
| zip2john / rar2john / ssh2john | แปลงไฟล์ zip/rar/id_rsa เป็น hash ให้ John | Convert archives/keys to John hash format |
| id_rsa / passphrase | SSH private key / รหัสปลดล็อก key | SSH private key / its password |

### เครื่องมือ (Tools) ที่ใช้
| Tool | ใช้ทำอะไร | คำสั่งที่ใช้ในไฟล์ |
|---|---|---|
| John the Ripper | crack ทุก hash | `john --format=... --wordlist=... file`, `john --single`, `john --show` |
| hash-id.py | ระบุชนิด hash | `python hash-id.py` |
| unshadow | รวม passwd+shadow | `unshadow local_passwd local_shadow > unshadowed.txt` |
| zip2john | แปลง zip → hash | `zip2john secure.zip > zip_hash.txt` |
| rar2john | แปลง rar → hash | `rar2john secure.rar > rar_hash.txt` |
| ssh2john | แปลง id_rsa → hash | `ssh2john id_rsa > id_rsa.hash` |
| unzip / unrar | แตกไฟล์หลังได้ password | `unzip secure.zip`, `unrar x secure.rar` |
| file / cat / xdg-open | ดูชนิด/เนื้อหาไฟล์ | `file id_rsa`, `cat flag.txt` |

### จุดที่น่าจะออกสอบ
- NTLM: สร้างจาก MD4 + UTF-16-LE, ไม่มี salt, เก็บใน SAM → crack ด้วย `--format=NT`
- `/etc/shadow`: ต้อง `unshadow` ก่อน; จำรหัส `$1$/$5$/$6$/$2y$` = algorithm อะไร; `$6$` = sha512crypt
- Single mode ต้อง prepend `username:hash` และใช้เมื่อ password เกี่ยวกับ username (joker → Jok3r)
- ลำดับ workflow: `*2john` → สร้าง hash → `john --wordlist` → `john --show` → แตกไฟล์
- ค่าที่ crack ได้ (สำหรับเทียบ): biscuit/kangeroo/microphone/colossal, NT=mushroom, root=1234, joker=Jok3r, zip=pass123, rar=password, ssh=mango
- flag: `THM{•••}`, `THM{•••}`

---

## RSA DemonstrationLab (6 หน้า)

### ภาพรวม
แล็บ 2 ส่วน: (1) เดินทีละขั้นของ RSA บน CryptTool **RSA step-by-step** (เลือก p,q → คำนวณ n, φ, e, d → เข้ารหัส) และอภิปรายผล; (2) เล่น **OpenSSL** (CrypTool Web OpenSSL) ทำ hash ด้วยหลาย algorithm แล้วตอบคำถามเรื่อง hash

### ขั้นตอนและเนื้อหาละเอียด

**Part 1: RSA Demonstration Lab (หน้า 1–5)** — `https://www.cryptool.org/en/cto/rsa-step-by-step/`
- **Step 1 – เลือกจำนวนเฉพาะ:** p = **257**, q = **593** (ต้องต่างกัน)
- **Step 2.1 – n:** `n = p·q = 257 × 593 = ` **151552** *(อธิบายเพิ่ม: ค่า n ที่ถูกต้องคือ 152401; ตัวเลข 151552 ในข้อความคือค่า φ ที่พิมพ์สลับ — ภาพสเตปจริงแสดง n = 152401)*
- **Step 2.2 – φ(n):** `φ(n) = (p−1)(q−1) = (257−1)(593−1) = 256 × 592 = ` **151552**
- **Step 2.3 – e (encryption exponent):** เลือก e = **251** โดยต้อง coprime กับ φ(n): `gcd(251, 151552) = 1` ✓
- **Step 2.4 – d (decryption exponent):** d คือ multiplicative inverse ของ e: `(e·d) mod φ(n) = 1` คำนวณด้วย extended Euclidean → d = **84531**
- **Resulting Keys:**
  - Private key `(n, d)` = **(152401, 84531)**
  - Public key `(n, e)` = **(152401, 251)**
- **Step 3 – Encrypt** (`c = mᵉ mod n`, ต้อง 0 ≤ m < n = 152401):

| m (plaintext) | สูตร | c (ciphertext) |
|---|---|---|
| 1 | `1²⁵¹ mod 152401` | **1** |
| 10 | `10²⁵¹ mod 152401` | **81707** |
| 100 | `100²⁵¹ mod 152401` | **108044** |

- **อภิปรายผล (หน้า 4):** เมื่อ m = 1 จะได้ c = 1 เสมอ (1 ยกกำลังเท่าไรก็ได้ 1) แต่ m ค่าอื่นที่ไม่ใช่ 1 จะได้ ciphertext ที่นำไป decrypt กลับเป็นข้อความเดิมได้ด้วย private key (152401, 84531)

**Part 2: Play with OpenSSL (หน้า 5–6)** — `https://www.cryptool.org/en/cto/openssl/`
- คลิก tab "Hashes", Input = Text, พิมพ์ "Hello world", เลือก hash = sha1, คลิก Run
- ผลการ hash:
  ```bash
  echo 'Hello world' | openssl dgst -sha1
  # SHA1(stdin)= 33ab5639bfd8e7b95eb1d8d0b87781d4ffea4d5d

  echo 'Hello World' | openssl dgst -sha1
  # SHA1(stdin)= 648a6a6ffffdaa0badb23b8baf90b6168dd16b3a

  echo 'chipi chipi chapa chapa' | openssl dgst -md5
  # MD5(stdin)= 6af012cf1c8012626e0d9c85fa591879

  echo 'chipi chipi chapa chapa' | openssl dgst -sha256
  # SHA2-256(stdin)= 0215004f52e7710448634d6da597322b3d5c61c9b05c40925a433d465b80c10b
  ```
  - สังเกต: เปลี่ยนแค่ "world" → "World" ได้ hash ต่างกันสิ้นเชิง (avalanche effect — อธิบายเพิ่ม)
- **คำตอบคำถาม:**
  - *ทำไม hash algorithm ให้ output ยาวต่างกัน?* เพราะแต่ละ algorithm ออกแบบให้ output ยาวคงที่โดยไม่ขึ้นกับ length ของ input เช่น MD5 = 128 bit, SHA-256 = 256 bit
  - *input เดียวกันแต่ hash function ต่างกัน จะได้ output คล้ายกันไหม?* **ไม่** เพราะแต่ละ hash function มีการออกแบบ/ดำเนินการทางคณิตศาสตร์เฉพาะตัว

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| RSA | public-key cryptosystem จาก p, q | Public-key cryptosystem based on large primes |
| p, q | จำนวนเฉพาะสองตัวตั้งต้น | Two chosen prime numbers |
| n (RSA module) | `n = p·q` ใช้ใน key ทั้งสอง | Modulus, product of p and q |
| φ(n) (Euler phi) | `(p−1)(q−1)` จำนวนที่ coprime กับ n | Euler's totient of n |
| e (encryption exponent) | เลขที่เลือก coprime กับ φ(n) | Public exponent |
| d (decryption exponent) | multiplicative inverse ของ e mod φ(n) | Private exponent |
| coprime / gcd | ตัวหารร่วมมากเป็น 1 | Share no common divisor except 1 |
| multiplicative inverse | d ที่ทำให้ `e·d mod φ(n) = 1` | Inverse of e modulo φ(n) |
| Extended Euclidean algorithm | วิธีหา d | Algorithm to compute modular inverse |
| `c = mᵉ mod n` / `m = cᵈ mod n` | สูตรเข้ารหัส/ถอดรหัส RSA | RSA encrypt / decrypt formulas |
| Hash function (MD5/SHA-1/SHA-256) | ฟังก์ชัน one-way output ยาวคงที่ | Fixed-length one-way digest |
| Avalanche effect | input เปลี่ยนนิดเดียว output เปลี่ยนมาก | Small input change flips most of output |

### เครื่องมือ (Tools) ที่ใช้
| Tool | ใช้ทำอะไร | คำสั่งที่ใช้ในไฟล์ |
|---|---|---|
| CrypTool – RSA step-by-step | เดินขั้นตอน RSA (p,q,n,φ,e,d, encrypt) | (เว็บ) `rsa-step-by-step` |
| CrypTool – Web OpenSSL | ทำ hash/เข้ารหัส (shell จำลอง) | `openssl dgst -sha1`, `-md5`, `-sha256` |
| OpenSSL | hash ข้อความ | `echo '...' \| openssl dgst -<algo>` |

### จุดที่น่าจะออกสอบ
- คำนวณ RSA ครบขั้น: จาก p=257, q=593 → n=152401, φ=151552, e=251, d=84531 (จำสูตร `n=pq`, `φ=(p−1)(q−1)`, `gcd(e,φ)=1`, `e·d mod φ=1`)
- สูตรเข้า/ถอดรหัส `c = mᵉ mod n`, `m = cᵈ mod n`; ตัวอย่าง m=1→c=1, m=10→c=81707, m=100→c=108044
- ทำไม m=1 ได้ c=1 เสมอ และเงื่อนไข 0 ≤ m < n
- ความต่างของ public key (n,e) กับ private key (n,d)
- hash: output length คงที่ตาม algorithm (MD5=128bit, SHA-256=256bit); input เปลี่ยนนิดเดียว output ต่างสิ้นเชิง (avalanche); hash คนละตัวให้ผลต่างกันเพราะออกแบบต่างกัน
- SHA-1 ของ "Hello world" ≠ "Hello World" (แสดง case-sensitive)
