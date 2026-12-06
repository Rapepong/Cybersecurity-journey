# Wireless, Network Security Infrastructure, Defense & Access Control (Module 05, 06, 11, 13)

> แหล่งที่มา: ไฟล์ PDF ใน ชุดสไลด์ส่วนที่ 2 — อ้างอิงเลขหน้าเป็น "(หน้า N)" ตามลำดับหน้าใน PDF
> ข้อความที่ระบุ "(อธิบายเพิ่ม)" = คำอธิบายสั้น ๆ ที่ผู้สรุปเติมให้เข้าใจง่าย ไม่ได้อยู่ในสไลด์
> ข้อความที่ระบุ "(โน้ตในสไลด์)" = โน้ตลายมือ/ข้อความภาษาไทยที่มีคนเขียนเพิ่มไว้ในไฟล์ PDF (ไม่ใช่เนื้อหาต้นฉบับของ Cisco)

---

## 1. Cybersecurity Essentials 3.0-Module05 — Module 5: Wireless Network Communication

### ภาพรวม
โมดูลนี้อธิบายการทำงานของเครือข่ายไร้สาย (WLAN, มาตรฐาน 802.11) ตั้งแต่โหมดการเชื่อมต่อ, โครงสร้างเฟรม 802.11, วิธี CSMA/CA และขั้นตอนที่ client เชื่อมกับ AP จากนั้นกล่าวถึงภัยคุกคามต่อ WLAN (data interception, intruders, DoS, rogue AP, MITM/evil twin) และวิธีทำให้ WLAN ปลอดภัย (SSID cloaking, MAC filtering, WEP/WPA/WPA2/WPA3, Personal vs Enterprise, RADIUS) วัตถุประสงค์ของโมดูลคือ "Troubleshoot a wireless network" (หน้า 2)

### เนื้อหาละเอียด

#### 1.0 หัวข้อของโมดูล (หน้า 1–2)
- (โน้ตในสไลด์ หน้า 1) ข้อดีของไร้สาย: เคลื่อนย้ายสะดวก / ข้อเสีย: เป็น **half-duplex**, noise รบกวนง่าย; ส่วนแบบมีสายเป็น **full-duplex**
- หัวข้อ (หน้า 2):
  | Topic | Objective |
  |---|---|
  | Wireless Communications | Explain how wireless devices enable network communication |
  | WLAN Threats | Describe threats to WLANs |
  | Secure WLANs | Troubleshoot a wireless connection |

#### 5.1 Wireless Communications (หน้า 3–16)
- **Video – WLAN Operation** (หน้า 4) ครอบคลุม: Infrastructure Mode, Ad hoc mode, Tethering, BSS, ESS, 802.11 Frame Structure, CSMA/CA, Wireless Client and AP Association, Passive and Active Discovery Mode
- **Infrastructure mode** (หน้า 5): wireless router หรือ AP เชื่อม wireless clients เข้ากับ **wired distribution system** (ภาพ: AP ต่อกับ switch → router → Internet)
- **Ad hoc mode** (หน้า 6): ไม่มี wireless router/AP — อุปกรณ์ 2 เครื่องคุยกันแบบ **peer-to-peer (P2P)**
  - (โน้ตในสไลด์) Peer คือ entity ที่เท่าเทียมกัน ไม่มีใครใหญ่กว่ากัน
- **Tethering** (หน้า 6): รูปแบบหนึ่งของ ad hoc — smartphone/tablet ที่มี cellular data ทำตัวเป็น **personal hotspot**
- **BSS (Basic Service Set)** (หน้า 7): AP หนึ่งตัวกับ clients ในพื้นที่ BSA; แต่ละ BSS ระบุด้วย **BSSID** (MAC ของ AP เช่น 00d0:bc80:dd07)
  - (โน้ตในสไลด์) คนละ BSSID กันคุยกันไม่ได้
- **ESS (Extended Service Set)** (หน้า 7): เชื่อมหลาย BSS ผ่าน distribution system (Extended Service Area) ทำให้คนละ BSSID คุยกันได้
- **Wireless vs Wired LANs** (หน้า 8):
  | Characteristic | 802.11 Wireless LAN | 802.3 Wired Ethernet LAN |
  |---|---|---|
  | Physical Layer | radio frequency (RF) | physical cables |
  | Media Access | collision avoidance (CSMA/CA) | collision detection (CSMA/CD — อธิบายเพิ่ม) |
  | Availability | ใครก็ได้ที่มี wireless NIC อยู่ในระยะ AP | ต้องเสียบสายจริง |
  | Signal Interference | yes | minimal |
  | Regulation | แตกต่างตามแต่ละประเทศ | ตามมาตรฐาน IEEE |
  - (โน้ตในสไลด์) ผู้ดูแลกฎในไทยคือ กสทช.
- **802.11 Frame Structure** (หน้า 9–10): เฟรม Layer 2 ทุกแบบประกอบด้วย header, payload, FCS — 802.11 คล้าย Ethernet แต่มีฟิลด์มากกว่า
  - **Frame Control** – ระบุประเภทเฟรม; มี subfields: protocol version, frame type, address type, power management, security settings
  - **Duration** – บอกระยะเวลาที่เหลือที่ต้องใช้รับเฟรมถัดไป
  - **Address1** – ปกติเป็น MAC ของอุปกรณ์/AP ผู้รับ
  - **Address2** – ปกติเป็น MAC ของอุปกรณ์/AP ผู้ส่ง
  - **Address3** – บางครั้งเป็น MAC ปลายทาง เช่น default gateway ที่ AP ต่ออยู่
  - **Sequence Control** – ควบคุมลำดับและเฟรมที่ถูก fragment
  - **Address4** – ปกติไม่มี เพราะใช้เฉพาะ ad hoc mode
  - **Payload** – ข้อมูลที่ส่ง
  - **FCS** – ใช้ทำ Layer 2 error control
- **CSMA/CA** (หน้า 11–12): WLAN เป็น half-duplex, shared media — client ฟังขณะส่งไม่ได้ จึงตรวจ collision ไม่ได้ → ใช้ CSMA/CA (Listen → RTS → CTS → Transmit → Ack)
  1. ฟังช่องสัญญาณ (carrier) ว่าว่าง (idle) หรือไม่
  2. ส่ง **RTS (ready/request to send)** ไปยัง AP เพื่อขอสิทธิ์ใช้เครือข่าย
  3. รับ **CTS (clear to send)** จาก AP ที่อนุญาตให้ส่ง
  4. ถ้าไม่ได้รับ CTS จะรอเวลาแบบสุ่ม (random) แล้วเริ่มใหม่
  5. เมื่อได้ CTS จึงส่งข้อมูล
  6. ทุกการส่งต้องได้ acknowledgment; ถ้าไม่ได้ ACK ถือว่าเกิด collision แล้วเริ่มใหม่
- **Wireless Client and AP Association** (หน้า 13): 3 ขั้นตอน — **Discover** AP → **Authenticate** กับ AP → **Associate** กับ AP
- **พารามิเตอร์ที่ AP กับ client ต้องตรงกัน** (หน้า 14):
  - **SSID** – ชื่อที่ปรากฏในรายการเครือข่าย
  - **Password** – ใช้ authenticate กับ AP
  - **Network mode** – มาตรฐาน 802.11a/b/g/n/ac/ad
  - **Security mode** – WEP, WPA, WPA2 พร้อม encryption TKIP หรือ AES
  - **Channel settings** – ย่านความถี่ที่ใช้ส่งข้อมูล
  - (โน้ตในสไลด์) ปัญหาด้าน security คือ legacy — อุปกรณ์เก่ามักเลือกโหมดที่เก่า/อ่อน
- **Passive vs Active Discovery** (หน้า 15): client เชื่อม AP ด้วยกระบวนการ scanning (probing)
  - **Passive mode** – AP ประกาศบริการเองโดยส่ง **beacon frames** แบบ broadcast เป็นระยะ (มี SSID, supported standards, security settings)
  - **Active mode** – client ต้องรู้ชื่อ SSID และส่ง **probe request** แบบ broadcast ในหลายช่อง; AP ที่มี SSID นั้นตอบด้วย **probe response**
  - (โน้ตในสไลด์) ปกติใช้ passive — สะดวกแต่สวนทางกับความปลอดภัย, อาจโดน spoofing (เช่นเอา AP สัญญาณแรงชื่อเหมือนมาวางใกล้ ๆ); active — access control ง่าย ปลอดภัยกว่า แต่ยุ่งยาก
- **Wireless Devices – AP, LWAP, WLC** (หน้า 16):
  - home/small business wireless router รวมหน้าที่ router + switch + AP ในเครื่องเดียว
  - ฟังก์ชัน control/management ของ AP ทั้งหมดรวมศูนย์ไว้ที่ **Wireless LAN Controller (WLC)** ได้
  - เมื่อใช้ WLC, AP ไม่ทำงานอิสระ (autonomous) แต่เป็น **lightweight AP (LWAP)** ซึ่งแค่ forward ข้อมูลระหว่าง WLAN กับ WLC
  - ประโยชน์หลัก: configure และ monitor AP จำนวนมากได้ง่าย

#### 5.2 WLAN Threats (หน้า 17–22)
- **Video – WLAN Threats** (หน้า 18): Interception of Data, Wireless Intruders, DoS Attacks, Rogue APs
- **Wireless Security Overview** (หน้า 19): ผู้โจมตีที่มี wireless NIC + ความรู้ cracking ไม่จำเป็นต้องเข้ามาในสถานที่จริง ภัยหลัก:
  - **Interception of data** – ควรเข้ารหัสข้อมูลเพื่อป้องกัน eavesdropper
  - **Wireless intruders** – กันผู้ไม่ได้รับอนุญาตด้วยการ authentication ที่มีประสิทธิภาพ
  - **DoS attacks** – บริการ WLAN ถูกทำให้ใช้ไม่ได้ ทั้งโดยบังเอิญหรือเจตนา
  - **Rogue APs** – AP ที่ติดตั้งโดยไม่ได้รับอนุญาต ตรวจจับได้ด้วย management software
- **DoS Attacks** (หน้า 20) เกิดจาก:
  - อุปกรณ์ตั้งค่าผิด (improperly configured devices)
  - ผู้ไม่หวังดีจงใจรบกวนสัญญาณ จนไม่มีอุปกรณ์ที่ถูกต้องเข้าถึง medium ได้
  - การรบกวนโดยบังเอิญ (accidental interference) จาก microwave ovens, cordless phones, baby monitors — **ย่าน 2.4 GHz ถูกรบกวนง่ายกว่า 5 GHz**
  - การลดความเสี่ยง: harden อุปกรณ์ทั้งหมด, เก็บรหัสผ่านให้ปลอดภัย, ทำ backup, เปลี่ยน configuration นอกเวลางาน (off-hours)
  - (โน้ตในสไลด์) hardening = การทำให้ระบบแข็งแรง การ config ที่ดีถือเป็น hardening
- **Rogue Access Points** (หน้า 21): AP/wireless router ที่ต่อเข้าเครือข่ายองค์กรโดยไม่ได้รับอนุญาตและขัด policy
  - ใครที่เข้าถึงสถานที่ได้ก็ติดตั้ง router ราคาถูกได้
  - ใช้ดักจับ MAC address, ดักจับ packet, เข้าถึงทรัพยากร หรือทำ MITM
  - **personal network hotspot** ก็ใช้เป็น rogue AP ได้
  - ป้องกัน: ตั้ง **rogue AP policies บน WLC** และใช้ monitoring software เฝ้าดู radio spectrum
- **Man-in-the-Middle Attack** (หน้า 22):
  - แฮกเกอร์อยู่ระหว่าง 2 ฝ่ายเพื่ออ่าน/แก้ไขข้อมูล
  - **"Evil twin AP"**: ตั้ง rogue AP ที่มี **SSID เดียวกับ AP จริง** → client ที่อยู่ใกล้เห็นสัญญาณแรงกว่าจึงเชื่อมกับ rogue AP → rogue AP ดักข้อมูลแล้ว forward ไป AP จริง และดักข้อมูลขากลับก่อนส่งให้ผู้ใช้

#### 5.3 Secure WLANs (หน้า 23–32)
- **Video – Secure WLANs** (หน้า 24): SSID Cloaking, MAC Address Filtering, Authentication and Encryption Systems (Open Authentication และ Shared Key Authentication)
- **SSID Cloaking** (หน้า 25): ปิดการส่ง SSID beacon frame; client ต้องใส่ SSID เองเพื่อเชื่อมต่อ
- **MAC Address Filtering** (หน้า 26): admin อนุญาต/ปฏิเสธ client ตาม MAC address ด้วยมือ — ตัวอย่างในรูป router อนุญาต 2 MAC address อุปกรณ์อื่นเข้า WLAN 2.4GHz ไม่ได้
- **802.11 Original Authentication Methods** (หน้า 27):
  - SSID ค้นพบได้ง่ายแม้ AP ไม่ broadcast และ **MAC address ปลอมแปลง (spoof) ได้** → วิธีที่ดีที่สุดคือใช้ระบบ authentication + encryption
  - **Open system authentication** – client ใดก็เชื่อมได้ ใช้เมื่อไม่สนใจความปลอดภัย
  - **Shared key authentication** – มีกลไก WEP, WPA, WPA2, WPA3 เพื่อ authenticate และเข้ารหัส
  - (โน้ตในสไลด์) shared key = ใช้รหัสผ่าน/คีย์ลับเดียวกันที่แชร์ล่วงหน้าระหว่าง AP และ client ทุกเครื่อง; โหมด Enterprise ใช้เซิร์ฟเวอร์กลางเช่น RADIUS ยืนยันตัวตนรายบุคคล
- **Shared Key Authentication Methods** (หน้า 28) — ให้ใช้ WPA2 จนกว่าอุปกรณ์ WPA3 จะแพร่หลาย:
  | Method | รายละเอียด |
  |---|---|
  | **WEP** (Wired Equivalent Privacy) | สเปกเดิมของ 802.11 ใช้ **RC4** กับ **static key** — key ไม่เปลี่ยนระหว่างส่ง packet จึงแฮกง่าย **ไม่ควรใช้อีก** |
  | **WPA** (Wi-Fi Protected Access) | มาตรฐาน Wi-Fi Alliance ที่ใช้ WEP แต่เข้ารหัสด้วย **TKIP** ซึ่ง **เปลี่ยน key ทุก packet** แฮกยากขึ้นมาก |
  | **WPA2** | มาตรฐานอุตสาหกรรมปัจจุบัน ใช้ **AES** (ถือว่าแข็งแรงที่สุด) |
  | **WPA3** | รุ่นถัดไป ใช้วิธีความปลอดภัยล่าสุด, ไม่อนุญาต legacy protocols, **บังคับใช้ Protected Management Frames (PMF)**; อุปกรณ์ยังมีไม่แพร่หลาย |
  - (โน้ตในสไลด์) WPA/WPA2-PSK ใช้ Pre-Shared Key สร้างคีย์เข้ารหัสแบบไดนามิก (TKIP/AES) ต่อ frame
- **Authenticating a Home User** (หน้า 29): home router มี 2 ตัวเลือกคือ WPA และ WPA2 (แข็งแรงกว่า) โดย WPA2 มี 2 แบบ:
  - **Personal** – บ้าน/สำนักงานเล็ก ใช้ **pre-shared key (PSK)** / pre-shared password
  - **Enterprise** – องค์กร ต้องมี **RADIUS** server; อุปกรณ์ต้องผ่าน RADIUS แล้วผู้ใช้ authenticate ด้วยมาตรฐาน **802.1X EAP**
- **Encryption Methods** (หน้า 30):
  - **TKIP** – ใช้ใน WPA, รองรับอุปกรณ์ legacy โดยแก้ข้อบกพร่องของ WEP
  - **AES** – ใช้ใน WPA2, เป็นวิธีที่แนะนำ; ใช้ **CCMP** (Counter Cipher Mode with Block Chaining Message Authentication Code Protocol) ให้ปลายทางรู้ได้ว่าบิตถูกแก้ไขหรือไม่
- **Authentication in the Enterprise** (หน้า 31): Enterprise mode ต้องมี **AAA RADIUS server**
  - RADIUS Server IP address
  - **UDP 1812 = RADIUS Authentication, UDP 1813 = RADIUS Accounting** (หรือใช้ **UDP 1645 และ 1646** ได้)
  - Shared key – ใช้ authenticate AP กับ RADIUS server
- **WPA3** (หน้า 32): WPA2 ไม่ถือว่าปลอดภัยแล้ว; WPA3 คือวิธีที่แนะนำ มี 4 features: **WPA3-Personal, WPA3-Enterprise, Open Networks, IoT Onboarding**
  - (โน้ตในสไลด์) router/AP รุ่นใหม่ส่วนใหญ่รองรับ WPA3 แล้ว มักมีโหมดผสม WPA2/WPA3-Personal (Transition Mode)

#### 5.4 Summary (หน้า 33–34)
- 802.11 frame คล้าย Ethernet แต่มีฟิลด์มากกว่า; WLAN ใช้ CSMA/CA; AP ตั้งค่าแบบ autonomous หรือผ่าน WLC
- ภัย: data interception, wireless intruders, DoS, rogue APs; MITM คืออยู่ระหว่าง 2 ฝ่าย
- Shared key 4 แบบ: WEP, WPA, WPA2, WPA3; home router มี WPA และ WPA2 (stronger)

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| WLAN / 802.11 | เครือข่าย LAN ไร้สายตามมาตรฐาน IEEE 802.11 | Wireless LAN standard using RF |
| Infrastructure mode | client เชื่อมผ่าน AP/wireless router เข้าระบบสาย | AP connects clients to wired distribution system |
| Ad hoc mode | อุปกรณ์คุยกันตรงแบบ P2P ไม่มี AP | Peer-to-peer without AP |
| Tethering | ใช้มือถือเป็น personal hotspot | Phone with cellular data as hotspot |
| BSS / BSSID | กลุ่ม AP + clients หนึ่งชุด / ตัวระบุ (MAC ของ AP) | Basic Service Set / its identifier |
| ESS | การเชื่อมหลาย BSS ผ่าน distribution system | Extended Service Set |
| SSID | ชื่อเครือข่ายไร้สาย | Network name shown to clients |
| Frame Control | ฟิลด์บอกประเภทเฟรมและ security settings | Identifies frame type & subfields |
| FCS | ฟิลด์ตรวจ error ระดับ Layer 2 | Frame Check Sequence |
| CSMA/CA | วิธีหลีกเลี่ยงการชน ใช้ RTS/CTS/ACK | Carrier Sense Multiple Access / Collision Avoidance |
| RTS / CTS | ขออนุญาตส่ง / AP อนุญาตให้ส่ง | Request(ready) to Send / Clear to Send |
| Half-duplex | ส่งและรับพร้อมกันไม่ได้ | One direction at a time |
| Beacon frame | เฟรมที่ AP ประกาศตัวเป็นระยะ (passive) | Periodic AP advertisement |
| Probe request / response | client ถามหา SSID / AP ตอบ (active) | Active discovery frames |
| WLC | ตัวควบคุม AP แบบรวมศูนย์ | Wireless LAN Controller |
| LWAP | AP ที่แค่ forward ข้อมูลไป WLC | Lightweight AP |
| Rogue AP | AP เถื่อนที่ต่อโดยไม่ได้รับอนุญาต | Unauthorized AP on corporate network |
| Evil twin AP | rogue AP ที่ใช้ SSID เดียวกับของจริง | Rogue AP mimicking legitimate SSID |
| MITM | ผู้โจมตีแทรกกลางเพื่ออ่าน/แก้ข้อมูล | Man-in-the-Middle |
| Hardening | ทำให้อุปกรณ์/ระบบแข็งแรงปลอดภัย | Securing device configuration |
| SSID cloaking | ปิดการ broadcast SSID | Disable SSID beacon |
| MAC address filtering | อนุญาต/ห้ามตาม MAC | Permit/deny by MAC address |
| Open system authentication | ใครก็เชื่อมได้ | No-security authentication |
| Shared key authentication | ใช้คีย์ร่วม (WEP/WPA/WPA2/WPA3) | Authentication with shared key |
| WEP | วิธีเก่า RC4 + static key ไม่ปลอดภัย | Wired Equivalent Privacy |
| WPA / TKIP | ใช้ TKIP เปลี่ยน key ทุก packet | Wi-Fi Protected Access / Temporal Key Integrity Protocol |
| WPA2 / AES | มาตรฐานปัจจุบัน ใช้ AES | Uses Advanced Encryption Standard |
| CCMP | โปรโตคอลใน AES ตรวจว่าบิตถูกแก้ไข | Counter Cipher Mode w/ Block Chaining MAC Protocol |
| WPA3 / PMF | รุ่นใหม่ บังคับ Protected Management Frames | Next-gen Wi-Fi security |
| PSK (Personal) | รหัสผ่านที่แชร์ล่วงหน้า สำหรับบ้าน | Pre-shared key |
| Enterprise mode | ใช้ RADIUS + 802.1X/EAP | Server-based WLAN authentication |
| RADIUS | เซิร์ฟเวอร์ AAA (UDP 1812/1813 หรือ 1645/1646) | Remote Authentication Dial-In User Service |
| 802.1X / EAP | มาตรฐาน/โปรโตคอลยืนยันตัวตนผู้ใช้ | Port-based auth / Extensible Authentication Protocol |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Management software / monitoring software | ตรวจจับ rogue AP, เฝ้าดู radio spectrum (หน้า 19, 21) | ไม่ระบุชื่อผลิตภัณฑ์/คำสั่ง |
| WLC (rogue AP policies) | ตั้ง policy ป้องกัน rogue AP (หน้า 21) | ไม่มีคำสั่ง |
| RADIUS server | AAA สำหรับ Enterprise mode (หน้า 29, 31) | UDP 1812/1813 (หรือ 1645/1646) |

ไม่มีคำสั่ง CLI ในไฟล์นี้

### จุดที่น่าจะออกสอบ
- ความต่าง Wireless (802.11) vs Wired (802.3): RF vs cable, **collision avoidance vs collision detection** (หน้า 8)
- ขั้นตอน CSMA/CA (Listen → RTS → CTS → Transmit → ACK) และเหตุผลที่ต้องใช้ (half-duplex ฟังขณะส่งไม่ได้) (หน้า 11–12)
- หน้าที่ฟิลด์ 802.11 frame โดยเฉพาะ Address1–4 (Address4 ใช้เฉพาะ ad hoc) และ FCS (หน้า 10)
- 3 ขั้น association: Discover → Authenticate → Associate; พารามิเตอร์ 5 ตัว (หน้า 13–14)
- Passive (beacon) vs Active (probe request/response) (หน้า 15)
- WLC กับ LWAP (หน้า 16)
- ภัย 4 ประเภท + DoS 3 สาเหตุ (2.4 GHz รบกวนง่ายกว่า 5 GHz) (หน้า 19–20)
- Rogue AP และ Evil twin (SSID เดียวกัน, สัญญาณแรงกว่า) (หน้า 21–22)
- SSID cloaking / MAC filtering ไม่พอ เพราะ SSID หาเจอได้และ MAC ปลอมได้ (หน้า 27)
- ตาราง WEP (RC4, static key) / WPA (TKIP, เปลี่ยน key ทุก packet) / WPA2 (AES) / WPA3 (PMF) (หน้า 28)
- Personal (PSK) vs Enterprise (RADIUS + 802.1X EAP); TKIP vs AES/CCMP (หน้า 29–30)
- **พอร์ต RADIUS: UDP 1812 (auth), 1813 (accounting), หรือ 1645/1646** (หน้า 31)
- WPA3 4 features (หน้า 32)

---

## 2. Cybersecurity Essentials 3.0-Module06 — Module 6: Network Security Infrastructure

### ภาพรวม
โมดูลนี้อธิบายอุปกรณ์และบริการที่ใช้เสริมความปลอดภัยเครือข่าย ส่วนแรก (Security Devices) ครอบคลุม firewall (คุณสมบัติ ข้อดี ข้อจำกัด สถาปัตยกรรม ประเภท), IDS/IPS (ข้อดีข้อเสีย, HIPS vs network-based, เครื่องมือ open source) และ appliance เฉพาะทางของ Cisco ส่วนที่สอง (Security Services) ครอบคลุม ACL, SNMP, NetFlow, Port Mirroring, Syslog, NTP, AAA (TACACS+ vs RADIUS) และ VPN วัตถุประสงค์: "Explain how devices and services are used to enhance network security" (หน้า 2)

### เนื้อหาละเอียด

#### 6.0 หัวข้อของโมดูล (หน้า 2)
| Topic | Objective |
|---|---|
| Security Devices | Explain how specialized devices are used to enhance network security |
| Security Services | Explain how network services enhance network security |

#### 6.1 Security Devices (หน้า 3–21)
- **Video – Security Devices** (หน้า 4):
  - Workgroup switches ให้ port security, **dynamic ARP inspection (DAI)**, **DHCP Snooping**
  - Multilayer switches ให้ firewall Layer 3 และ Layer 4
  - Wireless AP ให้ WPA2 authentication
  - Web, Email, SSL proxy firewalls ตรวจ traffic
  - IDS ตรวจจับการโจมตี
  - **ASA** ให้ Layer 7 firewall และ inline IPS
  - **Cisco Talos** ให้ global threat intelligence
- **Firewalls** (หน้า 5): ระบบ (หรือกลุ่มระบบ) ที่บังคับใช้ access control policy ระหว่างเครือข่าย
  - คุณสมบัติทั่วไป: ทนต่อการโจมตี; เป็น**จุดผ่านเพียงจุดเดียว**ระหว่างเครือข่ายภายในกับภายนอก (traffic ทั้งหมดผ่าน firewall); บังคับใช้ access control policy
  - ประโยชน์: ป้องกันการเปิดเผย host/resource/application ต่อผู้ใช้ที่ไม่น่าเชื่อถือ; sanitize protocol flow ป้องกันการใช้ช่องโหว่ protocol; บล็อกข้อมูลอันตรายจาก server/client; ลดความซับซ้อนการจัดการโดยรวม access control ไว้ที่ firewall ไม่กี่ตัว
- **Firewall Limitations** (หน้า 6):
  - ตั้งค่าผิดอาจกลายเป็น **single point of failure**
  - ข้อมูลจากหลาย application ผ่าน firewall อย่างปลอดภัยไม่ได้
  - ผู้ใช้อาจหาทางเลี่ยง firewall เพื่อเข้าถึงสิ่งที่ถูกบล็อก → เปิดช่องให้ถูกโจมตี
  - ประสิทธิภาพเครือข่ายอาจช้าลง
  - traffic ไม่ได้รับอนุญาตอาจถูก tunnel/ซ่อนเป็น traffic ปกติผ่าน firewall
- **Common Security Architectures** (หน้า 7–9) — firewall design คือการอนุญาต/ปฏิเสธ traffic ตาม source, destination, ประเภท traffic:
  - **Private and Public** (หน้า 7): public (outside) = untrusted, private (inside) = trusted; firewall 2 interface
    - traffic จาก private ไป public ได้รับอนุญาตและถูก inspect; traffic ขากลับที่สัมพันธ์กันได้รับอนุญาต
    - traffic ที่เริ่มจาก public เข้า private โดยทั่วไปถูกบล็อก
  - **DMZ (Demilitarized Zone)** (หน้า 8): 1 inside interface (private), 1 outside interface (public), 1 DMZ interface — กฎ private↔public เหมือนข้างบน (อธิบายเพิ่ม: DMZ มักใช้วาง server ที่ให้บริการภายนอก)
  - **Zone-Based Policy Firewalls (ZPFs)** (หน้า 9): zone = กลุ่ม interface ที่หน้าที่คล้ายกัน ใช้ระบุว่าจะใช้ Cisco IOS firewall rule ที่ไหน
    - LAN1 กับ LAN2 policy คล้ายกัน รวมเป็น zone เดียวได้
    - traffic ระหว่าง interface ใน zone เดียวกัน **ผ่านได้อิสระ ไม่มี policy**
    - traffic **zone-to-zone ถูกบล็อกทั้งหมด** ต้องตั้ง policy เพื่ออนุญาต/inspect
    - ข้อยกเว้นเดียวของ default deny any คือ **router self-zone**
- **Firewall Types** (หน้า 10–11):
  | Type | คุณสมบัติ | OSI Layer |
  |---|---|---|
  | **Packet Filtering (Stateless)** | มักเป็นส่วนหนึ่งของ router firewall, permit/deny ตามข้อมูล L3/L4 (source/dest IP, protocol, source/dest port, SYN/start packet receipt — ตามภาพหน้า 11) | L3–L4 |
  | **Stateful** | stateful packet filtering โดยใช้ข้อมูล connection ใน **state table** | L3–L5 |
  | **Application Gateway (proxy firewall)** | กรองข้อมูล, ควบคุมส่วนใหญ่ทำใน software | L3, L4, L5, L7 |
  | **Next-Generation Firewall (NGFW)** | เหนือกว่า stateful: integrated intrusion prevention, application awareness and control, upgrade path รับ information feeds ในอนาคต, เทคนิครับมือภัยใหม่ | — |
- **วิธีอื่นในการทำ firewall** (หน้า 12):
  - **Host-based (server and personal) firewall** – PC/server ที่รัน firewall software
  - **Transparent firewall** – กรอง IP traffic ระหว่างคู่ bridged interfaces
  - **Hybrid firewall** – ผสมหลายประเภท
- **IDS/IPS – ลักษณะร่วม** (หน้า 13):
  - ติดตั้งเป็น **sensor** ได้หลายรูปแบบ: router ที่มี Cisco IOS IPS software; อุปกรณ์เฉพาะสำหรับ IDS/IPS; network module ใน ASA, switch, หรือ router
  - ใช้ **signatures** (ชุดกฎ) ตรวจรูปแบบการใช้งานผิด
  - ตรวจได้ทั้ง **atomic patterns (single-packet)** และ **composite patterns (multi-packet)**
- **IDS – Passive Mode** (หน้า 14): ภาพ: switch ส่งสำเนา traffic ผ่าน **Port Mirroring / SPAN Port / Network Tap** ไปยัง network-based IDS (ไม่ได้อยู่ในเส้นทางหลัก)
  - (โน้ตในสไลด์) ต่อแบบ passive ไม่ได้ขวาง ทำได้แค่แจ้งเตือน; IPS กับ IDS วางหลัง firewall
- **IPS – Inline Mode** (หน้า 15): IPS อยู่ในเส้นทาง traffic ระหว่าง switch กับ firewall; การโจมตีถูก **Blocked (Shunned)**
- **Advantages/Disadvantages** (หน้า 16):
  | Solution | Advantages | Disadvantages |
  |---|---|---|
  | **IDS** | ไม่กระทบเครือข่าย (latency, jitter); sensor ล้มเหลวก็ไม่กระทบ; sensor overload ก็ไม่กระทบ | response action **หยุด trigger packets ไม่ได้**; ต้อง tuning ให้ถูก; เสี่ยงต่อ evasion techniques มากกว่า |
  | **IPS** | **หยุด trigger packets ได้**; ใช้ stream normalization techniques ได้ | ปัญหา sensor อาจกระทบ traffic; sensor overload กระทบเครือข่าย; มีผลต่อเครือข่ายบ้าง (latency, jitter) |
  - ข้อพิจารณา: ใช้ทั้งคู่เสริมกันได้; เลือกตาม security goals ใน network security policy
- **Types of IPS – HIPS** (หน้า 17): software บน host ตรวจกิจกรรมน่าสงสัย, ป้องกัน host รันคำสั่งที่ผิดพฤติกรรมปกติ, ตรวจ traffic เพื่อกันไม่ให้ host ร่วม DoS หรือ FTP session ผิดกฎหมาย
  | HIPS Advantages | HIPS Disadvantages |
  |---|---|
  | ป้องกันเฉพาะ OS ของ host | ขึ้นกับ OS (OS dependent) |
  | ป้องกันระดับ OS และ application | ต้องติดตั้งทุก host |
  | ป้องกัน host **หลังจากข้อความถูกถอดรหัสแล้ว** | |
- **Open Source NIDS/IPS** (หน้า 18):
  1. **Snort** – NIDS/NIPS (Hybrid), open-source IDS/IPS ที่ใช้มากที่สุด, ใช้ **signature-based detection**
  2. **Suricata** – NIDS/NIPS (Hybrid), ประสิทธิภาพสูง รองรับ **multi-threading** ประมวลผล traffic ปริมาณมากได้เร็วกว่า Snort
  3. **Zeek (เดิมชื่อ Bro)** – NIDS/Network Analysis Framework
  4. **Security Onion** – Linux distribution รวม Snort, Suricata, Zeek และเครื่องมือวิเคราะห์ (Kibana, Elasticsearch)
  5. **OSSEC** – HIDS/SIEM เน้นตรวจ log file, **File Integrity Monitoring (FIM)** และ rootkit detection บน host
- **Network-based IPS** (หน้า 19): ใช้อุปกรณ์ dedicated หรือ non-dedicated; เป็นส่วนสำคัญของ intrusion prevention; HIDS/HIPS ต้องใช้ร่วมกับ network-based IPS เพื่อสถาปัตยกรรมที่แข็งแรง; sensor ตรวจแบบ real-time และตอบสนองได้
- **Sample IPS Sensor Deployment** (หน้า 20): ภาพแสดง sensor ใน corporate network, ระหว่าง router กับ firewall (มี management server) และหน้า web/DNS server
- **Specialized Security Appliances** (หน้า 21):
  | Appliance | รายละเอียด |
  |---|---|
  | **Cisco AMP** (Advanced Malware Protection) | ระบบวิเคราะห์/ป้องกัน malware ระดับองค์กร ก่อน ระหว่าง และหลังการโจมตี; ใช้ intelligence จาก Cisco Talos |
  | **Cisco WSA** (Web Security Appliance) | secure web gateway; บล็อกเว็บเสี่ยงอัตโนมัติ, ทดสอบเว็บที่ไม่รู้จักก่อนให้เข้า; malware protection, application visibility/control, acceptable use policy, reporting, secure mobility |
  | **Cisco ESA** (Email Security Appliance) | ปกป้องระบบ email; อัปเดต real-time จาก Talos; spam blocking, AMP, outbound message control |

#### 6.2 Security Services (หน้า 22–41)
- **Video – Security Services** (หน้า 23): IDS, SPAN, Syslog, AAA, NetFlow, SNMP
- **Traffic Control with ACLs** (หน้า 24): ACL = ชุดคำสั่งที่ตัดสินว่าอุปกรณ์จะ forward หรือ drop packet ตามข้อมูลใน header
  - จำกัด traffic เพื่อเพิ่ม performance; ควบคุม traffic flow; ให้ความปลอดภัยขั้นพื้นฐาน; กรองตามประเภท traffic; คัดกรอง host ให้ permit/deny บริการ
  - ใช้เลือก traffic เพื่อวิเคราะห์/forward/process ได้ด้วย
- **ACL Important Features** (หน้า 25–26):
  - **Standard ACL** – permit/deny ตาม **source IPv4 address เท่านั้น** (ไม่ดู destination และ port)
  - **Extended ACL** – กรองตาม protocol type, source IPv4, destination IPv4, source TCP/UDP port, destination TCP/UDP port, ข้อมูล protocol เสริม
  - สร้างได้ทั้งแบบ **number** หรือ **name**
  - **ACL logging** สร้าง log เมื่อ traffic ตรงเงื่อนไข permit/deny
  - อนุญาตเฉพาะ TCP ที่มี **ACK หรือ RST bit** → อนุญาตเฉพาะ session ที่ established แล้ว ใช้ปฏิเสธ TCP จากภายนอกที่พยายามเริ่ม session ใหม่
- **SNMP** (หน้า 27–28): ให้ admin จัดการ server, workstation, router, switch, security appliance บน IP network; monitor performance, แก้ปัญหา, วางแผนขยาย
  - องค์ประกอบ: **SNMP manager** (รัน management software, เป็นส่วนของ **NMS**) และ **SNMP agents** (node ที่ถูก monitor)
  - **MIB** = ฐานข้อมูลบน agent เก็บข้อมูล/สถิติอุปกรณ์ (ภาพหน้า 28: OID เช่น CPU, RAM, OS, buffers, IPs, interfaces, route table, MAC table, ARP table)
  - **get** = manager ดึงข้อมูล; **set** = เปลี่ยน config บน agent; **traps** = agent ส่งข้อมูลถึง manager เอง
  - ภาพหน้า 28: ไม่มี centralized monitoring → admin ต้องเข้า CLI ทีละเครื่อง; มี NMS → เก็บ metrics, ติดตามสถานะ, แจ้ง admin ก่อนผู้ใช้ได้รับผลกระทบ
- **NetFlow** (หน้า 29): เทคโนโลยี Cisco IOS ให้สถิติ packet ที่ไหลผ่าน router/multilayer switch; ใช้ทำ network & security monitoring, network planning, traffic analysis (หา bottleneck), IP accounting เพื่อ billing
  - แยก flow ด้วย **7 fields**: source IP, destination IP, source port, destination port, Layer 3 protocol type, **ToS marking**, input logical interface
- **Port Mirroring** (หน้า 30): switch แยก traffic ทำให้ sniffer/IDS เห็น traffic ไม่ครบ → port mirroring ทำสำเนา traffic ส่งออก port ที่ต่อ network monitor; traffic เดิมยัง forward ตามปกติ
- **Syslog Servers** (หน้า 31): วิธีที่นิยมที่สุดในการเข้าถึง system messages; 3 หน้าที่หลัก: รวบรวม logging เพื่อ monitoring/troubleshooting; เลือกประเภท log ที่จะเก็บ; กำหนดปลายทางของ syslog messages — **syslog server ฟังที่ UDP 514**
- **NTP** (หน้า 32–35):
  - ซิงก์เวลาของทุกอุปกรณ์ ถ้าเวลาไม่ตรงจะไม่รู้ลำดับเหตุการณ์
  - router ซิงก์เวลากับ NTP server; client ที่ได้เวลาจากแหล่งเดียวมีเวลาสอดคล้องกันมากกว่า
  - syslog messages มักประทับเวลาด้วย NTP; **NTP ใช้ UDP 123**; timestamp จำเป็นต่อการตรวจจับ exploit
  - ผู้โจมตีอาจโจมตี NTP เพื่อทำให้เวลาที่ใช้ correlate log ผิดพลาด และใช้ NTP เป็นเครื่องมือทำ **DDoS**
  - ลำดับชั้น **stratum**:
    - **Stratum 0** – authoritative time sources (นาฬิกาแม่นยำสูง เช่น GPS/atomic clock ในภาพ) ถือว่าแม่นยำ ไม่มีดีเลย์
    - **Stratum 1** – ต่อตรงกับ stratum 0 เป็น primary network time standard (ภาพ: แม่นยำ 1–10 microseconds)
    - **Stratum 2 และต่ำกว่า** – ต่อกับ stratum 1 ผ่านเครือข่าย ซิงก์ด้วย NTP packets และเป็น server ให้ stratum 3 ได้ (ภาพ: stratum 2 แม่นยำ 1–10 ms, stratum 3 แม่นยำ 10–100 ms)
    - Operation modes (ภาพหน้า 35): Server-Client, Symmetric Peer, Broadcast/Multicast
- **AAA Servers** (หน้า 36):
  | AAA | คำอธิบาย |
  |---|---|
  | **Authentication** | พิสูจน์ว่าเป็นใคร ด้วย username/password, challenge-response, token cards ฯลฯ; ควบคุมการเข้าถึงแบบรวมศูนย์ |
  | **Authorization** | หลัง authenticate แล้ว กำหนดว่าเข้าถึง resource ใดและทำอะไรได้ |
  | **Accounting** | บันทึกว่าผู้ใช้ทำอะไร เข้าถึงอะไร นานเท่าไร เปลี่ยนอะไร; ติดตามการใช้ทรัพยากร |
- **TACACS+ vs RADIUS** (หน้า 37):
  | Functionality | TACACS+ | RADIUS |
  |---|---|---|
  | Functionality | **แยก AAA** ตามสถาปัตยกรรม → modular | **รวม authentication + authorization**, แยก accounting → ยืดหยุ่นน้อยกว่า |
  | Standard | ส่วนใหญ่ Cisco supported | Open/RFC standard |
  | Transport | **TCP** | **UDP** |
  | Protocol CHAP | challenge-response แบบ **bidirectional** | challenge-response แบบ **unidirectional** (server → client) |
  | Confidentiality | **เข้ารหัสทั้ง packet** | **เข้ารหัสเฉพาะ password** |
  | Customization | authorize router commands ราย user/group ได้ | ไม่มีตัวเลือก authorize router commands ราย user/group |
  | Accounting | Limited | Extensive |
- **Cloud RADIUS** (หน้า 38, ภาพ): Clients → Access servers (Wireless AP, VPN server, Dial-in server, 802.1X switch) → Cloud RADIUS → IdPs (Okta, Azure, Google Workspace, Active Directory)
- **VPN** (หน้า 39):
  - เครือข่ายส่วนตัวที่สร้างบนเครือข่ายสาธารณะ (ส่วนใหญ่คือ internet) เชื่อม 2 endpoint เป็น logical connection ที่ **Layer 2 หรือ Layer 3**
  - "private" เพราะ traffic ถูกเข้ารหัส
  - ตัวอย่าง Layer 3 VPN: **GRE, MPLS, IPsec**; GRE และ IPsec = point-to-point; MPLS = any-to-any หลาย site
  - topology: **site-to-site** และ **remote-access**
- **ภาพ VPN** (หน้า 40): No VPN vs devices connected with VPN; **Split tunnel VPN** (เฉพาะทรัพยากรสำนักงานผ่าน VPN, web browsing ออก internet ตรง) vs **Full tunnel** (ทั้งทรัพยากรสำนักงานและ web browsing ผ่าน VPN)
- **VPN Architecture Types** (หน้า 41):
  - **Remote Access VPN (Client-to-Site)** – ผู้ใช้รายบุคคลเชื่อมจากบ้าน/คาเฟ่/ขณะเดินทาง; เปิด VPN client app → authenticate → encrypted tunnel; protocol: **IPsec, SSL/TLS** (SSL VPN ใช้ง่ายผ่าน browser, IPsec ใช้เข้าถึงเครือข่ายเต็มรูปแบบ)
  - **Site-to-Site VPN (Network-to-Network)** – tunnel ระหว่าง 2 เครือข่าย; แต่ละ site มี VPN gateway (firewall, router, VPN concentrator); authenticate กันด้วย **pre-shared keys หรือ certificates**; IPsec tunnel

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Firewall | ระบบบังคับ access control policy ระหว่างเครือข่าย | Enforces access control policy between networks |
| Single point of failure | จุดเดียวที่ล้มแล้วระบบล่มทั้งหมด | Failure point that disables network |
| DMZ | โซนกลางแยกจาก inside/outside | Demilitarized Zone |
| ZPF | firewall แบบใช้ zone, zone-to-zone default deny | Zone-Based Policy Firewall |
| Self-zone | zone ของ router เอง ข้อยกเว้นของ default deny | Router self-zone |
| Packet filtering (stateless) | กรองตาม L3/L4 ไม่จำสถานะ | Stateless L3/L4 filtering |
| Stateful firewall | ใช้ state table ติดตาม connection (L3–5) | Tracks connection state |
| Application gateway (proxy) | กรองถึง L7 ทำใน software | Proxy firewall L3,4,5,7 |
| NGFW | firewall รุ่นใหม่ มี IPS + application awareness | Next-Generation Firewall |
| Transparent firewall | กรองระหว่าง bridged interfaces | Filters between bridged interfaces |
| IDS | ตรวจจับการบุกรุก (passive) | Intrusion Detection System |
| IPS | ป้องกันการบุกรุก (inline) | Intrusion Prevention System |
| Signature | ชุดกฎที่ใช้ตรวจกิจกรรมอันตราย | Rules to detect malicious activity |
| Atomic / Composite pattern | รูปแบบ packet เดียว / หลาย packet | Single-packet / multi-packet pattern |
| Trigger packet | packet ที่ทำให้เกิด alert | Packet that triggers detection |
| HIPS | IPS บน host | Host-based IPS |
| FIM | ตรวจความถูกต้องของไฟล์ | File Integrity Monitoring |
| DAI / DHCP Snooping | ฟีเจอร์ switch ป้องกันการปลอม ARP/DHCP (อธิบายเพิ่ม) | Switch security features |
| ASA | อุปกรณ์ Cisco ที่ให้ L7 firewall + inline IPS | Adaptive Security Appliance |
| Cisco Talos | ทีม threat intelligence ของ Cisco | Global threat intelligence |
| AMP / WSA / ESA | appliance ป้องกัน malware / web / email | Cisco specialized appliances |
| ACL (Standard/Extended) | รายการกฎ permit/deny; standard ดูแค่ source IP | Access Control List |
| SNMP | โปรโตคอลจัดการอุปกรณ์เครือข่าย | Simple Network Management Protocol |
| NMS / Manager / Agent | ระบบจัดการ / ตัวจัดการ / node ที่ถูกจัดการ | SNMP components |
| MIB | ฐานข้อมูลบน agent | Management Information Base |
| get / set / trap | ดึงข้อมูล / เปลี่ยน config / agent แจ้งเอง | SNMP actions |
| NetFlow | สถิติ flow ของ packet (7 fields) | Cisco flow statistics |
| Port mirroring / SPAN | สำเนา traffic ไปยัง port monitor | Switched Port Analyzer |
| Network tap | อุปกรณ์ดักสำเนา traffic (ภาพหน้า 14) | Passive traffic copy device |
| Syslog | โปรโตคอลส่ง system messages (UDP 514) | System logging protocol |
| NTP / Stratum | ซิงก์เวลา (UDP 123) / ระดับชั้นแหล่งเวลา | Network Time Protocol / hierarchy level |
| AAA | Authentication, Authorization, Accounting | Security framework |
| TACACS+ | โปรโตคอล AAA ของ Cisco, TCP, เข้ารหัสทั้ง packet | Terminal Access Controller Access-Control System Plus |
| RADIUS | โปรโตคอล AAA มาตรฐานเปิด, UDP, เข้ารหัสเฉพาะ password | Remote Authentication Dial-In User Service |
| CHAP | challenge-response authentication | Challenge Handshake Authentication Protocol |
| IdP | ผู้ให้บริการยืนยันตัวตน (Okta, Azure ฯลฯ) | Identity Provider |
| VPN | เครือข่ายส่วนตัวเข้ารหัสบนเครือข่ายสาธารณะ | Virtual Private Network |
| GRE / MPLS / IPsec | ตัวอย่าง Layer 3 VPN | Layer 3 VPN technologies |
| Split tunnel / Full tunnel | ส่งเฉพาะ traffic องค์กรผ่าน VPN / ส่งทั้งหมด | VPN routing modes |
| Remote access / Site-to-site VPN | client-to-site / network-to-network | VPN architecture types |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Snort | NIDS/NIPS signature-based ใช้มากที่สุด (หน้า 18) | ไม่มีคำสั่ง |
| Suricata | NIDS/NIPS multi-threading เร็วกว่า Snort (หน้า 18) | ไม่มีคำสั่ง |
| Zeek (Bro) | NIDS / network analysis framework (หน้า 18) | ไม่มีคำสั่ง |
| Security Onion | Linux distro รวม Snort, Suricata, Zeek, Kibana, Elasticsearch (หน้า 18) | ไม่มีคำสั่ง |
| Kibana, Elasticsearch | เครื่องมือวิเคราะห์ใน Security Onion (หน้า 18) | ไม่มีคำสั่ง |
| OSSEC | HIDS/SIEM: log inspection, FIM, rootkit detection (หน้า 18) | ไม่มีคำสั่ง |
| Cisco IOS IPS | IPS software บน router (หน้า 13) | ไม่มีคำสั่ง |
| Cisco ASA | L7 firewall + inline IPS (หน้า 4, 13) | ไม่มีคำสั่ง |
| Cisco AMP / WSA / ESA | ป้องกัน malware / web / email (หน้า 21) | ไม่มีคำสั่ง |
| Cisco Talos | threat intelligence (หน้า 4, 21) | — |
| NetFlow, SNMP NMS, Syslog server, NTP server | monitoring/logging/time services (หน้า 27–35) | พอร์ต: Syslog UDP 514, NTP UDP 123 |
| Cloud RADIUS + IdP (Okta, Azure, Google Workspace, Active Directory) | AAA ผ่าน cloud (หน้า 38) | ภาพประกอบเท่านั้น |

### จุดที่น่าจะออกสอบ
- นิยาม firewall, คุณสมบัติ 3 ข้อ, ประโยชน์, ข้อจำกัด (single point of failure, tunneling) (หน้า 5–6)
- 3 สถาปัตยกรรม: Private/Public, DMZ, ZPF (traffic ใน zone เดียวกันผ่านได้, zone-to-zone บล็อก, ยกเว้น self-zone) (หน้า 7–9)
- ประเภท firewall + OSI layer: stateless L3–4, stateful L3–5, application gateway L3,4,5,7, NGFW (หน้า 10–11)
- IDS (passive, ผ่าน SPAN/tap) vs IPS (inline, block/shun) และตารางข้อดีข้อเสีย (หน้า 14–16)
- signature, atomic vs composite (หน้า 13); HIPS ข้อดีข้อเสีย (หน้า 17)
- Snort vs Suricata vs Zeek vs Security Onion vs OSSEC (หน้า 18)
- AMP/WSA/ESA (หน้า 21)
- Standard ACL (source IP เท่านั้น) vs Extended ACL; ACK/RST bit = established (หน้า 25–26)
- SNMP: manager/agent/MIB, get/set/trap (หน้า 27)
- NetFlow 7 fields (หน้า 29)
- **พอร์ต: Syslog UDP 514, NTP UDP 123** (หน้า 31, 33); NTP stratum 0/1/2 (หน้า 34–35)
- AAA 3 ส่วน และ **ตาราง TACACS+ (TCP, เข้ารหัสทั้ง packet, แยก AAA, Cisco) vs RADIUS (UDP, เข้ารหัสแค่ password, รวม authen+author, open standard)** (หน้า 36–37)
- VPN: Layer 3 = GRE, MPLS, IPsec; remote-access (IPsec, SSL/TLS) vs site-to-site (PSK/certificates, IPsec); split vs full tunnel (หน้า 39–41)

---

## 3. Cybersecurity Essentials 3.0-Module11 — Module 11: Understanding Defense

### ภาพรวม
โมดูลนี้อธิบายแนวทางป้องกันเครือข่าย เริ่มจาก Defense-in-Depth (assets, vulnerabilities, threats, การจัดการ/จำแนก asset, lifecycle, security onion vs artichoke, กลยุทธ์ layering/limiting/diversity/obscurity/simplicity) ต่อด้วย Cybersecurity Operations Management (configuration management, log files, protocol analyzers) และ Security Policies, Regulations, and Standards (business/security policies, BYOD, compliance) วัตถุประสงค์: "Explain approaches to network security defense" (หน้า 2)

### เนื้อหาละเอียด

#### 11.0 หัวข้อของโมดูล (หน้า 2)
| Topic | Objective |
|---|---|
| Defense-in-Depth | Explain how the defense-in-depth strategy is used to protect networks |
| Cybersecurity Operations Management | Explain how an organization monitors cybersecurity threats |
| Security Policies, Regulations, and Standards | Explain security policies, regulations, and standards |

#### 11.1 Defense-in-Depth (หน้า 3–17)
- **Assets, Vulnerabilities, Threats** (หน้า 4): analyst ต้องระบุ
  - **Assets** – ทุกสิ่งที่มีคุณค่าต้องปกป้อง: servers, infrastructure devices, end devices และ **asset ที่สำคัญที่สุดคือ data**
  - **Vulnerabilities** – จุดอ่อนในระบบหรือการออกแบบที่ threat actor ใช้ประโยชน์ได้
  - **Threats** – อันตรายที่อาจเกิดกับ asset
- **Identify Assets** (หน้า 5): อุปกรณ์และข้อมูลทั้งหมดที่องค์กรเป็นเจ้าของ = assets ซึ่งประกอบกันเป็น **attack surface**; องค์กรโต asset ก็เพิ่ม; **asset management** = ทำ inventory แล้วพัฒนา policy/procedure ปกป้อง; ต้องรู้ว่าข้อมูลสำคัญเก็บที่ไหนและเข้าถึงอย่างไร
- **Asset Classification** (หน้า 6–7): จัดกลุ่ม asset ตามลักษณะร่วม; ข้อมูลสำคัญสุดต้องได้การปกป้องสูงสุด; ใช้ labeling system บอกค่า/ความอ่อนไหว/ความสำคัญ
  - **Step 1**: กำหนดหมวด — Information assets, Software assets, Physical assets, Services
  - **Step 2**: กำหนด accountability — ระบุเจ้าของ information assets ทั้งหมดและ application software ทั้งหมด
  - **Step 3**: กำหนดเกณฑ์จำแนก — Confidentiality, Value, Time, Access rights, Destruction
  - **Step 4**: ใช้ classification schema ที่สม่ำเสมอ เพื่อปกป้องแบบเดียวกันและ monitor ง่าย
- **Asset Standardization** (หน้า 8): กำหนด hardware/software เฉพาะที่ใช้; เมื่อเกิด failure จะแก้ได้เร็ว; ถ้าไม่ standardize ต้องวิ่งหาอะไหล่, ต้องใช้ความเชี่ยวชาญมากขึ้น, ค่า maintenance contract และ inventory สูงขึ้น
- **Asset Lifecycle Stages** (หน้า 9):
  | Stage | รายละเอียด |
  |---|---|
  | **Procurement** | ซื้อตามความต้องการที่มีข้อมูลรองรับ เพิ่มเข้า inventory |
  | **Deployment** | ประกอบ/ตรวจหาข้อบกพร่อง ทดสอบ ติด tag/barcode; ย้ายจาก inventory เป็น in-use |
  | **Utilization** | **ระยะที่ยาวที่สุด**; ตรวจ performance ต่อเนื่อง; upgrade, patch, license ใหม่, compliance audit |
  | **Maintenance** | ยืดอายุการใช้งาน; ปรับปรุง/upgrade |
  | **Disposal** | ล้างข้อมูลทั้งหมด (wipe); อาจถอดเป็นอะไหล่; ชิ้นส่วนอันตรายต่อสิ่งแวดล้อมต้องกำจัดตามแนวทางท้องถิ่น |
- **Identify Vulnerabilities** (หน้า 10–11): threat identification ให้รายการภัยที่น่าจะเกิด; คำถามที่ต้องถาม: ช่องโหว่ของระบบคืออะไร, ใครอยากใช้ช่องโหว่นั้น, ผลกระทบถ้าถูก exploit
  - ตัวอย่าง threat identification ของ **e-banking**:
    - Internal system compromise – ใช้ e-banking server ที่เปิดอยู่เจาะเข้าระบบภายใน
    - Stolen customer data – ขโมยข้อมูลส่วนตัว/การเงินจาก customer database
    - Phony transactions from an external server – แก้โค้ด application แล้วทำธุรกรรมโดยปลอมเป็นผู้ใช้
    - Phony transactions using stolen PIN or smart card
    - Insider attack – พนักงานธนาคารพบช่องโหว่แล้วโจมตี
    - Data input errors – ผู้ใช้ป้อนข้อมูลผิด
    - Data center destruction – เหตุร้ายแรงทำลาย data center
  - การหาช่องโหว่ต้องเข้าใจ application สำคัญ และช่องโหว่ของ application/hardware นั้น
- **Identify Threats / Defense-in-depth layers** (หน้า 12–13): ใช้หลายชั้นที่ network edge, ภายในเครือข่าย และ endpoint
  - **Edge router (R1)** – แนวป้องกันแรก มีกฎ allow/deny ส่งต่อ connection ไปยัง firewall
  - **Firewall** – แนวป้องกันที่สอง checkpoint กรองเพิ่มและติดตาม state ของ connection
  - **Internal router (R2)** – กรองขั้นสุดท้ายก่อนถึงปลายทาง
  - อุปกรณ์อื่น: IPS, AMP, web/email content security, identity services, network access controls
  - หลักการ: ชั้นต่าง ๆ ทำงานร่วมกัน **ความล้มเหลวของ safeguard หนึ่งไม่กระทบประสิทธิภาพของชั้นอื่น**
- **Security Onion vs Security Artichoke** (หน้า 14–15):
  - **Security Onion** – อุปมาของ defense-in-depth: ผู้โจมตีต้องลอกทีละชั้นจนถึงข้อมูลเป้าหมาย (หมายเหตุ: ไม่ใช่ชุดเครื่องมือ Security Onion)
  - **Security Artichoke** – จาก borderless networks; ผู้โจมตีไม่ต้องลอกทุกชั้น แค่ดึง "ใบ" บางใบ แต่ละใบอาจเผยข้อมูลที่ไม่ได้ป้องกันดี; ค่อย ๆ เจาะเกราะรอบนอกเพื่อไปถึง "หัวใจ" ขององค์กร (อุปมานี้เป็นประโยชน์ต่อผู้โจมตี)
- **Defense in Depth Strategies** (หน้า 16–17):
  - **Layering** – หลายชั้นป้องกันทำงานร่วมกัน
  - **Limiting** – จำกัดสิทธิ์ให้ผู้ใช้มีเท่าที่จำเป็นต่องาน
  - **Diversity** – แต่ละชั้นต้องต่างกัน เพื่อเทคนิคเดียวเจาะไม่ได้ทุกชั้น
  - **Obscurity** – ไม่เปิดเผยข้อมูลเช่น OS ของ server หรือยี่ห้อ/ประเภทอุปกรณ์/software
  - **Simplicity** – ความซับซ้อนไม่ได้รับประกันความปลอดภัย ถ้าพนักงานตั้งค่าไม่เป็นก็ถูกเจาะง่าย

#### 11.2 Cybersecurity Operations Management (หน้า 18–22)
- **Configuration Management** (หน้า 19): การระบุ ควบคุม และ audit การ implement และการเปลี่ยนแปลงต่อ **baseline** ของระบบ
  - **Baseline configuration** – ค่าทั้งหมดที่ตั้งให้ระบบ เป็นพื้นฐาน/template ของระบบที่คล้ายกัน
  - เอกสาร: network maps, cabling/wiring diagrams, application configuration specs; standard naming conventions; IP schema
  - **Hardening OS** สำคัญต่อ secure configuration: ตั้ง log files + auditing, เปลี่ยนชื่อบัญชีและรหัสผ่าน default, ใช้ account policies และ file-level access control
- **Log Files** (หน้า 20): log บันทึกทุก event; log entries รวมเป็น log file; ควรมี log management process กำหนดขั้นตอน: **Generating, Transmitting, Storing, Analyzing, Disposing**
- **OS Logs และ Application Security Logs** (หน้า 21):
  - **OS logs** – event ที่เกี่ยวกับ OS: client requests/server responses (เช่น authentication สำเร็จ), usage information (จำนวน/ขนาด transaction ต่อช่วงเวลา)
  - **Application security logs** – จาก security software (network/system-based) ใช้ทำ auditing, หา trend/ปัญหาระยะยาว, เป็นหลักฐาน compliance ตามกฎหมาย
- **Protocol Analyzers** (หน้า 22): packet analyzer/packet sniffer ดักและบันทึก traffic, ดูค่าฟิลด์และวิเคราะห์เนื้อหา; ใช้ได้ทั้ง wired และ wireless
  - หน้าที่: Traffic logging, Network problem analysis, Detection of network misuse, Detection of network intrusion attempts, Isolation of exploited systems

#### 11.3 Security Policies, Regulations, and Standards (หน้า 23–29)
- **Business Policies** (หน้า 24): แนวทางที่องค์กรกำหนดเพื่อกำกับการกระทำ; ถ้าพบพฤติกรรมที่ละเมิด policy (baseline) อาจเกิด security breach
  | Policy | คำอธิบาย |
  |---|---|
  | **Company policies** | กฎความประพฤติและความรับผิดชอบของลูกจ้าง/นายจ้าง ปกป้องสิทธิแรงงานและผลประโยชน์ธุรกิจ |
  | **Employee policies** | โดย HR: เงินเดือน, รอบจ่าย, สวัสดิการ, ตารางงาน, วันลา ฯลฯ ให้พนักงานใหม่อ่านและเซ็น |
  | **Security policies** | วัตถุประสงค์ด้านความปลอดภัย, กฎพฤติกรรมของผู้ใช้/admin, ข้อกำหนดระบบ |
- **Security Policy** (หน้า 25) ประโยชน์: แสดง commitment ด้านความปลอดภัย; กำหนดพฤติกรรมที่คาดหวัง; ความสม่ำเสมอในการใช้งาน การจัดหา และการบำรุงรักษา; กำหนดผลทางกฎหมายเมื่อละเมิด; ให้ทีม security ได้รับการสนับสนุนจากผู้บริหาร — แจ้งข้อกำหนดแก่ผู้ใช้/พนักงาน/ผู้จัดการ และเป็น baseline สำหรับจัดหา, config, audit เพื่อ compliance
- **นโยบายย่อยใน security policy** (หน้า 26):
  | Policy | คำอธิบาย |
  |---|---|
  | Identification and authentication policy | ระบุผู้มีสิทธิ์เข้าถึงและขั้นตอนยืนยันตัวตน |
  | Password policies | รหัสผ่านต้องได้ขั้นต่ำและเปลี่ยนสม่ำเสมอ |
  | **Acceptable Use Policy (AUP)** | ระบุ application และการใช้งานที่ยอมรับได้ |
  | Remote access policy | ผู้ใช้ระยะไกลเข้าเครือข่ายได้อย่างไรและเข้าถึงอะไรได้ |
  | Network maintenance policy | ขั้นตอนอัปเดต OS ของอุปกรณ์เครือข่ายและ application ผู้ใช้ |
  | Incident handling procedures | วิธีจัดการ security incident |
- **BYOD Policies** (หน้า 27–28): BYOD = ให้พนักงานใช้อุปกรณ์ส่วนตัวเข้าระบบองค์กร; ประโยชน์: productivity เพิ่ม, ลดต้นทุน IT, mobility, ดึงดูด/รักษาพนักงาน
  - BYOD policy ควร: ระบุเป้าหมายโปรแกรม; ใครนำอุปกรณ์มาได้; อุปกรณ์ใดรองรับ; ระดับการเข้าถึง; สิทธิ์ของ security personnel บนอุปกรณ์; กฎระเบียบที่ต้องปฏิบัติ; safeguards ถ้าอุปกรณ์ถูก compromise
  - Best practices (หน้า 28):
    | Best Practice | คำอธิบาย |
    |---|---|
    | Password protected access | รหัสผ่านไม่ซ้ำกันในแต่ละอุปกรณ์/บัญชี |
    | Manually control wireless connectivity | ปิด Wi-Fi/Bluetooth เมื่อไม่ใช้, ต่อเฉพาะเครือข่ายที่เชื่อถือได้ |
    | Keep updated | อัปเดต OS/software เสมอ (มี security patches) |
    | Back up data | เปิด backup เผื่อหาย/ถูกขโมย |
    | Enable "Find my Device" | สมัครบริการระบุตำแหน่งที่มี **remote wipe** |
    | Provide antivirus software | ให้ antivirus สำหรับอุปกรณ์ BYOD ที่อนุมัติ |
    | Use MDM software | ให้ IT บังคับ security settings/software configuration ทุกอุปกรณ์ที่ต่อเครือข่าย |
- **Regulatory and Standards Compliance** (หน้า 29): มีกฎระเบียบภายนอกด้าน network security; ผู้เชี่ยวชาญต้องรู้กฎหมายและ code of ethics ของ **INFOSEC professionals**; หลายองค์กรถูกบังคับให้มี security policy; compliance regulations กำหนดความรับผิดชอบและ liability; ข้อกำหนดที่ต้องทำตามขึ้นกับประเภทองค์กรและข้อมูลที่จัดการ

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Asset | สิ่งที่มีคุณค่าต้องปกป้อง (data สำคัญที่สุด) | Anything of value to protect |
| Vulnerability | จุดอ่อนที่ถูกใช้ประโยชน์ได้ | Weakness exploitable by threat actor |
| Threat | อันตรายที่อาจเกิดกับ asset | Potential danger to an asset |
| Attack surface | พื้นที่/asset ที่ผู้โจมตีเล็งได้ | Assets threat actors could target |
| Asset management | ทำ inventory + policy ปกป้อง asset | Inventorying and protecting assets |
| Asset classification | จัดกลุ่ม asset ตามลักษณะ/ความสำคัญ | Grouping assets by characteristics |
| Asset standardization | กำหนดมาตรฐาน hardware/software | Specifying standard products |
| Asset lifecycle | Procurement→Deployment→Utilization→Maintenance→Disposal | Asset life stages |
| Threat identification | ระบุภัยที่น่าจะเกิดในสภาพแวดล้อม | Listing likely threats |
| Defense-in-depth | ป้องกันหลายชั้น | Multiple layers of security |
| Edge router / Internal router | แนวป้องกันแรก / กรองขั้นสุดท้าย | First / final filtering lines |
| Security onion | อุปมาลอกชั้นหัวหอม | Layer-by-layer defense analogy |
| Security artichoke | อุปมา borderless network ดึงบางใบ | Attacker removes select leaves |
| Borderless network | เครือข่ายไร้ขอบเขตชัดเจน | Network without clear perimeter |
| Layering / Limiting / Diversity / Obscurity / Simplicity | กลยุทธ์ 5 อย่างของ defense-in-depth | Defense strategies |
| Configuration management | ระบุ ควบคุม audit การเปลี่ยนแปลง baseline | Controlling changes to baseline |
| Baseline configuration | ค่าตั้งต้นที่เป็น template | Foundation settings template |
| Hardening | ทำให้ OS ปลอดภัย | Securing OS configuration |
| Log file / Log management | ไฟล์บันทึก event / กระบวนการจัดการ log | Event records / their handling |
| OS log / Application security log | log ของ OS / ของ security software | Log types |
| Protocol (packet) analyzer / sniffer | ดักและวิเคราะห์ packet | Intercepts and logs traffic |
| Business policy | แนวทางกำกับการกระทำขององค์กร | Organizational guidelines |
| Security policy | วัตถุประสงค์/กฎ/ข้อกำหนดด้านความปลอดภัย | Security objectives and rules |
| AUP | นโยบายการใช้งานที่ยอมรับได้ | Acceptable Use Policy |
| Incident handling procedures | ขั้นตอนจัดการเหตุการณ์ | How incidents are handled |
| BYOD | นำอุปกรณ์ส่วนตัวมาใช้ทำงาน | Bring Your Own Device |
| MDM | ซอฟต์แวร์จัดการอุปกรณ์มือถือ | Mobile Device Management |
| Remote wipe | ล้างข้อมูลอุปกรณ์จากระยะไกล | Remotely erase device |
| Compliance regulations | ข้อกำหนดตามกฎหมาย/มาตรฐาน | Legal obligations & liability |
| INFOSEC | ความมั่นคงของระบบสารสนเทศ | Information Systems Security |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Protocol / Packet analyzer (packet sniffer) | ดักจับ บันทึก วิเคราะห์ traffic ทั้ง wired/wireless (หน้า 22) | ไม่ระบุชื่อโปรแกรม/คำสั่ง |
| MDM software | บังคับ security settings บนอุปกรณ์ BYOD (หน้า 28) | ไม่มีคำสั่ง |
| "Find my Device" | ระบุตำแหน่ง + remote wipe (หน้า 28) | ไม่มีคำสั่ง |
| Antivirus software | ป้องกันอุปกรณ์ BYOD (หน้า 28) | ไม่มีคำสั่ง |

หมายเหตุ: "Security Onion" ในหน้า 14 เป็นอุปมา ไม่ใช่ชุดเครื่องมือ (สไลด์ระบุเอง)

### จุดที่น่าจะออกสอบ
- นิยาม Assets / Vulnerabilities / Threats; asset ที่สำคัญที่สุดคือ data (หน้า 4)
- 4 ขั้นตอน asset classification และเกณฑ์ 5 ข้อ (Confidentiality, Value, Time, Access rights, Destruction) (หน้า 6–7)
- Asset lifecycle 5 stages; **Utilization ยาวที่สุด**; Disposal ต้อง wipe ข้อมูล (หน้า 9)
- ตัวอย่าง threat ของ e-banking (หน้า 11)
- ลำดับชั้น defense-in-depth: Edge router → Firewall → Internal router (หน้า 12)
- Security onion vs artichoke (หน้า 14–15)
- กลยุทธ์ 5 ข้อ: Layering, Limiting, Diversity, Obscurity, Simplicity (หน้า 16–17)
- Configuration management / baseline / hardening (หน้า 19)
- ขั้นตอน log management 5 ข้อ (หน้า 20); หน้าที่ protocol analyzer 5 ข้อ (หน้า 22)
- Company / Employee / Security policies; นโยบายย่อย (AUP ฯลฯ) (หน้า 24–26)
- BYOD policy และ best practices (MDM, remote wipe) (หน้า 27–28)

---

## 4. Cybersecurity Essentials 3.0-Module13 — Module 13: Access Control

### ภาพรวม
โมดูลนี้อธิบายการควบคุมการเข้าถึง ได้แก่ประเภทของ access controls (physical, logical, administrative), AAA, identification, federated identity, วิธี authentication (know/have/are, MFA), authorization และ accountability จากนั้นกล่าวถึง Zero Trust, access control models (DAC, MAC, RBAC, ABAC, Rule-based, TAC), NAC และ account management (privileged accounts, file permissions, SSO/OAuth/password vault/KBA, HMAC, authentication protocols, hash functions) วัตถุประสงค์: "Configure local and server-based access control" (หน้า 2)

### เนื้อหาละเอียด

#### 13.0 หัวข้อของโมดูล (หน้า 2)
| Topic | Objective |
|---|---|
| Access Controls | Configure secure access on a host |
| Access Control Concepts | Explain how access control protects network data |
| Account Management | Explain the need for account management and access control strategies |
| AAA Usage and Operation | Configure server-based authentication with TACACS+ and RADIUS |

หมายเหตุ: หัวข้อ "AAA Usage and Operation" มีในหน้า objectives แต่ไฟล์ 39 หน้านี้ไม่มีส่วน 13.4 แยกออกมา (เนื้อหาจบที่ Access Control Strategies หน้า 39)

#### 13.1 Access Controls (หน้า 3–18)
- **Physical Access Controls** (หน้า 4): สิ่งกีดขวางจริงเพื่อป้องกันการสัมผัสระบบโดยตรง ตัวอย่าง: Guards, Fences, Motion detectors, Laptop locks, Locked doors, Swipe cards, Guard dogs, Video cameras, **Mantrap**-style entry systems (ชะลอการไหลของคนเข้าพื้นที่ปลอดภัยและดักผู้ไม่พึงประสงค์), Alarms
- **Logical Access Controls** (หน้า 5): hardware/software สำหรับ identification, authentication, authorization, accountability ตัวอย่าง:
  - Encryption (plaintext → ciphertext), Smart cards (มี microchip), Passwords, Biometrics, ACLs, Protocols, Firewalls, Routers (เชื่อมอย่างน้อย 2 เครือข่าย), IDS
  - **Clipping levels** – ค่า threshold ของ error ที่ยอมได้ก่อนจะแจ้งเตือน (red flag)
- **Administrative Access Controls** (หน้า 6): policies และ procedures เน้นบุคลากรและแนวปฏิบัติทางธุรกิจ ตัวอย่าง: Policies (statements of intent), Procedures (ขั้นตอนละเอียด), Hiring practices, Background checks (ประวัติงาน, credit history, criminal history), Data classification, Security training, Reviews (ประเมินผลงาน)
- **AAA ใน administrative access controls** (หน้า 7–8):
  - **Authentication** – ยืนยันตัวตนด้วย username/ID และอย่างใดอย่างหนึ่ง: something they **know** (password), something they **have** (token/card), something they **are** (fingerprint); **two factor authentication** = ใช้ 2 อย่างรวมกัน
  - **Authorization** – กำหนด resource และ operation ที่ทำได้; บางระบบใช้ ACL ตัดสินสิทธิ์หลัง authenticate และควบคุม "เวลา" ที่เข้าถึงได้ด้วย
  - **Accounting** – ติดตามสิ่งที่ผู้ใช้ทำ (เข้าถึงอะไร นานเท่าไร เปลี่ยนอะไร); track ทุก data transaction และให้ผล auditing; admin ตั้ง policy เปิด system auditing; track/monitor แบบ real time
  - อุปมา: เหมือน **บัตรเครดิต** — ระบุว่าใครใช้ได้ (authentication), ใช้ได้เท่าไร (authorization), บันทึกสิ่งที่ซื้อ (accounting)
- **What Is Identification?** (หน้า 9): บังคับใช้กฎของ authorization policy; ทุกครั้งที่ขอเข้าถึงจะตัดสิน grant/deny; **unique identifier** ทำให้เชื่อมโยงกิจกรรมกับ subject ได้ถูกต้อง; **username** เป็นวิธีที่ใช้มากที่สุด; อาจเป็น alphanumeric, PIN, smart card หรือ biometric (fingerprint, retina scan, voice recognition)
- **Federated Identity Management (FIM)** (หน้า 10):
  - หลายองค์กรให้ผู้ใช้ใช้ credentials เดียวกันเข้าเครือข่ายของทุกองค์กรในกลุ่ม → เพิ่มขอบเขตและโอกาสเกิด **cascading effect** หากถูกโจมตี
  - เชื่อม electronic identity ข้ามระบบ identity management เช่น login หลายเว็บด้วย social login
  - เป้าหมาย: แชร์ identity ข้าม "castle boundaries" อัตโนมัติ; มุมมองผู้ใช้ = single sign-on ไปยังเว็บ
  - ต้องตรวจข้อมูลที่แชร์กับ partner — การแชร์ SSN, ชื่อ, ที่อยู่ อาจให้โจรขโมยไปทำ fraud
  - วิธีปกป้องที่พบบ่อย: ผูกการ login กับ **อุปกรณ์ที่ได้รับอนุญาต**
  - (โน้ตในสไลด์) **FIM ≠ SSO** — SSO มักจำกัดอยู่ในองค์กร/ผู้ให้บริการเดียวกัน
- **Authentication Methods** (หน้า 11–13):
  - **What you know** – password, passphrase, PIN (เรียกรวมว่า password); ควรยาว **อย่างน้อย 8 ตัวอักษร** ผสมพิมพ์ใหญ่/เล็ก ตัวเลข อักขระพิเศษ; ใช้รหัสต่างกันในแต่ละระบบ
  - **What you have** – smart card (ขนาดบัตรเครดิต มีชิปประมวลผล/เก็บ/ปกป้องข้อมูล), security key fob (ห้อยพวงกุญแจได้) มักใช้ทำ **2FA**
  - **Who you are** – biometrics เทียบลักษณะกับ profile ที่เก็บไว้:
    - **Physiological** – fingerprints, DNA, face, hands, retina, ear
    - **Behavioral** – gestures, voice, gait, typing rhythm
    - การ implement: reader/scanner + software แปลงเป็นดิจิทัล + database เก็บข้อมูล biometric
- **Multi-Factor Authentication** (หน้า 14): ใช้อย่างน้อย 2 วิธี (เช่น password + key fob) และเพิ่ม fingerprint ได้; ลด online identity theft; **2FA เป็นชนิดหนึ่งของ MFA** ที่ใช้ 2 factors แต่มักใช้แทนกัน
- **Authorization** (หน้า 15–16):
  - ควบคุมสิ่งที่ผู้ใช้ทำได้หลัง authenticate สำเร็จ; ตอบคำถาม "ผู้ใช้มีสิทธิ์ read, copy, edit, create, delete อะไร?"
  - ระบบเทียบ attributes กับ authentication database แล้วส่งชุดข้อจำกัดไปยังอุปกรณ์; **อัตโนมัติ** ผู้ใช้ไม่ต้องทำขั้นตอนเพิ่ม
  - การกำหนด authorization rules เป็นขั้นแรกของการควบคุมการเข้าถึง; **authorization policy** กำหนดกฎ
  - **Group membership policy** – ตามการเป็นสมาชิกกลุ่ม (เช่น swipe card เข้าอาคารได้ แต่เข้าห้อง server ไม่ได้)
  - **Authority-level policy** – ตามตำแหน่งในองค์กร
- **Implementing Accountability** (หน้า 17–18):
  - accountability = ย้อนรอยการกระทำกลับไปยังบุคคล/process ที่ทำ แล้วรวบรวมรายงานข้อมูลการใช้งาน (ใช้ทำ auditing หรือ billing)
  - ประกอบด้วย technologies, policies, procedures, education; log files ให้ข้อมูลตาม parameter; policy ระบุว่าจะบันทึกอะไรและสร้าง/ตรวจ/เก็บ log อย่างไร
  - Data retention, media disposal, compliance requirements ล้วนให้ accountability; กฎหมายกำหนดวิธีจัดการ/เก็บ/ทำลายข้อมูล; การให้ความรู้ก็ช่วย accountability

#### 13.2 Access Control Concepts (หน้า 19–25)
- **Zero Trust Security** (หน้า 20–21): แนวทางครอบคลุมในการรักษาความปลอดภัยการเข้าถึงทั้งหมด (users, devices, APIs, IoT, microservices, containers)
  - ป้องกันการเข้าถึงโดยไม่ได้รับอนุญาต, จำกัดความเสียหาย (contain breaches), ลด **lateral movement**
  - เดิม perimeter (edge) คือเส้นแบ่ง trusted/untrusted; ใน zero trust **ทุกจุดที่ต้องตัดสิน access control = perimeter**
  - แม้ผ่าน access control มาแล้ว ก็ยังไม่ถูก trust ในพื้นที่อื่นจนกว่าจะ authenticate
  - **3 pillars**:
    - **Workforce** – คน (พนักงาน, contractors, partners, vendors) ที่ใช้อุปกรณ์ส่วนตัว/องค์กร; ให้เฉพาะผู้ใช้ที่ถูกต้องและอุปกรณ์ปลอดภัยเข้าถึง ไม่ว่าอยู่ที่ใด
    - **Workloads** – applications บน cloud/data center/virtualized ที่โต้ตอบกัน; เน้นการเข้าถึงเมื่อ API, microservice, container เข้าถึง database
    - **Workplace** – ทุกอุปกรณ์รวม IoT (endpoints, servers, printers, cameras, HVAC, kiosks, infusion pumps, industrial control systems)
- **Access Control Models** (หน้า 22–23):
  - **Principle of least privilege** – ให้สิทธิ์เท่าที่จำเป็น (as-needed)
  - **Privilege escalation** – exploit ช่องโหว่ให้ผู้ใช้/process ได้สิทธิ์สูงกว่าที่ควร
  | Model | คำอธิบาย |
  |---|---|
  | **DAC** (Discretionary) | **ยืดหยุ่น/เข้มงวดน้อยที่สุด** เจ้าของข้อมูลควบคุมสิทธิ์เอง อาจใช้ ACL |
  | **MAC** (Mandatory) | **เข้มงวดที่สุด** ใช้ในทหาร/mission critical ใช้ security level labels กับข้อมูล และให้สิทธิ์ตาม clearance |
  | **RBAC** (Role-based) | ตาม role/หน้าที่ในองค์กร; role ได้สิทธิ์ แล้วบุคคลถูก assign เข้า role; เป็น **non-discretionary** |
  | **ABAC** (Attribute-based) | ตาม attributes ของ object (resource), subject (user) และปัจจัยสภาพแวดล้อม เช่น เวลาของวัน |
  | **Rule-based (RBAC)** | ทีม security กำหนดชุดกฎ/เงื่อนไข เช่น IP ที่อนุญาต/ปฏิเสธ, protocols; เรียกอีกชื่อว่า Rule-Based RBAC |
  | **TAC** (Time-based) | อนุญาตตามเวลาและวัน |
- **Network Access Control (NAC) Systems** (หน้า 24–25): บังคับ policy ต่อคน/อุปกรณ์ที่พยายามเข้าเครือข่าย, monitor และควบคุมการเข้าถึง
  - ความสามารถ: บังคับ access policy อย่างรวดเร็ว; recognize/profile ผู้ใช้และอุปกรณ์เพื่อกัน malware จากระบบ non-compliant; ให้ guest เข้าอย่างปลอดภัยผ่าน registration portal; ประเมิน compliance (ตาม user type, device type, OS) ก่อนอนุญาต; mitigate ด้วยการ block, isolate, หรือ repair อุปกรณ์ non-compliant
  - BYOD และ IoT ขยาย attack surface → automation ของ NAC จำเป็น; หากไม่มี NAC จะประเมินอุปกรณ์นับพันไม่ไหว
  - NAC เป็นส่วนสำคัญของ **zero-trust architecture**

#### 13.3 Account Management (หน้า 26–39)
- **Account Types** (หน้า 27–28):
  - ไม่ควรแชร์บัญชี privileged users, administrators, applications; admin account ใช้เฉพาะงาน admin (ถ้าเปิดเว็บติด malware ด้วย admin account องค์กรเสี่ยง)
  - ต้องรู้ default group/user accounts ที่ OS ติดตั้ง และตัดสินว่าจะเปิด/ปิด; default เช่น guest/administrator เสี่ยงในระบบเก่า → เปลี่ยน default accounts และบังคับทุกบัญชีมีรหัสผ่าน
  - จัดการบัญชี: พนักงานใหม่ → สร้าง identity profile, ลงทะเบียนอุปกรณ์ (องค์กรเป็น **Identity Provider (IdP)**); disable บัญชีที่ไม่ใช้และเก็บข้อมูลคืน; least privilege; review สิทธิ์; **time of day restrictions**; **location restrictions**:
    - **Geofencing** – trigger action เมื่อผู้ใช้เข้า/ออกขอบเขตภูมิศาสตร์
    - **Geolocation** – ระบุอุปกรณ์ตามตำแหน่ง
    - **Geotagging** – เพิ่มตัวระบุตามตำแหน่ง (เช่นพิกัดในรูปถ่าย)
- **Privileged Accounts** (หน้า 29–30): เป้าหมายของอาชญากรเพราะมีสิทธิ์สูงไม่จำกัด แนวปฏิบัติ:
  - ระบุและลดจำนวน privileged accounts; บังคับ least privilege
  - เพิกถอนสิทธิ์เมื่อลาออก/ย้ายงาน; ยกเลิก shared accounts ที่รหัสไม่หมดอายุ; เก็บรหัสอย่างปลอดภัย; ยกเลิก shared credentials ระหว่าง admin หลายคน
  - **เปลี่ยนรหัส privileged อัตโนมัติทุก 30 หรือ 60 วัน**; บันทึก privileged sessions; มีกระบวนการเปลี่ยน embedded passwords ใน scripts/service accounts
  - log ทุกกิจกรรม; แจ้งเตือนพฤติกรรมผิดปกติ; ปิด privileged accounts ที่ไม่ใช้งาน
  - **MFA สำหรับการเข้าถึงแบบ admin ทั้งหมด**; มี gateway ระหว่างผู้ใช้กับ asset สำคัญ (โน้ตในสไลด์: **Jump server**)
- **File Access Control** (หน้า 31–32): permissions จำกัดการเข้าถึงไฟล์/โฟลเดอร์ของบุคคล/กลุ่ม; ให้เฉพาะโฟลเดอร์ที่จำเป็นแทนทั้งไดรฟ์ = least privilege + **need to know**; ป้องกันเมื่อเครื่องผู้ใช้ติดเชื้อ
  | Permission | ทำได้ |
  |---|---|
  | **Full Control** | ดูเนื้อหา, เปลี่ยน/ลบ, สร้างใหม่, รันโปรแกรมในโฟลเดอร์ |
  | **Modify** | เปลี่ยนและลบไฟล์/โฟลเดอร์ที่มีอยู่ แต่ **สร้างใหม่ไม่ได้** |
  | **Read and execute** | ดูเนื้อหาและรันโปรแกรม |
  | **Write** | สร้างไฟล์/โฟลเดอร์ใหม่ และแก้ไขที่มีอยู่ |
  | **Read** | ดูเนื้อหาโฟลเดอร์ เปิดไฟล์/โฟลเดอร์ |
- **Authentication Management** (หน้า 33): ปัญหา: unencrypted credentials, incorrect permissions, access violations; เป้าหมาย: sign-in ปลอดภัยแต่ใช้ง่าย
  - **SSO** – credentials ชุดเดียว authenticate หลาย application (จำรหัสแข็งแรงเพียงอันเดียว)
  - **OAuth** – มาตรฐานให้ข้อมูลบัญชีถูกใช้โดย third-party services เช่น Facebook, Google
  - **Password vault** – เก็บ credentials โดยใช้รหัสแข็งแรงเพียงอันเดียวเปิด
  - **KBA (Knowledge-Based Authentication)** – ใช้ reset password ด้วยข้อมูลส่วนตัว/ชุดคำถาม
  - (โน้ตในสไลด์) **HashiCorp Vault** – secrets management tool เก็บ/ควบคุมการเข้าถึง tokens, passwords, certificates, encryption keys และให้ encryption as a service
- **HMAC** (หน้า 34–35): ใช้ encryption key + hash function เพื่อ authenticate web user
  - ผู้ใช้ส่ง private key identifier และ HMAC → server หา private key ของผู้ใช้แล้วคำนวณ HMAC → ต้องตรงกัน
  - web services หลายตัวใช้ **basic authentication** ซึ่งไม่เข้ารหัส username/password ระหว่างส่ง
  - **IPsec VPN** ใช้ HMAC ยืนยันต้นทางของทุก packet และตรวจ integrity
  - Cisco ใช้ hashing เพื่อ entity authentication, data integrity, data authenticity; IOS routers ใช้ hash + secret key แบบ HMAC กับ routing protocol updates; IPsec ใช้ **MD5 และ SHA-1 ใน HMAC mode**; software images บน Cisco.com มี **MD5 checksum** ให้ตรวจ integrity
- **Authentication Protocols and Technologies** (หน้า 36–37): โปรโตคอลที่ authenticate ข้อมูลระหว่าง 2 entity (อุปกรณ์/ระบบใดก็ได้)
  | Protocol | รายละเอียด |
  |---|---|
  | **EAP** | password จาก client ส่งเป็น hash ไป authentication server; **server มี certificate (client ไม่ต้องมี)** |
  | **PAP** | username/password ส่งไป remote access server แบบ **plaintext**; remote server ส่วนใหญ่รองรับ |
  | **CHAP** | ยืนยันตัวตนด้วย **one-way hash** ที่ client สร้าง server คำนวณค่าที่คาดหวังแล้วเปรียบเทียบ ตรงกันจึงส่งต่อ |
  | **802.1X** | องค์กร authenticate และ authorize การเข้าเครือข่าย ด้วย credentials/certificate ยืนยันโดย RADIUS server |
  | **RADIUS** | accept/deny เมื่อต้องการ username/password แบบง่าย; **เข้ารหัสเฉพาะ password** จาก client ถึง server |
  | **TACACS+** | **เข้ารหัสข้อมูลทั้งหมด** (username, password, accounting, authorized services) |
  | **Kerberos** | เข้ารหัสแข็งแรง; client พิสูจน์ตัวตนต่อ server และ server ก็ authenticate ตัวเองต่อ client (mutual) |
- **Applications of Cryptographic Hash Functions** (หน้า 38): ใช้ยืนยัน data integrity และ authentication
  - proof of authenticity ร่วมกับ symmetric secret key (IPsec, routing protocol authentication)
  - one-time/one-way responses ต่อ challenge ใน authentication protocols
  - message integrity check (สัญญา digitally signed) และ PKI certificates (เว็บที่ปลอดภัย)
  - **ใช้ SHA-256 ขึ้นไป; หลีกเลี่ยง SHA-1 และ MD5** เพราะมีช่องโหว่
- **Access Control Strategies** (หน้า 39):
  | Strategy | รายละเอียด |
  |---|---|
  | **Mandatory access control** | จำกัดการกระทำต่อ object (file, port, device) ด้วย authorization rule; ใช้เมื่อมีหลายระดับ security classification; **ทุก object มี label ทุก user มี clearance** |
  | **Discretionary access control** | **เจ้าของ object** ตัดสินว่าใครเข้าถึงได้และสิทธิ์อะไร (read, write, execute); ใช้ permissions และ ACL |
  | **Role-based access control** | ตาม role/job function; ทำงานร่วมกับ DAC หรือ MAC ได้; ช่วยองค์กรใหญ่ที่มีผู้ใช้หลายร้อยและสิทธิ์นับพัน |
  | **Rule-based access control** | ใช้ ACL ที่มีชุดกฎตัดสิน; เหมือน MAC คือ **ผู้ใช้เปลี่ยนกฎไม่ได้**; ผสมกับกลยุทธ์อื่นได้ |

### คำศัพท์สำคัญ
| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Physical access controls | สิ่งกีดขวางทางกายภาพ | Barriers preventing physical contact |
| Mantrap | ระบบประตูดักคนทีละคน | Entry system staggering/trapping people |
| Logical access controls | ควบคุมด้วย hardware/software | Technology-based access controls |
| Clipping level | threshold ของ error ก่อนแจ้งเตือน | Allowed error threshold before red flag |
| Administrative access controls | policy/procedure ด้านบุคลากร | Policies and procedures |
| Background check | ตรวจประวัติพนักงาน | Employee screening |
| AAA | Authentication, Authorization, Accounting | Access control framework |
| Identification | ระบุตัวด้วย unique identifier (เช่น username) | Associating subject with identity |
| Federated Identity Management (FIM) | ใช้ identity เดียวข้ามหลายองค์กร | Shared identity across enterprises |
| Cascading effect | ผลกระทบลุกลามต่อเนื่อง | Chain-reaction compromise |
| SSO | login ครั้งเดียวใช้หลายระบบ | Single Sign-On |
| Something you know/have/are | factor ความรู้/สิ่งที่ครอบครอง/ร่างกาย | Authentication factors |
| Smart card / Key fob | บัตรมีชิป / พวงกุญแจยืนยันตัวตน | Possession factors |
| Biometrics (physiological/behavioral) | ลักษณะทางกาย/พฤติกรรม | Unique physical/behavioral traits |
| MFA / 2FA | ยืนยันหลายปัจจัย / 2 ปัจจัย | Multi-/Two-factor authentication |
| Authorization policy | นโยบายกำหนดกฎสิทธิ์ | Rules for access |
| Group membership / Authority-level policy | สิทธิ์ตามกลุ่ม / ตามตำแหน่ง | Authorization policy types |
| Accountability | ย้อนรอยการกระทำไปยังผู้กระทำ | Tracing actions to a person/process |
| Zero trust | ไม่ไว้ใจใครโดยปริยาย ทุกจุดเป็น perimeter | Never trust by default |
| Lateral movement | ผู้โจมตีขยับไปเครื่องอื่นในเครือข่าย | Moving across network after breach |
| Workforce / Workloads / Workplace | 3 เสาหลักของ zero trust | Zero trust pillars |
| Principle of least privilege | ให้สิทธิ์เท่าที่จำเป็น | Minimum necessary access |
| Need to know | เข้าถึงเฉพาะที่ต้องรู้ | Access only to needed info |
| Privilege escalation | ยกระดับสิทธิ์โดยมิชอบ | Gaining higher privilege via exploit |
| DAC | เจ้าของข้อมูลกำหนดสิทธิ์ (เข้มงวดน้อยสุด) | Discretionary Access Control |
| MAC | ใช้ label/clearance (เข้มงวดสุด) | Mandatory Access Control |
| RBAC | ตาม role (non-discretionary) | Role-Based Access Control |
| ABAC | ตาม attributes ของ subject/object/environment | Attribute-Based Access Control |
| Rule-based access control | ตามชุดกฎ (ACL) ผู้ใช้เปลี่ยนไม่ได้ | Rule-Based Access Control |
| TAC | ตามเวลา/วัน | Time-based Access Control |
| NAC | ระบบบังคับ policy การเข้าเครือข่าย | Network Access Control |
| IdP | ผู้ยืนยันตัวตน (องค์กรเอง) | Identity Provider |
| Geofencing / Geolocation / Geotagging | trigger ตามขอบเขต / ระบุตำแหน่ง / ติดพิกัด | Location-based controls |
| Privileged account | บัญชีสิทธิ์สูง | Elevated, unrestricted account |
| Jump server | gateway ระหว่างผู้ใช้กับ asset สำคัญ (โน้ตในสไลด์) | Gateway to sensitive assets |
| Full Control / Modify / Read & execute / Write / Read | ระดับสิทธิ์ไฟล์/โฟลเดอร์ | File permission levels |
| OAuth | ให้ third-party ใช้ข้อมูลบัญชี (Facebook, Google) | Delegated account standard |
| Password vault | ที่เก็บรหัสผ่านด้วย master password | Credential store |
| KBA | reset รหัสด้วยคำถามส่วนตัว | Knowledge-Based Authentication |
| HMAC | hash + secret key ยืนยันตัวตน/integrity | Hash-based Message Authentication Code |
| Basic authentication | ส่ง username/password ไม่เข้ารหัส | Unencrypted web auth |
| EAP / PAP / CHAP | โปรโตคอลยืนยันตัวตน (PAP = plaintext) | Authentication protocols |
| 802.1X | ยืนยันตัวตนเข้าเครือข่ายผ่าน RADIUS | Port-based network access control |
| Kerberos | ยืนยันตัวตนสองทาง เข้ารหัสแข็งแรง | Mutual authentication protocol |
| Cryptographic hash function | ฟังก์ชันแฮชเพื่อ integrity/authentication | One-way integrity function |
| SHA-256 / SHA-1 / MD5 | ควรใช้ SHA-256+; เลี่ยง SHA-1, MD5 | Hash algorithms |
| PKI | โครงสร้างพื้นฐาน public key/certificates | Public Key Infrastructure |

### เครื่องมือ (Tools) ที่กล่าวถึง
| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| HashiCorp Vault | secrets management: เก็บ tokens, passwords, certificates, keys; encryption as a service (หน้า 33, โน้ตในสไลด์) | ไม่มีคำสั่ง |
| Password vault | เก็บ credentials ด้วยรหัสหลักเดียว (หน้า 33) | ไม่มีคำสั่ง |
| NAC system | บังคับ policy/ประเมิน compliance อุปกรณ์ (หน้า 24–25) | ไม่มีคำสั่ง |
| MD5 checksum (Cisco.com) | ตรวจ integrity ของ software image ที่ดาวน์โหลด (หน้า 35) | ไม่มีคำสั่ง |
| RADIUS / TACACS+ / Kerberos server | authentication servers (หน้า 37) | ไม่มีคำสั่ง |

ไม่มีคำสั่ง CLI ในไฟล์นี้

### จุดที่น่าจะออกสอบ
- แยกประเภท control: physical (guard, mantrap) / logical (encryption, ACL, clipping levels) / administrative (policy, background check) (หน้า 4–6)
- AAA และอุปมาบัตรเครดิต (หน้า 7–8); factor 3 แบบ know/have/are (หน้า 7, 11–13)
- Identification vs Authentication; username คือวิธีที่ใช้มากที่สุด (หน้า 9)
- FIM: cascading effect, ผูก login กับอุปกรณ์, FIM ≠ SSO (หน้า 10)
- Password ≥ 8 ตัวอักษร; physiological vs behavioral biometrics; 2FA เป็นชนิดหนึ่งของ MFA (หน้า 11–14)
- Group membership vs authority-level policy (หน้า 16)
- Zero trust: ทุกจุดตัดสินสิทธิ์ = perimeter; 3 pillars (หน้า 20–21)
- **ตาราง access control models: DAC (เข้มงวดน้อยสุด, เจ้าของกำหนด), MAC (เข้มงวดสุด, label/clearance, ทหาร), RBAC (role, non-discretionary), ABAC (attributes + environment), Rule-based, TAC** (หน้า 23, 39)
- least privilege vs privilege escalation (หน้า 22)
- NAC capabilities และบทบาทใน zero trust (หน้า 24–25)
- Geofencing / geolocation / geotagging (หน้า 28)
- แนวปฏิบัติ privileged accounts (เปลี่ยนรหัสทุก 30/60 วัน, MFA, record sessions) (หน้า 30)
- ระดับ permission โดยเฉพาะ **Modify (สร้างใหม่ไม่ได้) vs Write (สร้างใหม่ได้)** (หน้า 32)
- SSO, OAuth, password vault, KBA (หน้า 33)
- HMAC ทำงานอย่างไร; IPsec ใช้ HMAC (MD5/SHA-1) (หน้า 34–35)
- **ตาราง authentication protocols: PAP = plaintext, CHAP = one-way hash, EAP = server มี certificate, RADIUS = เข้ารหัสเฉพาะ password, TACACS+ = เข้ารหัสทั้งหมด, Kerberos = mutual** (หน้า 37)
- ใช้ SHA-256+ เลี่ยง SHA-1/MD5 (หน้า 38)
