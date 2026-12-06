# Windows OS & Endpoint Protection (Module 07, Module 09)

> ที่มา: สไลด์ Cisco Cybersecurity Essentials 3.0 — เลขหน้าในวงเล็บคือเลขหน้าของไฟล์ PDF
> ข้อความที่ไม่ได้อยู่ในสไลด์ แต่ใส่ไว้ช่วยให้เข้าใจ จะมีป้าย "(อธิบายเพิ่ม)"
> ในสไลด์มีลายมือเขียนภาษาไทยของอาจารย์/ผู้จด (บางส่วนอ่านไม่ออกในไฟล์ข้อความ) จุดไหนที่อ่านออกจะมีป้าย "[โน้ตลายมือในสไลด์]"

---

## Cybersecurity Essentials 3.0-Module07 The Windows Operating System

### ภาพรวม
Module นี้สอนเรื่องระบบปฏิบัติการ Windows ใน 4 หัวข้อ: 7.1 ประวัติ Windows (MS-DOS, เวอร์ชันต่าง ๆ, GUI, ช่องโหว่ของ OS), 7.2 สถาปัตยกรรมและการทำงาน (HAL, User/Kernel mode, File system, ADS, Boot process, Registry), 7.3 การตั้งค่าและการ monitor (Run as Administrator, ผู้ใช้/โดเมน, CLI/PowerShell, WMI, net command, Task Manager, Resource Monitor, Networking, SMB/RDP, Windows Server) และ 7.4 ความปลอดภัยของ Windows (netstat, Event Viewer, Windows Update, Local Security Policy, Windows Defender, Firewall) (หน้า 2)

Module Objective: **Use Windows administrative tools** (หน้า 2)

### เนื้อหาละเอียด

#### 7.1 Windows History

**Disk Operating System (DOS)** (หน้า 4-6)
- คอมพิวเตอร์ยุคแรกไม่มี hard drive / optical drive / flash storage — เก็บข้อมูลด้วย punch cards, paper tape, magnetic tape และแม้แต่ audio cassettes (หน้า 4)
- Floppy disk และ hard disk ต้องมีซอฟต์แวร์ไว้อ่าน เขียน และจัดการข้อมูล **DOS** คือ OS ที่ทำให้อุปกรณ์เก็บข้อมูลอ่าน/เขียนไฟล์ได้ (หน้า 4)
- Microsoft ซื้อ DOS มาแล้วพัฒนาเป็น **MS-DOS** ทำให้คอมพิวเตอร์รู้วิธีเข้าถึง disk drive และโหลดไฟล์ OS จาก disk ได้โดยตรงตอน boot (หน้า 5)
- Windows รุ่นแรก ๆ เป็นแค่ **GUI ที่ทำงานบน MS-DOS** (หน้า 5)
- ลองใช้งานแบบ MS-DOS ได้โดยพิมพ์ `cmd` ใน Windows Search แล้วกด Enter; พิมพ์ `help` ตามด้วยชื่อคำสั่งเพื่อดูวิธีใช้ (หน้า 5)

**ตารางคำสั่ง MS-DOS (หน้า 6)**

| MS-DOS Command | Description |
|---|---|
| `dir` | แสดงรายการไฟล์ทั้งหมดใน directory (folder) ปัจจุบัน |
| `cd directory` | ย้ายไปยัง directory ที่ระบุ |
| `cd ..` | ย้ายขึ้นไป directory ระดับบน |
| `cd \` | ย้ายไป root directory (มักเป็น C:) |
| `copy source destination` | คัดลอกไฟล์ไปที่อื่น |
| `del filename` | ลบไฟล์หนึ่งไฟล์หรือมากกว่า |
| `find` | ค้นหาข้อความในไฟล์ |
| `mkdir directory` | สร้าง directory ใหม่ |
| `ren oldname newname` | เปลี่ยนชื่อไฟล์ |
| `help` | แสดงคำสั่งทั้งหมดพร้อมคำอธิบายสั้น ๆ |
| `help command` | แสดงวิธีใช้แบบละเอียดของคำสั่งที่ระบุ |

**Windows Versions** (หน้า 7-8)
- ตั้งแต่ปี 1993 มี Windows ที่สร้างบน **NT operating system** ออกมามากกว่า 20 รุ่น ส่วนใหญ่ใช้ทั้งในบ้านและธุรกิจเพราะ **file security** ของ file system ที่ NT ใช้ (หน้า 7)
- ตั้งแต่ **Windows XP** เริ่มมีรุ่น **64-bit** (address space 64-bit แทน 32-bit) (หน้า 7)
- โดยทั่วไป 64-bit computer/OS ใช้โปรแกรม 32-bit รุ่นเก่าได้ (**backward-compatible**) แต่โปรแกรม 64-bit **รันบน hardware 32-bit ไม่ได้** (หน้า 7)
- Windows 7 มี 6 editions, Windows 8 มีถึง 5, Windows 10 มี 8 editions (หน้า 7)

| OS | Versions (หน้า 8) |
|---|---|
| Windows 7 | Starter, Home Basic, Home Premium, Professional, Enterprise, Ultimate |
| Windows Server 2008 R2 | Foundation, Standard, Enterprise, Datacenter, Web Server, HPC Server, Itanium-Based Systems |
| Windows Home Server 2011 | None |
| Windows 8 | Windows 8, Windows 8 Pro, Windows 8 Enterprise, Windows RT |
| Windows Server 2012 | Foundation, Essentials, Standard, Datacenter |
| Windows 8.1 | Windows 8.1, Windows 8.1 Pro, Windows 8.1 Enterprise, Windows RT 8.1 |
| Windows Server 2012 R2 | Foundation, Essentials, Standard, Datacenter |
| Windows 10 | Home, Pro, Pro Education, Enterprise, Education, IoT Core, Mobile, Mobile Enterprise |
| Windows Server 2016 | Essentials, Standard, Datacenter, Multipoint Premium Server, Storage Server, Hyper-V Server |
| Windows 11 (2021) | รุ่นหลักล่าสุด ออกแบบ UI ใหม่ และ hardware requirements เข้มงวดขึ้น |

(ที่หัวสไลด์หน้า 8 มีโน้ตลายมือ "Window Pro / Domain Controller / remote")

**Windows GUI** (หน้า 9-10)
- GUI มีพื้นที่หลักเรียกว่า **Desktop** (หน้า 9) และมี **Task Bar** อยู่ด้านล่าง ซึ่งมี Start menu, quick launch icons และ notification area (หน้า 87)
- คลิกขวาที่ icon จะได้ **Context Menu** — มีทั้งสำหรับ icon ใน notification area, quick launch icons, system configuration icons และไฟล์/โฟลเดอร์ (หน้า 10)

**Operating System Vulnerabilities** (หน้า 11-13)
- OS และซอฟต์แวร์มีโค้ดเป็นล้านบรรทัด จึงมีช่องโหว่ (หน้า 11)
- **Vulnerability** = flaw หรือ weakness ที่ attacker ใช้ exploit เพื่อลดความสามารถในการใช้งาน (viability) ของข้อมูลในคอมพิวเตอร์ (หน้า 11)
- Attacker ต้องใช้ technique หรือ tool เพื่อ exploit แล้วทำให้คอมพิวเตอร์ทำงานนอกเหนือการออกแบบ เป้าหมายคือ **ได้สิทธิ์ควบคุมโดยไม่ได้รับอนุญาต, เปลี่ยน permissions, หรือแก้ไข/ขโมยข้อมูล** (หน้า 11)

ข้อแนะนำด้านความปลอดภัยของ Windows (หน้า 12-13):

| Recommendation | Description |
|---|---|
| Virus or malware protection | ค่าเริ่มต้น Windows ใช้ **Windows Defender** (ชุดเครื่องมือป้องกันในตัว) ถ้าปิดไว้ ระบบจะเสี่ยงต่อการโจมตีและ malware มากขึ้น |
| Unknown or unmanaged services | มี services หลายตัวทำงานเบื้องหลัง ต้องแน่ใจว่าทุกตัวระบุได้และปลอดภัย ถ้ามี service ที่ไม่รู้จักรันอยู่ เครื่องอาจถูกโจมตีได้ |
| Encryption | ข้อมูลที่ไม่เข้ารหัสถูกเก็บรวบรวมและใช้ประโยชน์ได้ง่าย สำคัญมากโดยเฉพาะกับ mobile devices |
| Security policy | ต้องตั้งค่าและปฏิบัติตาม security policy ที่ดี การตั้งค่าใน Windows Security Policy หลายตัวช่วยป้องกันการโจมตีได้ |
| Firewall | ค่าเริ่มต้นใช้ **Windows Firewall** จำกัดการสื่อสารกับอุปกรณ์ในเครือข่าย rule เก่าอาจไม่ใช้แล้ว (เช่น port ที่ควรปิดยังเปิดอยู่) ควรตรวจ firewall settings เป็นระยะและลบ rule ที่ไม่ใช้ |
| File and share permissions | ต้องตั้งให้ถูก การให้กลุ่ม **"Everyone" เป็น Full Control** ง่ายแต่ทำให้ทุกคนทำอะไรกับทุกไฟล์ก็ได้ ควรให้ **สิทธิ์น้อยที่สุดที่จำเป็น (minimum necessary permissions)** |
| Weak or no password | หลายคนใช้รหัสผ่านง่ายหรือไม่ใช้เลย ทุกบัญชี โดยเฉพาะ Administrator ต้องใช้ strong password |
| Login as Administrator | ถ้า login เป็น admin โปรแกรมทุกตัวที่รันจะได้สิทธิ์ของบัญชีนั้น ควร login เป็น **Standard User** แล้วใช้รหัส admin เฉพาะงานที่จำเป็น |

#### 7.2 Windows Architecture and Operations

**Hardware Abstraction Layer (HAL)** (หน้า 15-16)
- Windows ต้องติดตั้งได้บน hardware หลายแบบ จึงต้องแยก OS ออกจากความแตกต่างของ hardware (หน้า 15)
- รูปสถาปัตยกรรม (หน้า 15) เรียงจากบนลงล่าง: **Applications → Windows API** (ข้างๆ คือ User-Mode Drivers) → [เส้นแบ่ง user/kernel] → **Other Kernel-Mode Drivers / Operating System Kernel / File System Drivers → Hardware Abstraction Layer → Hardware** [โน้ตลายมือในสไลด์: Windows API = เรียกผ่าน System Call คือ Win32]
- **HAL** = ซอฟต์แวร์ที่จัดการการสื่อสารทั้งหมดระหว่าง hardware กับ kernel (หน้า 16)
- **Kernel** = แกนหลักของ OS ควบคุมทั้งเครื่อง จัดการ input/output requests, memory และ peripherals (หน้า 16)
- บางกรณี kernel ยังสื่อสารกับ hardware โดยตรง จึงไม่ได้แยกจาก HAL ทั้งหมด และ HAL ก็ต้องพึ่ง kernel ในบางฟังก์ชัน (หน้า 16)

**User Mode และ Kernel Mode** (หน้า 17-18)
- CPU ทำงานได้ 2 mode เมื่อติดตั้ง Windows: **user mode** และ **kernel mode** (หน้า 17)
- Application ที่ติดตั้งรันใน **user mode**, โค้ดของ OS รันใน **kernel mode** (หน้า 18)
- โค้ดใน kernel mode เข้าถึง hardware ได้ไม่จำกัด รันคำสั่ง CPU ได้ทุกคำสั่ง อ้างอิง memory address ใดก็ได้โดยตรง และใช้ address space เดียวกัน **ไม่มีการแยก (no isolation)** จาก OS (หน้า 18)
- โค้ดใน user mode ได้ **restricted address space ของตัวเอง** จาก kernel พร้อม process ที่สร้างให้ application นั้นโดยเฉพาะ — เหตุผลหลักคือ **กันไม่ให้ application ไปแก้โค้ด OS ที่กำลังทำงานอยู่** (หน้า 18)

**Windows File Systems** (หน้า 19-21)

| Windows File System | Description (หน้า 19) |
|---|---|
| exFAT | file system แบบง่าย หลาย OS รองรับ; FAT มีข้อจำกัดเรื่องจำนวน partition, ขนาด partition และขนาดไฟล์ จึงไม่ค่อยใช้กับ HDD/SSD แล้ว; มีทั้ง FAT16 และ FAT32 โดย **FAT32 นิยมที่สุด** เพราะข้อจำกัดน้อยกว่า FAT16 มาก |
| Hierarchical File System Plus (HFS+) | ใช้บน **Mac OS X** รองรับชื่อไฟล์ ขนาดไฟล์ และขนาด partition ที่ยาว/ใหญ่กว่าเดิม; Windows ไม่รองรับถ้าไม่มีซอฟต์แวร์พิเศษ แต่ **อ่าน**ข้อมูลจาก HFS+ partition ได้ |
| Extended File System (EXT) | ใช้กับ **Linux-based** computers; Windows ไม่รองรับ แต่อ่านข้อมูลจาก EXT ได้ด้วยซอฟต์แวร์พิเศษ |
| New Technology File System (NTFS) | **ใช้มากที่สุดเวลาติดตั้ง Windows**; Windows และ Linux ทุกเวอร์ชันรองรับ NTFS; Mac OS X **อ่านได้อย่างเดียว** เขียนได้เมื่อติดตั้ง driver พิเศษ |

เหตุผลที่ NTFS ใช้มากที่สุด (หน้า 20):
- รองรับไฟล์และ partition ขนาดใหญ่มาก และเข้ากันได้ดีกับ OS อื่น
- เชื่อถือได้สูง รองรับ recovery features
- รองรับ security features หลายอย่าง

Partition และ Format (หน้า 20):
- ก่อนใช้ storage ต้อง **format** ด้วย file system และก่อน format ต้อง **partition** ก่อน
- Hard drive ถูกแบ่งเป็นส่วน ๆ เรียกว่า **partitions** แต่ละ partition เป็น logical storage unit ที่ format เพื่อเก็บข้อมูลได้

โครงสร้างที่ NTFS formatting สร้างบน disk (หน้า 21):
- **Partition Boot Sector** — 16 sectors แรกของ drive เก็บตำแหน่งของ MFT; 16 sectors สุดท้ายเก็บสำเนาของ boot sector
- **Master File Table (MFT)** — เก็บตำแหน่งของทุกไฟล์และ directory บน partition รวมถึง file attributes เช่น security information และ timestamps
- **System Files** — ไฟล์ซ่อนที่เก็บข้อมูลเกี่ยวกับ volume อื่นและ file attributes
- **File Area** — พื้นที่หลักที่เก็บไฟล์และ directory
- **Note:** การ format ไม่ได้ลบข้อมูลหมดจริง ข้อมูลเก่าอาจกู้คืนได้จาก free space ซึ่งเป็นความเสี่ยง ควรทำ **secure wipe** กับ drive ที่จะนำกลับมาใช้ใหม่ — คือเขียนข้อมูลทับทั้ง drive หลายรอบ

**Alternate Data Streams (ADS)** (หน้า 22-24)
- NTFS เก็บไฟล์เป็นชุดของ attributes (เช่น ชื่อไฟล์, timestamp) ข้อมูลของไฟล์อยู่ใน attribute **`$DATA`** เรียกว่า **data stream** และ NTFS สามารถผูก **ADS** เข้ากับไฟล์ได้ (หน้า 22)
- ไฟล์ที่มี ADS ระบุด้วย **ชื่อไฟล์ + colon** เช่น `Testfile.txt:ADS` (หน้า 22)
- ADS ทำให้ไฟล์มีได้มากกว่า 1 data stream = **ซ่อนไฟล์ไว้ในไฟล์** ได้ โดย **ขนาดและเนื้อหาที่เห็นของไฟล์ไม่เปลี่ยน** (หน้า 22)
- ตัวอย่างคำสั่งในสไลด์ (หน้า 23):
  ```
  C:\ADS> echo "Alternate Data Here" > Testfile.txt:ADS
  C:\ADS> dir                 -> Testfile.txt แสดงขนาด 0 bytes
  C:\ADS> more < Testfile.txt:ADS   -> "Alternate Data Here"
  C:\ADS> dir /r              -> 0 Testfile.txt
                                 24 Testfile.txt:ADS:$DATA
  ```
  และคำสั่งเปิดดู: `notepad testfile.text:ADS:$DATA` (หน้า 23)
- ผลกระทบด้านความปลอดภัยตาม **OWASP** (หน้า 24):
  - **Data Hiding** — ซ่อน executables, scripts หรือข้อมูลสำคัญในไฟล์ที่ดูปกติ ตรวจจับยาก
  - **Malware Persistence** — malware เก็บส่วนประกอบ/config ใน ADS ทำให้อยู่ในระบบได้แม้ลบ executable หลักไปแล้ว
  - **Defense Evasion** — ADS มักไม่ถูก scan โดย antivirus หรือเครื่องมือ forensic ทั่วไป จึงใช้หลบ security controls ได้

**Windows Boot Process** (หน้า 25-28)
- Boot process = สิ่งที่เกิดขึ้นตั้งแต่กดปุ่ม power จนโหลด Windows เสร็จ (หน้า 25)
- ลำดับตามรูป (หน้า 25): BIOS Initialization → MBR → POST → Bootmgr.exe | UEFI Initialization → EFI Files → Bootmgr.exe → **BCD** → (Hibernation? Yes → Winresume.exe → Hiberfil.sys → Logon) / (No → Winload.exe → KMCS → Ntoskrnl.exe → HAL → SMSS → Logon) [โน้ตลายมือในสไลด์: "ควรสลับตำแหน่งกัน" ชี้ที่ MBR กับ POST — คือในรูปควรเป็น POST ก่อน MBR ตามที่ข้อความหน้า 27 อธิบาย]
- Firmware 2 แบบ (หน้า 26):
  - **BIOS (Basic Input-Output System)** — สร้างต้นทศวรรษ 1980 ทำงานแบบเดิมมาตลอด รองรับฟีเจอร์ใหม่ ๆ ได้ยาก
  - **UEFI (Unified Extensible Firmware Interface)** — ออกแบบมาแทน BIOS และรองรับฟีเจอร์ใหม่
- **BIOS boot** (หน้า 27): BIOS initialization — เริ่ม hardware และทำ **POST (power on self-test)** → เจอ system disk แล้ว POST จบ → คำสั่งสุดท้ายของ POST คือหา **MBR (master boot record)** → MBR มีโปรแกรมเล็ก ๆ ที่หาและโหลด OS → BIOS รันโค้ดนี้ OS เริ่มโหลด
- **UEFI boot** (หน้า 27): โหลด EFI program files (`.efi`) ที่อยู่ใน partition พิเศษชื่อ **EFI System Partition (ESP)**
- หลังเจอ Windows installation ที่ถูกต้อง (ทั้ง BIOS/UEFI) (หน้า 28):
  1. รัน **Bootmgr.exe**
  2. Bootmgr.exe อ่าน **Boot Configuration Database (BCD)** — มีโค้ดเพิ่มเติมที่ต้องใช้ start เครื่อง และบอกว่าออกจาก hibernation หรือเป็น cold start
  3. ถ้าออกจาก hibernation → **Winresume.exe** อ่าน **Hiberfil.sys** (สถานะเครื่องตอน hibernate)
  4. ถ้า cold start → โหลด **Winload.exe** ซึ่งสร้างบันทึก hardware configuration ลงใน **registry** (registry = บันทึก settings, options, hardware, software ของเครื่อง)
  5. หลังตรวจ drivers แล้ว Winload.exe รัน **Ntoskrnl.exe** ซึ่ง start Windows kernel และตั้งค่า HAL
  6. **Session Manager Subsystem (SMSS)** อ่าน registry เพื่อสร้าง user environment, start **Winlogon** service และเตรียม desktop ของผู้ใช้ตอน log on

**Windows Startup** (หน้า 29-34)
- Registry 2 จุดที่ใช้ auto-start applications/services (หน้า 29):
  - **HKEY_LOCAL_MACHINE** — เก็บ config ของ Windows รวมถึง services ที่ start ทุกครั้งที่ boot
  - **HKEY_CURRENT_USER** — เก็บข้อมูลของผู้ใช้ที่ login รวมถึง services ที่ start เฉพาะตอน user log on
- ประเภท entry ที่กำหนดว่าอะไรจะ start: **Run, RunOnce, RunServices, RunServicesOnce, Userinit** (หน้า 29)
- เครื่องมือ **Msconfig** เปิดหน้าต่าง **System Configuration** มี 5 tabs: General, Boot, Services, Startup, Tools (หน้า 30)
  - **General** (หน้า 30): เลือก startup ได้ 3 แบบ — **Normal** โหลด drivers/services ทั้งหมด, **Diagnostic** โหลดเฉพาะพื้นฐาน, **Selective** ให้ผู้ใช้เลือกเองว่าจะโหลดอะไร
  - **Boot** (หน้า 31): เลือก OS ที่ติดตั้งไว้เพื่อ start (multi OS) และมีตัวเลือก **Safe boot** ไว้ troubleshoot startup
  - **Services** (หน้า 32): แสดง services ทั้งหมดที่ติดตั้ง เลือกให้ start ตอน startup ได้
  - **Startup** (หน้า 33): เปิด/ปิด apps และ services ที่ start อัตโนมัติ โดยเปิด Task Manager จาก tab นี้
  - **Tools** (หน้า 34): เปิดเครื่องมือ OS ทั่วไปได้โดยตรง

**Windows Shutdown** (หน้า 35)
- ควร shutdown อย่างถูกต้องเสมอ — ไฟล์ที่เปิดค้าง, services ที่ปิดผิดลำดับ, apps ที่ค้าง อาจเสียหายถ้าตัดไฟทันที
- ระหว่าง shutdown จะ **ปิด user mode applications ก่อน แล้วจึงปิด kernel mode processes**
- วิธี shutdown: Start menu power options, คำสั่ง `shutdown` ใน command line, หรือ Ctrl+Alt+Delete แล้วคลิก power icon
- 3 ตัวเลือก: **Shutdown** (ปิดเครื่อง), **Restart** (ปิดแล้วเปิดใหม่), **Hibernate** (บันทึกสถานะเครื่องและ user environment ลงไฟล์ กลับมาทำงานต่อได้เร็วพร้อมไฟล์และโปรแกรมที่เปิดไว้)

**Processes, Threads, and Services** (หน้า 36-37)
- Application ประกอบด้วย process หนึ่งตัวหรือมากกว่า; **process** = โปรแกรมที่กำลังทำงานอยู่ (หน้า 36)
- แต่ละ process มี **thread** อย่างน้อย 1 ตัว; thread = ส่วนของ process ที่ execute ได้ CPU คำนวณบน thread (หน้า 36)
- ตั้งค่า process ได้ที่ **Task Manager → Processes tab** (หน้า 36)
- Threads ของ process เดียวกันอยู่ใน address space เดียวกัน ป้องกันการทำให้ process อื่นเสียหาย; Windows ทำ multitask จึงรันหลาย thread พร้อมกันได้ (หน้า 37)
- **Services** = process บางตัวที่ให้ฟังก์ชันทำงานยาวนาน เช่น wireless หรือการเข้าถึง FTP server (หน้า 37)

**Memory Allocation and Handles** (หน้า 38-39)
- คอมพิวเตอร์เก็บคำสั่งไว้ใน RAM จนกว่า CPU จะประมวลผล (หน้า 38)
- **Virtual address space** ของ process = ชุด virtual address ที่ process ใช้ได้ (หน้า 38)
  - **32-bit Windows: สูงสุด 4 GB ต่อ process**
  - **64-bit Windows: 8 TB ต่อ process**
- แต่ละ user space process รันใน private address space แยกจากกัน; ถ้าต้องเข้าถึง kernel resources ต้องใช้ **process handle** ซึ่งให้สิทธิ์เข้าถึงโดยไม่ต้องเชื่อมต่อ kernel resource โดยตรง (หน้า 38)
- **RAMMap** (Sysinternals) — เครื่องมือดูว่า Windows จัดสรร memory ให้ kernel, processes, drivers, applications อย่างไร (หน้า 39)

**The Windows Registry** (หน้า 40-42)
- Registry = ฐานข้อมูลขนาดใหญ่เก็บข้อมูล hardware, applications, users, system settings รวมถึงการ interact กัน (เช่นไฟล์ที่ app เปิด, property ของ folder/app) (หน้า 40)
- เป็น **hierarchical database**: ระดับบนสุดคือ **hive** → **keys** → **subkeys**; **values** เก็บข้อมูลอยู่ใน keys/subkeys; key ลึกได้ถึง **512 ระดับ** (หน้า 40)

| Registry Hive | Description (หน้า 40) |
|---|---|
| HKEY_CURRENT_USER (HKCU) | ข้อมูลของผู้ใช้ที่ login อยู่ปัจจุบัน |
| HKEY_USERS (HKU) | ข้อมูลของทุก user account บน host |
| HKEY_CLASSES_ROOT (HKCR) | ข้อมูลการลงทะเบียน OLE (object linking and embedding) — OLE ให้ฝัง object จาก app อื่น (เช่น spreadsheet) ลงในเอกสารเดียว (เช่น Word) |
| HKEY_LOCAL_MACHINE (HKLM) | ข้อมูลที่เกี่ยวกับระบบ (system-related) |
| HKEY_CURRENT_CONFIG (HKCC) | ข้อมูล hardware profile ปัจจุบัน |

- **สร้าง hive ใหม่ไม่ได้**; keys/values สร้าง แก้ไข ลบได้โดยบัญชีที่มีสิทธิ์ admin (หน้า 41)
- ใช้ **regedit.exe** แก้ registry — ต้องระวังมาก การแก้เล็กน้อยอาจส่งผลร้ายแรงได้ (หน้า 41)
- ใน regedit: แผงซ้ายใช้นำทาง hive/โครงสร้าง แผงขวาแสดงเนื้อหาของรายการที่เลือก (หน้า 42)
- ชนิดของ value (ตามที่เขียนในสไลด์หน้า 42):
  - **REG_BINARY** — Numbers or Boolean values
  - **REG_DWORD** — Numbers greater than 32 bits or raw data (อธิบายเพิ่ม: ตามเอกสาร Microsoft จริง REG_DWORD คือเลข 32-bit; ข้อสอบน่าจะยึดตามสไลด์)
  - **REG_SZ** — String values
- Registry เก็บข้อมูลเกือบทั้งหมดของ OS และผู้ใช้ จึงต้องไม่ให้ถูก compromise — **malicious applications อาจเพิ่ม registry key เพื่อให้ตัวเอง start ตอนเปิดเครื่อง** (หน้า 42)
- Registry เก็บกิจกรรมประจำวันของผู้ใช้ รวมถึง **ประวัติอุปกรณ์ hardware ที่เคยเชื่อมต่อ: ชื่อ, ผู้ผลิต, serial number** (หน้า 42)
- **Lab** - Exploring Processes, Threads, Handles, and Windows Registry: ใช้ **Process Explorer** ใน **SysInternals Suite** — Part 1: Exploring Processes, Part 2: Exploring Threads and Handles, Part 3: Exploring Windows Registry (หน้า 43)

#### 7.3 Windows Configuration and Monitoring

**Run as Administrator** (หน้า 45-47)
- Best practice: **ไม่ควร log on ด้วย Administrator** หรือบัญชีที่มีสิทธิ์ admin เพราะโปรแกรมที่รันจะได้สิทธิ์ admin ตามไปด้วย และ malware ที่มีสิทธิ์ admin เข้าถึงทุกไฟล์/โฟลเดอร์ได้ (หน้า 45)
- ถ้าจำเป็นต้องใช้สิทธิ์ admin มี 2 วิธี: **Administrator** — คลิกขวาที่คำสั่งใน File Explorer เลือก **Run as Administrator** จาก Context Menu (หน้า 46); **Administrator Command Prompt** — คลิกขวาแล้วเลือก Run as Administrator เช่นกัน (หน้า 47)

**Local Users and Domains** (หน้า 48)
- ครั้งแรกที่เปิดเครื่อง/ติดตั้ง Windows จะให้สร้าง **local user** ซึ่งเก็บ customization, access permissions, file locations ฯลฯ
- Best practice: **ไม่เปิดใช้บัญชี Administrator** และไม่ให้ standard user มีสิทธิ์ admin; **ไม่เปิดใช้บัญชี Guests**
- **Groups** — มีชื่อและชุด permissions; ใส่ user ในกลุ่มแล้ว user ได้สิทธิ์ของกลุ่ม
- **Domain** — network service ที่ users, groups, computers, peripherals และ security settings ถูกเก็บและควบคุมโดย database

**CLI and PowerShell** (หน้า 49-51)
- Windows CLI ใช้รันโปรแกรม, นำทาง file system, จัดการไฟล์/โฟลเดอร์; เปิดโดยค้นหา **cmd.exe** (หน้า 49)
- ข้อควรจำ (หน้า 49):
  - ชื่อไฟล์และ path **ไม่ case-sensitive** โดยค่าเริ่มต้น
  - Storage ได้ drive letter ตามด้วย colon และ backslash (`C:\`) = root ของอุปกรณ์
  - switch ของคำสั่งใช้ **forward slash (`/`)**
  - กด **Tab** เพื่อ auto-complete ชื่อ directory/ไฟล์
  - ใช้ลูกศร **ขึ้น/ลง** เรียกคำสั่งก่อนหน้า (Windows เก็บ history ของ session)
  - เปลี่ยน drive โดยพิมพ์ตัวอักษร drive + colon แล้ว Enter (เช่น `D:`)
- CLI ทำงานร่วมกับ core ของ Windows หรือ GUI ไม่ได้; **PowerShell** ใช้สร้าง script ทำงานอัตโนมัติที่ CLI ปกติทำไม่ได้ (หน้า 50)
- คำสั่งที่ PowerShell รันได้ (หน้า 50):
  - **cmdlets** — ทำ action แล้วส่ง output/object ต่อให้คำสั่งถัดไป
  - **PowerShell scripts** — ไฟล์นามสกุล **`.ps1`**
  - **PowerShell functions** — ชิ้นโค้ดที่อ้างอิงใน script ได้
- Help 4 ระดับ (หน้า 51):
  - `get-help PS command` — help พื้นฐาน
  - `get-help PS command [-examples]` — พื้นฐาน + ตัวอย่าง
  - `get-help PS command [-detailed]` — ละเอียด + ตัวอย่าง
  - `get-help PS command [-full]` — ข้อมูลทั้งหมด + ตัวอย่างเชิงลึก

**Windows Management Instrumentation (WMI)** (หน้า 52-53)
- WMI ใช้ **จัดการเครื่อง remote** — ดึงข้อมูลชิ้นส่วน, สถิติ hardware/software, monitor สุขภาพเครื่อง remote (หน้า 52)
- เปิด: Control Panel → Administrative Tools → **Computer Management** → ขยาย **Services and Applications** → คลิกขวา **WMI Control** → Properties (หน้า 52)
- 4 tabs ของ WMI Control Properties (หน้า 53): **General** (สรุปข้อมูลเครื่องและ WMI), **Backup/Restore** (backup สถิติที่ WMI เก็บด้วยมือ), **Security** (กำหนดว่าใครเข้าถึงสถิติ WMI ใดได้), **Advanced** (กำหนด default namespace ของ WMI)
- ด้านความปลอดภัย: **การโจมตีบางแบบใช้ WMI เชื่อมเครื่อง remote แก้ registry และรันคำสั่ง** — หลบการตรวจจับได้เพราะเป็น traffic ปกติที่อุปกรณ์ security มักเชื่อถือ และคำสั่ง WMI แบบ remote มักไม่ทิ้งหลักฐานบนเครื่องปลายทาง (หน้า 53)

**The net Command** (หน้า 54-55)
- `net` ใช้บริหารและดูแล OS มี subcommands หลายตัว ใช้ร่วมกับ switches ได้ (หน้า 54)

| Command | Description (หน้า 55) |
|---|---|
| `net accounts` | ตั้งข้อกำหนดรหัสผ่านและการ logon ของผู้ใช้ |
| `net session` | แสดงหรือตัด sessions ระหว่างเครื่องนี้กับเครื่องอื่นในเครือข่าย |
| `net share` | สร้าง ลบ หรือจัดการ shared resources |
| `net start` | start network service หรือแสดง network services ที่ทำงานอยู่ |
| `net stop` | หยุด network service |
| `net use` | เชื่อมต่อ ตัด และแสดงข้อมูล shared network resources |
| `net view` | แสดงรายการคอมพิวเตอร์และอุปกรณ์เครือข่ายใน network |

**Task Manager and Resource Monitor** (หน้า 56-60)
- **Task Manager** ให้ข้อมูลซอฟต์แวร์ที่ทำงานและประสิทธิภาพทั่วไปของเครื่อง (หน้า 56)

| Task Manager Tab | Description (หน้า 57-58) |
|---|---|
| Processes | แสดงโปรแกรม/process ที่ทำงาน พร้อม CPU, memory, disk, network ของแต่ละ process; ดู properties หรือ end process ที่ทำงานผิดปกติ/ค้างได้ |
| Performance | ภาพรวมสถิติ CPU, memory, disk, network; คลิกรายการซ้ายเพื่อดูรายละเอียดด้านขวา |
| App history | การใช้ทรัพยากรของ app ตามเวลา ช่วยหา app ที่กินทรัพยากรเกิน; คลิก Options → Show history for all processes เพื่อดูประวัติทุก process ตั้งแต่เปิดเครื่อง |
| Startup | apps/services ที่ start ตอน boot; คลิกขวา → **Disable** เพื่อไม่ให้ start |
| Users | ผู้ใช้ทุกคนที่ log on และทรัพยากรที่ใช้; admin สามารถ disconnect user ได้ |
| Details | คล้าย Processes แต่จัดการได้มากขึ้น: ตั้ง **priority**, ตั้ง **CPU affinity** (เลือก core/CPU), **Analyze wait chain** (ดูว่า process รอ process อื่นอยู่ — ช่วยแยกว่ารอเฉย ๆ หรือค้าง) |
| Services | services ที่โหลดทั้งหมด พร้อม **PID**, คำอธิบายสั้น, สถานะ Running/Stopped; มีปุ่มเปิด **Services console** |

- **Resource Monitor** ใช้เมื่อต้องการข้อมูลการใช้ทรัพยากรที่ละเอียดกว่า ช่วยหาต้นเหตุเมื่อเครื่องทำงานผิดปกติ (หน้า 59-60)

| Resource Monitor Tab | Description (หน้า 60) |
|---|---|
| Overview | การใช้งานทั่วไปของแต่ละทรัพยากร |
| CPU | PID, จำนวน threads, CPU ที่ใช้, CPU เฉลี่ยของแต่ละ process; ขยายดู services ที่พึ่งพา, handles, modules ได้ |
| Memory | สถิติการใช้ memory ของแต่ละ process และภาพรวม RAM ทั้งหมด |
| Disk | process ที่ใช้ disk พร้อมสถิติ read/write และภาพรวมแต่ละ storage device |
| Network | process ที่ใช้เครือข่ายพร้อมสถิติ read/write; **สำคัญที่สุดคือแสดง TCP connections ปัจจุบันและ ports ที่ listening** — ช่วยดูว่ามี process ที่ไม่ได้รับอนุญาตเข้าถึงเครือข่าย/รอรับการเชื่อมต่อ และสื่อสารกับ address ใด |

**Networking** (หน้า 61-65)
- ตั้งค่าและทดสอบเครือข่ายที่ **Network and Sharing Center** — แสดงว่ามี internet หรือไม่ และ network เป็น **private, public, หรือ guest** (หน้า 61)
- **Change adapter settings** → เลือก adapter (ตัวอย่างเปลี่ยน Ethernet ให้รับ IPv4 อัตโนมัติ) (หน้า 62) → คลิกขวา adapter → **Properties** (หน้า 63) → เลือก **Internet Protocol Version 4 (TCP/IPv4)** หรือ **Version 6 (TCP/IPv6)** (หน้า 64)
- **nslookup** ใช้ทดสอบ **DNS** (DNS แปลชื่อ เช่น URL เป็น address) — ตัวอย่าง: `nslookup cisco.com` เพื่อหา address ของ Cisco webserver (หน้า 65)

**Accessing Network Resources** (หน้า 66-67)
- Microsoft ช่วยพัฒนา **Server Message Block (SMB)** protocol สำหรับแชร์ทรัพยากรเครือข่าย — ส่วนใหญ่ใช้เข้าถึงไฟล์บน remote host (หน้า 66)
- ใช้รูปแบบ **Universal Naming Convention (UNC)**: `\\servername\sharename\file` (หน้า 66)
  - servername = server ที่โฮสต์ resource; sharename = root ของโฟลเดอร์บน remote host; file = resource ที่ต้องการ
  - (อธิบายเพิ่ม: ในไฟล์ข้อความ backslash หายไป แสดงเป็น "servernamesharenamefile")
- เชื่อมต่อ share โดยพิมพ์ UNC ใน File Explorer แล้วใส่ credentials (หน้า 67)
- **Remote Desktop Protocol (RDP)** — login เครื่อง remote เพื่อแก้ config, ติดตั้งซอฟต์แวร์, troubleshoot; เปิดโดยค้นหา remote desktop → หน้าต่าง Remote Desktop Connection; **RDP ออกแบบให้ผู้ใช้ remote ควบคุมเครื่องได้ จึงเป็นเป้าหมายตามธรรมชาติของ threat actors** (หน้า 67)

**Windows Server** (หน้า 68)
- Edition ที่ใช้ใน data center เป็นตระกูลผลิตภัณฑ์ที่เริ่มจาก **Windows Server 2003**
- Services ที่ให้:
  - **Network Services** — DNS, DHCP, Terminal services, Network Controller, Hyper-V Network virtualization
  - **File Services** — SMB, NFS, DFS
  - **Web Services** — FTP, HTTP, HTTPS
  - **Management** — Group policy และ Active Directory domain services control

**Labs** (หน้า 69-70)
- Lab - Using Windows PowerShell: Part 1 Access PowerShell console, Part 2 Explore Command Prompt and PowerShell commands, Part 3 Explore cmdlets, Part 4 Explore the netstat command using PowerShell, Part 5 Empty recycle bin using PowerShell (หน้า 69)
- Lab ที่แนะนำให้ทำ (หน้า 70): 7.3.10 Create User Accounts, 7.3.11 Using Windows PowerShell, 7.3.12 Windows Task Manager, 7.3.13 Monitor and Manage System Resources in Windows

#### 7.4 Windows Security

**The netstat Command** (หน้า 72-73)
- Malware มักเปิด communication ports เพื่อรับ/ส่งข้อมูล; `netstat` ใช้หา inbound/outbound connections ที่ไม่ได้รับอนุญาต; ใช้เดี่ยว ๆ จะแสดง **active TCP connections ทั้งหมด** (หน้า 72)
- ถ้าสงสัยว่าโปรแกรมเป็น malware ให้ค้นคว้าความถูกต้อง แล้วปิด process ด้วย **Task Manager** และใช้ malware removal software ทำความสะอาด (หน้า 72)
- เพื่อผูก connection กับ process: เปิด command prompt **แบบ admin** แล้วรัน **`netstat -abno`** (หน้า 72)
- ตัวอย่าง output (หน้า 73): คอลัมน์ Proto / Local Address / Foreign Address / State / PID เช่น `TCP 0.0.0.0:135 ... LISTENING 952 RpcSs [svchost.exe]`, `TCP 0.0.0.0:445 ... LISTENING 4`, `TCP 0.0.0.0:3389 ... LISTENING 1396 TermService [svchost.exe]`, `[LMS.exe]` และบางบรรทัด "Can not obtain ownership information"
- วิเคราะห์ active TCP connections เพื่อหาโปรแกรมน่าสงสัยที่ listen รอ incoming connection → trace ไปที่ Task Manager แล้วยกเลิก; ถ้ามีหลาย process ชื่อเดียวกัน ใช้ **PID**; แสดง PID ใน Task Manager โดย **คลิกขวาที่หัวตาราง แล้วเลือก PID** (หน้า 73)

**Event Viewer** (หน้า 74-75)
- บันทึกประวัติ events ของ **application, security, system** — เป็นเครื่องมือ troubleshoot ที่มีค่า (หน้า 74)
- Event log 2 หมวด: **Windows Logs** และ **Application and Services Logs** (หน้า 75)
- ข้อมูลของ event: **level** (information, warning, error, critical), **date and time**, **source** และ **event ID** (หน้า 75)
- **Security event logs อยู่ใต้ Windows Logs** และใช้ **event IDs** ระบุประเภท event (หน้า 75)

**Windows Update Management** (หน้า 76-77)
- Attacker หาวิธีใหม่เสมอ จึงต้องอัปเดต Windows ด้วย service packs และ security patches ล่าสุด (หน้า 76)
- **Patches** = code updates จากผู้ผลิตเพื่อป้องกัน virus/worm ที่เพิ่งค้นพบไม่ให้โจมตีสำเร็จ (หน้า 76)
- Windows ตรวจ Windows Update website หา high-priority updates เป็นประจำ: **security updates, critical updates, service packs**; หน้า Update status ใช้ check updates ด้วยมือและดู update history (หน้า 77)

**Local Security Policy** (หน้า 78-80)
- **Security policy** = ชุดวัตถุประสงค์ที่ทำให้เครือข่าย ข้อมูล และระบบขององค์กรปลอดภัย เป็นเอกสารที่เปลี่ยนแปลงอยู่เสมอตามเทคโนโลยี ธุรกิจ และความต้องการของพนักงาน (หน้า 78)
- **Active Directory** ตั้งค่าด้วย Domains บน Windows Server; admin ตั้ง **Domain Security Policy** ที่ใช้กับทุกเครื่องใน domain; account policies ถูกตั้งอัตโนมัติเมื่อ login เครื่องที่เป็นสมาชิก domain (หน้า 79)
- **Windows Local Security Policy** ใช้กับ **stand-alone computers ที่ไม่อยู่ใน AD domain** (หน้า 79)
- รายละเอียด (หน้า 80):
  - Password guidelines เป็นส่วนสำคัญของ security policy
  - ใช้ **Account Lockout Policy** ใน Account Policies เพื่อป้องกัน **brute-force login**
  - ควรมีกฎให้ **lock เครื่องเมื่อ screensaver เริ่ม**
  - ถ้า Local Security Policy ทุกเครื่องเหมือนกัน ใช้ **Export Policy**
  - ตั้งค่า **User Rights, Firewall Rules** และจำกัดไฟล์ที่ user/group รันได้ด้วย **AppLocker**

**Windows Defender** (หน้า 81-82)
- Malware ได้แก่ viruses, worms, Trojan horses, keyloggers, spyware, adware — ออกแบบมาเพื่อละเมิดความเป็นส่วนตัว ขโมยข้อมูล ทำลายเครื่อง หรือทำข้อมูลเสียหาย (หน้า 81)

| Antimalware Program | Description (หน้า 81) |
|---|---|
| Antivirus protection | monitor virus ต่อเนื่อง เจอแล้วเตือนผู้ใช้และพยายาม quarantine หรือลบ |
| Adware protection | หาโปรแกรมที่แสดงโฆษณาบนเครื่องต่อเนื่อง |
| Phishing protection | block IP address ของเว็บ phishing ที่รู้จัก และเตือนเว็บน่าสงสัย |
| Spyware protection | scan หา keyloggers และ spyware อื่น |
| Trusted/untrusted sources | เตือนเรื่องโปรแกรมไม่ปลอดภัยที่จะติดตั้ง หรือเว็บไม่ปลอดภัยก่อนเข้า |

- อาจต้องใช้หลายโปรแกรมและ scan หลายรอบจึงลบ malware ได้หมด แต่ **ให้รัน malware protection ทีละโปรแกรมเท่านั้น** (หน้า 81)
- ผู้ให้บริการ เช่น **McAfee, Symantec, Kaspersky**; Windows มี **Windows Defender** ในตัว (virus + spyware protection) **เปิดโดยค่าเริ่มต้น** ให้ real-time protection (หน้า 82)

**Windows Defender Firewall** (หน้า 83-84)
- Firewall ปฏิเสธ traffic แบบเลือกได้ ทำงานโดยเปิด/ปิด ports ของ apps; เปิดเฉพาะ port ที่จำเป็น = **restrictive security policy** — **packet ใดที่ไม่ได้อนุญาตชัดเจนจะถูกปฏิเสธ** (หน้า 83)
- อนุญาตโปรแกรมผ่าน firewall: Control Panel → Systems and Security → Windows Defender Firewall → **Allow an app or feature through Windows Defender Firewall** (หน้า 84)
- ใช้ software firewall ตัวอื่นต้องปิด Windows Firewall ก่อน: **Turn Windows Firewall on or off**; ตั้งค่าเพิ่มเติมที่ **Advanced settings** (หน้า 84)

#### 7.5 Summary (หน้า 87-90)
- MS-DOS เป็น CLI เข้าถึง disk และโหลด OS; Windows สมัยใหม่ควบคุม hardware โดยตรงและรองรับหลาย user process; GUI มี Desktop และ Task Bar (Start menu, quick launch, notification area) (หน้า 87)
- HAL / kernel; NTFS ใช้มากที่สุด (partition boot sector, MFT, system files, file area); 32-bit = 4 GB, 64-bit = สูงสุด 8 TB (หน้า 88)
- ไม่ใช้ admin account, ไม่เปิด Guests; CLI/PowerShell; WMI จัดการ remote; Task Manager / Resource Monitor; Network and Sharing Center; SMB; UNC; Windows Server ใช้ใน data center (หน้า 89)
- Malware เปิด ports; netstat แสดง ports และ processes; Event Viewer; severity levels: information, warning, error, critical (หน้า 90)

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| DOS (Disk Operating System) | OS ที่ทำให้อุปกรณ์เก็บข้อมูลอ่าน/เขียนไฟล์ได้ (หน้า 4) | OS enabling storage devices to read/write files |
| MS-DOS | DOS ที่ Microsoft ซื้อมาพัฒนา เป็น CLI (หน้า 5, 87) | Microsoft's DOS, a command line interface |
| GUI | ส่วนติดต่อผู้ใช้แบบกราฟิก (หน้า 5, 9) | Graphical User Interface |
| CLI | ส่วนติดต่อแบบพิมพ์คำสั่ง (หน้า 49) | Command Line Interface |
| NT | แกน OS ที่ Windows รุ่นใหม่สร้างบนมัน เด่นเรื่อง file security (หน้า 7) | Windows NT operating system base |
| 64-bit / 32-bit | ขนาด address space; 64-bit รันโปรแกรม 32-bit ได้ แต่กลับกันไม่ได้ (หน้า 7) | Address space width |
| Desktop / Task Bar | พื้นที่หลักของ GUI / แถบล่างที่มี Start menu ฯลฯ (หน้า 9, 87) | Main GUI area / bottom bar |
| Context Menu | เมนูที่ได้จากการคลิกขวา (หน้า 10) | Right-click menu |
| Vulnerability | จุดอ่อนที่ถูก exploit ได้ (หน้า 11) | Flaw or weakness exploitable by an attacker |
| Exploit | เทคนิค/เครื่องมือใช้ประโยชน์จากช่องโหว่ (หน้า 11) | Technique or tool to take advantage of a vulnerability |
| Least privilege (minimum necessary permissions) | ให้สิทธิ์น้อยที่สุดที่จำเป็น (หน้า 13) | Minimum permissions needed |
| Standard User | บัญชีผู้ใช้ทั่วไปไม่มีสิทธิ์ admin (หน้า 13) | Non-administrative account |
| HAL (Hardware Abstraction Layer) | ซอฟต์แวร์คั่นกลางระหว่าง hardware กับ kernel (หน้า 16) | Software handling communication between hardware and kernel |
| Kernel | แกน OS ควบคุมทั้งเครื่อง จัดการ I/O, memory, peripherals (หน้า 16) | Core of the OS |
| Windows API | ชั้นที่ application เรียกใช้บริการ OS (รูปหน้า 15) | Interface between applications and OS |
| User mode | mode ที่ app รัน มี address space จำกัดของตัวเอง (หน้า 18) | Restricted mode for applications |
| Kernel mode | mode ที่โค้ด OS รัน เข้าถึง hardware/memory ได้ไม่จำกัด (หน้า 18) | Unrestricted mode for OS code |
| File system | ระบบจัดการไฟล์บน storage (หน้า 19) | Method of organizing data on storage |
| FAT16 / FAT32 / exFAT | file system แบบง่าย FAT32 นิยมกว่า FAT16 (หน้า 19) | Simple file systems |
| HFS+ | file system ของ Mac OS X (หน้า 19) | Hierarchical File System Plus |
| EXT | file system ของ Linux (หน้า 19) | Extended File System |
| NTFS | file system หลักของ Windows (หน้า 19-20) | New Technology File System |
| Partition | ส่วนแบ่งของ hard drive เป็น logical storage unit (หน้า 20) | Logical storage area of a drive |
| Format | การสร้าง file system บน partition (หน้า 20) | Applying a file system |
| Partition Boot Sector | 16 sectors แรก เก็บตำแหน่ง MFT (หน้า 21) | First 16 sectors; locates MFT |
| MFT (Master File Table) | ตารางตำแหน่งไฟล์/directory + attributes (หน้า 21) | Table of all file locations and attributes |
| System Files | ไฟล์ซ่อนเก็บข้อมูล volume/attributes (หน้า 21) | Hidden metadata files |
| File Area | พื้นที่เก็บไฟล์หลัก (หน้า 21) | Main storage area |
| Secure wipe | เขียนทับทั้ง drive หลายรอบ (หน้า 21) | Overwriting the whole drive multiple times |
| $DATA / Data stream | attribute ที่เก็บข้อมูลของไฟล์ (หน้า 22) | Attribute holding file content |
| ADS (Alternate Data Streams) | stream ข้อมูลเพิ่มที่ผูกกับไฟล์ ใช้ซ่อนข้อมูลได้ (หน้า 22) | Extra data streams attached to an NTFS file |
| OWASP | องค์กรที่ระบุความเสี่ยง ADS (หน้า 24) | Open Web Application Security Project (อธิบายเพิ่ม: ชื่อเต็ม) |
| Data Hiding / Malware Persistence / Defense Evasion | ความเสี่ยงของ ADS 3 ข้อ (หน้า 24) | ADS security implications |
| BIOS | firmware แบบเก่า (ต้น 1980s) (หน้า 26) | Basic Input-Output System |
| UEFI | firmware ใหม่ที่มาแทน BIOS (หน้า 26) | Unified Extensible Firmware Interface |
| POST | การทดสอบ hardware ตอนเปิดเครื่อง (หน้า 27) | Power On Self-Test |
| MBR | เรคคอร์ดที่มีโปรแกรมหาและโหลด OS (หน้า 27) | Master Boot Record |
| ESP | partition พิเศษเก็บไฟล์ .efi (หน้า 27) | EFI System Partition |
| Bootmgr.exe | boot manager อ่าน BCD (หน้า 28) | Windows Boot Manager |
| BCD | ฐานข้อมูล config การ boot บอก hibernation/cold start (หน้า 28) | Boot Configuration Database |
| Winresume.exe / Hiberfil.sys | ใช้กลับจาก hibernation / ไฟล์สถานะเครื่อง (หน้า 28) | Resume loader / hibernation file |
| Winload.exe | loader ตอน cold start บันทึก hardware ลง registry (หน้า 28) | OS loader |
| Ntoskrnl.exe | เริ่ม Windows kernel และ HAL (หน้า 28) | NT kernel executable |
| KMCS | ขั้นตอนในรูป boot ระหว่าง Winload.exe กับ Ntoskrnl.exe (หน้า 25) | (อธิบายเพิ่ม: Kernel Mode Code Signing — ไม่ได้อธิบายในสไลด์) |
| SMSS | สร้าง user environment, start Winlogon (หน้า 28) | Session Manager Subsystem |
| Winlogon | service จัดการ logon (หน้า 28) | Logon service |
| Cold start | เปิดเครื่องจากสถานะปิด (หน้า 28) | Boot from powered-off state |
| Hibernate | บันทึกสถานะลงไฟล์แล้วปิด (หน้า 35) | Save state to file and power off |
| Run / RunOnce / RunServices / RunServicesOnce / Userinit | ประเภท registry entry สำหรับ auto-start (หน้า 29) | Registry autostart entry types |
| Safe boot | โหมด boot สำหรับ troubleshoot (หน้า 31) | Troubleshooting boot mode |
| Normal / Diagnostic / Selective startup | 3 ชนิด startup ใน msconfig (หน้า 30) | Msconfig startup types |
| Process | โปรแกรมที่กำลังทำงาน (หน้า 36) | Program currently executing |
| Thread | ส่วนของ process ที่ execute ได้ (หน้า 36) | Executable unit of a process |
| Service | process ที่ให้ฟังก์ชันทำงานยาวนาน (หน้า 37) | Long-running background process |
| Virtual address space | ชุด virtual address ที่ process ใช้ได้ (หน้า 38) | Addresses a process can use |
| Process handle | ตัวกลางให้ user process เข้าถึง kernel resource (หน้า 38) | Indirect access to kernel resources |
| Registry | ฐานข้อมูลแบบลำดับชั้นเก็บ config ของ Windows (หน้า 40) | Hierarchical configuration database |
| Hive / Key / Subkey / Value | ระดับของ registry (หน้า 40) | Registry hierarchy levels |
| HKCU / HKU / HKCR / HKLM / HKCC | 5 hives หลัก (หน้า 40) | Registry hives |
| OLE | การฝัง object จาก app อื่น (หน้า 40) | Object Linking and Embedding |
| REG_BINARY / REG_DWORD / REG_SZ | ชนิด value ใน registry (หน้า 42) | Registry value types |
| Local user | บัญชีผู้ใช้บนเครื่อง (หน้า 48) | Account on the local machine |
| Group | กลุ่มผู้ใช้ที่มีชุด permissions (หน้า 48) | Named set of permissions for users |
| Domain | network service เก็บ/ควบคุม users, groups, security settings ด้วย database (หน้า 48) | Centrally managed network of resources |
| cmdlet | คำสั่ง PowerShell ส่ง output/object ต่อได้ (หน้า 50) | PowerShell command |
| .ps1 | นามสกุลไฟล์ PowerShell script (หน้า 50) | PowerShell script extension |
| WMI | จัดการ/monitor เครื่อง remote (หน้า 52) | Windows Management Instrumentation |
| Namespace (WMI) | ตั้งใน Advanced tab (หน้า 53) | WMI default namespace |
| PID | หมายเลข process (หน้า 58, 73) | Process ID |
| CPU affinity | กำหนด core/CPU ที่โปรแกรมใช้ (หน้า 58) | Binding a process to CPUs |
| Analyze wait chain | ดูว่า process รอ process อื่น (หน้า 58) | Shows process dependencies/waits |
| DNS | แปลชื่อเป็น address (หน้า 65) | Domain Name System |
| SMB | protocol แชร์ไฟล์/ทรัพยากร (หน้า 66) | Server Message Block |
| UNC | รูปแบบ `\\server\share\file` (หน้า 66) | Universal Naming Convention |
| RDP | ควบคุมเครื่อง remote (หน้า 67) | Remote Desktop Protocol |
| Windows Server | edition สำหรับ data center (หน้า 68) | Server edition of Windows |
| DHCP / NFS / DFS / Hyper-V | services ของ Windows Server (หน้า 68) | Server services |
| Active Directory (AD) | บริการ domain บน Windows Server (หน้า 68, 79) | Directory/domain service |
| Group Policy | การจัดการนโยบายส่วนกลาง (หน้า 68) | Centralized policy management |
| Event Viewer / Event ID | บันทึก events / หมายเลขประเภท event (หน้า 74-75) | Log viewer / event type identifier |
| Event level | information, warning, error, critical (หน้า 75) | Severity level |
| Patch | code update ป้องกันการโจมตีใหม่ (หน้า 76) | Code update fixing vulnerabilities |
| Service pack | ชุดอัปเดตรวม (หน้า 76-77) | Bundle of updates |
| Security policy | ชุดวัตถุประสงค์ด้านความปลอดภัยขององค์กร (หน้า 78) | Set of security objectives |
| Domain Security Policy | policy ที่ใช้กับทุกเครื่องใน domain (หน้า 79) | Policy for domain-joined computers |
| Local Security Policy | policy สำหรับเครื่อง stand-alone (หน้า 79) | Policy for non-domain computers |
| Account Lockout Policy | ล็อกบัญชีป้องกัน brute-force (หน้า 80) | Lockout after failed logins |
| Brute-force | การเดารหัสผ่านซ้ำ ๆ (หน้า 80) | Repeated password guessing |
| AppLocker | จำกัดไฟล์ที่ user/group รันได้ (หน้า 80) | Application execution control |
| Malware | ซอฟต์แวร์ประสงค์ร้าย (หน้า 81) | Malicious software |
| Virus / Worm / Trojan horse / Keylogger / Spyware / Adware | ชนิด malware (หน้า 81) | Malware types |
| Quarantine | กักไฟล์ติดเชื้อ (หน้า 81) | Isolate infected file |
| Phishing | เว็บหลอกลวง (หน้า 81) | Fraudulent sites |
| Real-time protection | ป้องกันตลอดเวลา (หน้า 82) | Continuous protection |
| Firewall | ปฏิเสธ traffic แบบเลือก (หน้า 83) | Selectively denies traffic |
| Restrictive security policy | เปิดเฉพาะ port ที่จำเป็น ที่ไม่อนุญาตถูกปฏิเสธ (หน้า 83) | Deny all not explicitly permitted |

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| cmd.exe (Command Prompt) | CLI รันโปรแกรม/จัดการไฟล์ (หน้า 5, 49) | พิมพ์ `cmd` ใน Windows Search; คำสั่ง `dir`, `cd`, `cd ..`, `cd \`, `copy`, `del`, `find`, `mkdir`, `ren`, `help`, `help command` (หน้า 6) |
| `echo` / `more` / `dir /r` | สร้าง/อ่าน/แสดง ADS (หน้า 23) | `echo "Alternate Data Here" > Testfile.txt:ADS`, `more < Testfile.txt:ADS`, `dir /r` |
| notepad | เปิดดู ADS (หน้า 23) | `notepad testfile.text:ADS:$DATA` |
| Msconfig (System Configuration) | ตั้งค่า startup/boot/services (หน้า 30-34) | tabs: General, Boot, Services, Startup, Tools |
| `shutdown` | ปิดเครื่องจาก command line (หน้า 35) | `shutdown`; หรือ Ctrl+Alt+Delete → power icon |
| Task Manager | ดู/จัดการ processes, performance, startup, users, details, services (หน้า 36, 56-58, 72-73) | คลิกขวาหัวตาราง → เลือก PID; Startup → Disable; Options → Show history for all processes |
| RAMMap (Sysinternals) | ดูการจัดสรร memory (หน้า 39) | learn.microsoft.com/en-us/sysinternals/downloads/rammap |
| regedit.exe | แก้ไข registry (หน้า 41-42) | แผงซ้ายนำทาง hive, แผงขวาแสดงค่า |
| Process Explorer (SysInternals Suite) | สำรวจ processes, threads, handles (หน้า 43) | Lab หน้า 43 |
| Run as Administrator | รันด้วยสิทธิ์ admin (หน้า 46-47) | คลิกขวาใน File Explorer → Run as Administrator |
| PowerShell | script อัตโนมัติ, cmdlets (หน้า 50-51, 69) | ไฟล์ `.ps1`; `get-help PS command [-examples] / [-detailed] / [-full]` |
| WMI Control (Computer Management) | จัดการเครื่อง remote (หน้า 52-53) | Control Panel → Administrative Tools → Computer Management → Services and Applications → WMI Control → Properties |
| `net` | บริหาร OS/network services (หน้า 54-55) | `net accounts`, `net session`, `net share`, `net start`, `net stop`, `net use`, `net view` |
| Resource Monitor | ข้อมูลทรัพยากรละเอียด, TCP connections, listening ports (หน้า 59-60) | tabs: Overview, CPU, Memory, Disk, Network |
| Services console | จัดการ services (หน้า 58) | ปุ่มใน Task Manager → Services tab |
| Network and Sharing Center | ตั้งค่า/ทดสอบเครือข่าย (หน้า 61-64) | Change adapter settings → Properties → TCP/IPv4 หรือ TCP/IPv6 |
| `nslookup` | ทดสอบ DNS (หน้า 65) | `nslookup cisco.com` |
| File Explorer + UNC | เชื่อมต่อ SMB share (หน้า 66-67) | `\\servername\sharename\file` |
| Remote Desktop Connection | RDP เข้าเครื่อง remote (หน้า 67) | ค้นหา remote desktop |
| `netstat` | ดู active TCP connections/ports, ผูกกับ process (หน้า 72-73) | `netstat`, `netstat -abno` (ต้องเปิด cmd แบบ admin) |
| Event Viewer | ดู log application/security/system (หน้า 74-75) | Windows Logs, Application and Services Logs |
| Windows Update | ติดตั้ง updates/patches (หน้า 77) | Update status → check updates, update history |
| Local Security Policy | ตั้ง policy เครื่อง stand-alone (หน้า 79-80) | Account Lockout Policy, Export Policy, User Rights, Firewall Rules |
| AppLocker | จำกัดโปรแกรมที่รันได้ (หน้า 80) | ใน Local Security Policy |
| Windows Defender | antivirus/antispyware ในตัว เปิดโดย default (หน้า 12, 82) | — |
| McAfee, Symantec, Kaspersky | malware protection ของบริษัท security (หน้า 82) | — |
| Windows Defender Firewall | host firewall ของ Windows (หน้า 12, 83-84) | Allow an app or feature through Windows Defender Firewall; Turn Windows Firewall on or off; Advanced settings |

### จุดที่น่าจะออกสอบ
- ตารางคำสั่ง MS-DOS (`cd ..` vs `cd \`, `ren`, `del`, `mkdir`) (หน้า 6)
- 64-bit รันโปรแกรม 32-bit ได้ แต่โปรแกรม 64-bit รันบน hardware 32-bit ไม่ได้; 64-bit เริ่มตั้งแต่ Windows XP (หน้า 7)
- ข้อแนะนำความปลอดภัย: ไม่ให้ Everyone Full Control, least privilege, login เป็น Standard User (หน้า 12-13)
- HAL ทำอะไร, kernel ทำอะไร; ลำดับชั้นในรูปสถาปัตยกรรม (หน้า 15-16)
- User mode vs Kernel mode — ใครรันที่ไหน, isolation, เหตุผลที่แยก (หน้า 18)
- เปรียบเทียบ file systems: FAT32/exFAT, HFS+ (Mac), EXT (Linux), NTFS (Mac อ่านได้อย่างเดียว) (หน้า 19)
- โครงสร้าง NTFS: Partition Boot Sector (16 sectors แรก/สำเนา 16 สุดท้าย), MFT, System Files, File Area; secure wipe (หน้า 21)
- ADS: รูปแบบ `file.txt:ADS`, คำสั่ง `dir /r`, ความเสี่ยง 3 ข้อ (Data Hiding, Malware Persistence, Defense Evasion) (หน้า 22-24)
- ลำดับ boot: BIOS → POST → MBR / UEFI → ESP (.efi) → Bootmgr.exe → BCD → Winresume.exe+Hiberfil.sys หรือ Winload.exe → Ntoskrnl.exe → HAL → SMSS → Winlogon (หน้า 25-28)
- Registry autostart: HKLM vs HKCU และประเภท Run, RunOnce, RunServices, RunServicesOnce, Userinit (หน้า 29)
- Msconfig 5 tabs และ startup 3 แบบ (Normal/Diagnostic/Selective) (หน้า 30-34)
- Shutdown: ปิด user mode ก่อน kernel mode; Shutdown/Restart/Hibernate (หน้า 35)
- Process vs Thread vs Service (หน้า 36-37)
- Virtual address space 32-bit = 4 GB, 64-bit = 8 TB; process handle (หน้า 38)
- Registry 5 hives และหน้าที่, ลึก 512 ระดับ, สร้าง hive ใหม่ไม่ได้, ชนิด value (หน้า 40-42)
- PowerShell: cmdlets/scripts (.ps1)/functions และ get-help 4 ระดับ (หน้า 50-51)
- WMI: ใช้ทำอะไร, 4 tabs, ทำไม attacker ชอบใช้ (หน้า 52-53)
- ตาราง net commands (หน้า 55)
- Task Manager tabs (Details: priority, CPU affinity, Analyze wait chain) และ Resource Monitor Network tab (หน้า 57-60)
- SMB, UNC format, RDP เป็นเป้าหมายของ threat actors (หน้า 66-67)
- Windows Server services 4 กลุ่ม (หน้า 68)
- `netstat -abno` ต้องรันแบบ admin; ใช้ PID แยก process ชื่อซ้ำ (หน้า 72-73)
- Event Viewer: 2 หมวด log, 4 levels, security logs อยู่ใน Windows Logs (หน้า 75)
- Domain Security Policy vs Local Security Policy, Account Lockout Policy, AppLocker (หน้า 79-80)
- ชนิด antimalware program; รันทีละโปรแกรม; firewall แบบ restrictive (หน้า 81-83)

---

## Cybersecurity Essentials 3.0-Module09 System and Endpoint Protection

### ภาพรวม
Module นี้ว่าด้วยการป้องกันระบบและ endpoint แบ่งเป็น 4 หัวข้อ: 9.1 Defending Systems and Devices (OS hardening, patch management, host-based solutions เช่น HIDS/HIPS/EDR/DLP/NGFW, host encryption, boot integrity, Apple security, physical protection), 9.2 Antimalware Protection (endpoint threats, host-based และ network-based malware protection), 9.3 Host-Based Intrusion Prevention (host-based firewalls, HIDS) และ 9.4 Application Security (attack surface, block/allow list, sandboxing)

### เนื้อหาละเอียด

#### 9.1 Defending Systems and Devices

**Operating System Security** (หน้า 3)
- องค์กรต้องทำอะไรเพื่อ **harden** OS และรักษาความปลอดภัย?
- Administrator ที่ดีจะ:
  - ตั้งค่า OS ป้องกันภัยจากภายนอก
  - ลบโปรแกรมและ services ที่ไม่จำเป็น
  - ติดตั้ง security patches และ updates อย่างทันเวลา เพื่อแก้ข้อผิดพลาดและลดความเสี่ยง
- องค์กรควร:
  - มีแนวทางเป็นระบบในการจัดการ system updates
  - กำหนดขั้นตอนการติดตามข้อมูลด้านความปลอดภัย
  - ประเมินว่า update นั้นใช้ได้กับระบบหรือไม่ (applicability)
  - วางแผนการติดตั้ง application updates และ patches
  - ติดตั้ง updates ตามแผนที่มีเอกสาร
- **Baseline**: อีกวิธีสำคัญคือระบุช่องโหว่ที่อาจมี — สร้าง baseline ไว้เปรียบเทียบประสิทธิภาพของระบบกับค่าที่คาดหวัง

**Points to Remember** (หน้า 4)
- **Rogue antivirus products** — โผล่ขณะท่องเว็บ เป็นโฆษณา/popup ที่ดูเหมือนคำเตือนของ Windows คลิกตรงไหนในหน้าต่างก็อาจดาวน์โหลดและติดตั้ง malware
- **Fileless attacks ตรวจจับและลบยาก** — fileless malware ใช้โปรแกรมที่ถูกต้องตามกฎหมายติดเชื้อเครื่อง ใช้ scripting languages เช่น **Windows PowerShell** (โน้ตท้ายสไลด์: "Fileless attack: attacker modify the OS native tools to serve their purposes.")
- **Scripts ก็เป็น malware ได้** — Python, Bash (command-line language ของ macOS และ Linux ส่วนใหญ่), VBA (ใช้ใน Microsoft macros)
- **ลบซอฟต์แวร์ที่ไม่ได้รับอนุมัติเสมอ** — unapproved/non-compliant software อาจรบกวนซอฟต์แวร์หรือ network services ขององค์กร ต้องลบทันที

**Patch Management** (หน้า 5-6)
- ติดตั้ง patches สม่ำเสมอเพื่อนำหน้า cybercriminals; **patches** = code updates ที่ป้องกัน virus, worm, หรือ malware ใหม่ไม่ให้โจมตีสำเร็จ (หน้า 5)
- OS เช่น Windows ตรวจ updates เป็นประจำ (หน้า 5)
- Best practice: **ทดสอบ patch ก่อน deploy** ทั่วองค์กร (หน้า 5)
- **Patch management tool** ใช้จัดการ patches ภายในองค์กรแทนการใช้ online update service ของ vendor (หน้า 5)
- **Automated patch service** ให้ admin ควบคุมได้มากขึ้น ประโยชน์ (หน้า 6):
  - Admin approve หรือ decline updates ได้
  - Admin บังคับ update ในวันที่กำหนดได้
  - Admin ได้รายงานว่าแต่ละระบบต้องการ update อะไร
  - แต่ละเครื่องไม่ต้องเชื่อมต่อ vendor เอง แต่รับ verified update จาก **local server**
  - **ผู้ใช้ปิดหรือเลี่ยง update ไม่ได้**
- ต้องอัปเดต **third-party applications** ด้วย เช่น Adobe Acrobat, Java, Chrome (หน้า 6)
- Patch management แบบ proactive ช่วยป้องกัน ransomware และภัยอื่น (หน้า 6)

**Endpoint Security — Host-based solution options** (หน้า 7)
- **Host-based firewall** — รันบนอุปกรณ์ จำกัด network activity ขาเข้า/ขาออกของอุปกรณ์นั้น
- **HIDS (Host-intrusion detection system)** — ซอฟต์แวร์บนอุปกรณ์/server เฝ้าดูกิจกรรมน่าสงสัยและตรวจจับ malicious requests
- **HIPS (Host-intrusion prevention system)** — ซอฟต์แวร์เฝ้าดูอุปกรณ์หา known attacks และ anomalies (ความผิดปกติของ bandwidth, protocols, ports) หรือหา red flags จากการประเมิน protocol จริงใน packets
- **EDR (Endpoint detection and response)** — โซลูชันรวมที่ monitor, เก็บ, วิเคราะห์ข้อมูลจาก endpoint ต่อเนื่อง และ **ตอบสนอง** ต่อภัยที่พบ
- **DLP (Data loss prevention)** — วิธีรวมศูนย์ทำให้ข้อมูลสำคัญไม่สูญหาย ไม่ถูกใช้ผิด หรือถูกเข้าถึงโดยผู้ไม่ได้รับอนุญาต
- **NGFW (Next-generation firewall)** — อุปกรณ์ network security ที่รวม traditional firewall กับฟังก์ชันกรองอื่น ๆ

**Intrusion Detection System** (หน้า 8)
- **HIDS** — ติดตั้งแยกบนแต่ละ host รับผิดชอบตรวจจับภัยของ host นั้นเท่านั้น
- **NIDS (Network Intrusion Detection System)** — ตรวจจับกิจกรรมอันตรายใน **ทั้งเครือข่าย** ไม่ขึ้นกับ host ใด
- **Snort** — IDS แบบ open-source ที่ใช้มากที่สุดตัวหนึ่ง พัฒนาในปี **1998**

**IDS Detection Modes** (หน้า 9)
- **Signature-Based IDS** (หรือ **Misuse-Based IDS**) — ชนิดที่พบมากที่สุด เปรียบเทียบ traffic กับฐานข้อมูล **known attack signatures**
- **Anomaly-Based IDS** — สร้าง **baseline** ของพฤติกรรมเครือข่ายปกติ แล้ว flag กิจกรรมที่เบี่ยงเบนมากเป็น anomaly
- **Hybrid IDS** — รวมทั้งสองแบบ: signature-based หา known attacks อย่างมีประสิทธิภาพ + anomaly-based หาภัยใหม่/ไม่รู้จัก

**Endpoint Detection and Response (EDR)** (หน้า 10 — สไลด์เป็นรูปภาพ อ้างอิง paloaltonetworks.com)
- **EDR Operational Flow** (วงจร): Data Collection → Analysis & Detection → Investigation → Automated Response → (วนกลับ)
- **Key EDR Capabilities**:

| Capability | Description |
|---|---|
| Continuous Monitoring | เฝ้าดูกิจกรรมของ endpoint ตลอดเวลาหาพฤติกรรมน่าสงสัย |
| Data Recording | บันทึก endpoint events ที่เกี่ยวข้องไว้วิเคราะห์ย้อนหลังและทำ forensics |
| Behavioral Analytics | ใช้ machine learning หารูปแบบผิดปกติที่บ่งชี้ภัย |
| Threat Hunting | ให้ security analysts ค้นหาภัยที่ซ่อนอยู่เชิงรุก |
| Automated Response | แยก (isolate) endpoint, terminate processes, หรือ quarantine ไฟล์อัตโนมัติเพื่อควบคุมภัย |

**DLP — Types of DLP** (หน้า 11; หัวสไลด์สะกดว่า "DPL")
1. **Network DLP** — monitor กิจกรรมและ traffic ทั้ง on-premises และ cloud ติดตาม email, messaging, file transfers เพื่อป้องกันการแชร์ข้อมูลโดยไม่ได้รับอนุญาต
2. **Endpoint DLP** — monitor ทุก endpoint (servers, cloud repositories, computers, mobile devices ฯลฯ) ป้องกันข้อมูลสูญหาย/ถูกใช้ผิด
3. **Cloud DLP** — สำหรับองค์กรที่เก็บข้อมูลบน cloud: scan และ **encrypt ข้อมูลสำคัญก่อนเก็บบน cloud** และติดตาม cloud applications/users ที่ได้รับอนุญาต

**Host Encryption** (หน้า 12)
- **EFS (Encrypting File System)** ของ Windows — เข้ารหัส files, folders, หรือทั้ง hard drive
- **FDE (Full disk encryption)** — เข้ารหัสทั้ง drive รวม temporary files และ memory
- Windows ใช้ **BitLocker** สำหรับ FDE — ต้องเปิด **TPM (Trusted Platform Module)** ใน BIOS
- **TPM** = ชิปพิเศษบน motherboard เก็บข้อมูลของ host เช่น encryption keys, digital certificates, passwords
- **BitLocker To Go** — เข้ารหัส **removable drives** **ไม่ใช้ TPM** แต่ต้องใช้ **password** ในการถอดรหัส

**Boot Integrity** (หน้า 13)
- Attacker โจมตีได้แม้ช่วงสั้น ๆ ตอนเครื่องกำลัง start จึงต้องปลอดภัยตอน boot
- **Boot integrity** = ทำให้มั่นใจว่าระบบเชื่อถือได้และไม่ถูกแก้ไขระหว่าง OS โหลด
- **Firmware** (คำสั่งพื้นฐานของคอมพิวเตอร์) เก็บบนชิปหน่วยความจำเล็ก ๆ บน motherboard; **BIOS** คือโปรแกรมแรกที่รันตอนเปิดเครื่อง
- **UEFI** — BIOS รุ่นใหม่ กำหนด standard interface ระหว่าง OS, firmware และอุปกรณ์ภายนอก
- **Secure Boot** — มาตรฐานความปลอดภัยให้อุปกรณ์ boot ด้วย **trusted software**
- **Measured Boot** — ตรวจสอบ (validation) **แข็งแรงกว่า Secure Boot**

**Apple System Security Features** (หน้า 14-15)
- Windows และ Linux มี security features ป้องกัน endpoint; Apple ก็มีทั้ง hardware และ macOS security features (หน้า 14)
- **Security-focused hardware** — CPU พิเศษ, boot, และ **AES encryption engine** เฉพาะ (หน้า 14)
- **Encrypted storage** — **Apple Data Protection** และ **FileVault** ใช้ hardware AES engine (หน้า 14)
- **Secure boot** — **Boot ROM** ปกป้อง hardware ระดับล่าง ให้รันเฉพาะ Apple OS แท้ที่ไม่ถูกแก้ไข (หน้า 14)
- **Secure biometric data** — ประมวลผลใน security hardware แยกจาก OS และ apps รวมถึง malware (หน้า 15)
- **Find My Mac** — ตามหาเครื่องที่หาย/ถูกขโมย, ล็อกเครื่องและลบข้อมูลจากระยะไกล (หน้า 15)
- **XProtect** — antimalware แบบ **signature-based** ป้องกันการรัน malware แจ้งเตือนและให้ลบไฟล์ (หน้า 15)
- **MRT (Malware Removal Tool)** — ตรวจจับและลบ malware ที่ติดอยู่แล้วเมื่อ Apple อัปเดต detection rules อัตโนมัติ และ monitor ตอน restart และ user login (หน้า 15)
- **Gatekeeper** — อนุญาตให้ติดตั้งเฉพาะซอฟต์แวร์ที่ **digitally-signed** จาก developer ที่ Apple **notarized** (หน้า 15)

**Physical Protection of Devices** (หน้า 16)
- **Computer Equipment**: ใช้ **cable locks**, ล็อกห้อง telecommunication, ใช้ **security cages (Faraday cages)** กั้นสนามแม่เหล็กไฟฟ้า
- **Door locks**: **standard keyed entry lock** พบมากที่สุดแต่งัดง่าย; เพิ่ม **deadbolt lock** เพื่อความปลอดภัย; **cipher lock** ใช้กดปุ่มตามลำดับเพื่อเปิด
- **RFID (Radio frequency identification)**: ใช้คลื่นวิทยุระบุและติดตามวัตถุ; RFID tags เล็ก ใช้พลังงานน้อย มี integrated circuit ต่อกับ antenna ติดกับของที่ต้องการติดตามได้

#### 9.2 Antimalware Protection

**Endpoint Threats** (หน้า 18-19)
- **Endpoints** = host ในเครือข่ายที่เข้าถึงหรือถูกเข้าถึงโดย host อื่นได้ รวมถึงคอมพิวเตอร์และ servers (หน้า 18)
- เหตุผลที่ malware ยังเป็นปัญหาใหญ่ (หน้า 18):
  - ตาม Cybersecurity Ventures ภายในปี 2021 จะมีองค์กรใหม่ตกเป็นเหยื่อ ransomware **ทุก 11 วินาที**
  - Ransomware ทำให้เศรษฐกิจโลกเสียหาย **$6 trillion ต่อปี** ภายในปี 2021
  - ปี 2018 พบความพยายามขโมยทรัพยากรระบบด้วย **crypto jacking** malware **8 ล้านครั้ง**
  - ปี 2016 ถึงต้นปี 2017 spam ทั่วโลกเพิ่มขึ้นมาก — **8 ถึง 10 เปอร์เซ็นต์ของ spam อาจเป็นอันตราย**
  - ปี 2020 คาดว่าการโจมตีเฉลี่ยต่ออุปกรณ์ **macOS** จะเพิ่มจาก **4.8 (2018) เป็น 14.2 (2020)**
  - malware ทั่วไปหลายชนิดเปลี่ยนคุณลักษณะได้ภายใน **น้อยกว่า 24 ชั่วโมง** เพื่อหลบการตรวจจับ
- หน้า 19 เป็นรูปกราฟประกอบ (ไม่มีข้อความเพิ่มเติม)

**Endpoint Security** (หน้า 20-22)
- สื่อมักรายงานการโจมตีเครือข่ายจากภายนอก เช่น (หน้า 20):
  - **DoS** attacks ทำให้การเข้าถึงสาธารณะช้าลงหรือหยุด
  - เจาะ web server เพื่อ **deface** หน้าเว็บ
  - เจาะ data servers และ hosts เพื่อขโมยข้อมูลลับ
- ต้องใช้อุปกรณ์ network security ป้องกัน perimeter เช่น **hardened router ที่ให้บริการ VPN, NGFW, IPS appliance, AAA services server** (หน้า 20)
- **การโจมตีจำนวนมากมาจากภายในเครือข่าย** การป้องกัน internal LAN จึงสำคัญเกือบเท่ากับ perimeter (หน้า 21)
- 2 องค์ประกอบของ LAN ที่ต้องป้องกัน (หน้า 21):
  - **Endpoints** — laptops, desktops, printers, servers, IP phones — เสี่ยงต่อ malware
  - **Network infrastructure** — switches, wireless devices, IP telephony devices — เสี่ยงต่อ LAN attacks: **MAC address table overflow, spoofing, DHCP related attacks, LAN storm, STP manipulation, VLAN attacks**
- หน้า 22 เป็นรูป **"What is a Next Generation Firewall (NGFW)?"** แสดงความสามารถของ NGFW: VPN Technology, Application Control, Intrusion Prevention System, E-mail Security, Web Filtering, Anti-Malware, Threat Intelligence, Deep Packet Inspection

**Host-Based Malware Protection** (หน้า 23-24)
- ผู้ใช้เข้าถึงเครือข่ายองค์กรด้วย mobile devices ผ่าน remote access เช่น **VPN** และใช้งานบนเครือข่ายสาธารณะ/บ้านที่ไม่ปลอดภัย (หน้า 23)
- ใช้ **host-based antimalware/antivirus** และ **host-based firewalls** ป้องกันอุปกรณ์เหล่านี้ (หน้า 23)
- Antimalware ตรวจจับ virus ได้ 3 แนวทาง (หน้า 23):
  - **Signature-based** — จำลักษณะต่าง ๆ ของไฟล์ malware ที่รู้จัก
  - **Heuristics-based** — จำคุณลักษณะทั่วไปที่ malware หลายประเภทมีร่วมกัน
  - **Behavior-based** — วิเคราะห์พฤติกรรมน่าสงสัย
- **Host-based Firewall** (หน้า 24) — ซอฟต์แวร์บน host จำกัด connections ขาเข้า/ขาออกให้เป็น **connections ที่ host นั้นเริ่มเท่านั้น**; บางตัวป้องกัน host ติดเชื้อและหยุด host ที่ติดเชื้อไม่ให้แพร่ malware
- **Host-based Security Suites** (หน้า 24) — แนะนำให้ติดตั้งทั้งบ้านและธุรกิจ ประกอบด้วย antivirus, anti-phishing, safe browsing, HIPS, firewall — เป็น **layered defense**
- **AV-TEST** — ห้องแล็บทดสอบอิสระ รีวิว host-based protections และผลิตภัณฑ์ security อื่น (หน้า 24)

**Network-Based Malware Protection** (หน้า 25-26)
- สถาปัตยกรรมใหม่สำหรับ **borderless network** ให้ endpoint ใช้ network scanning; ป้องกัน endpoint ด้วยทั้ง network-based และ host-based เช่น NGFW, IPS, network access control, gateway security, endpoint security (หน้า 25)
- ตัวอย่างอุปกรณ์/เทคนิคที่ป้องกัน host ในระดับเครือข่าย (หน้า 25):
  - **AMP (Advanced Malware Protection)** — ป้องกัน endpoint จาก viruses และ malware
  - **ESA (Email Security Appliance)** — กรอง SPAM และ email อันตรายก่อนถึง endpoint เช่น Cisco ESA
  - **WSA (Web Security Appliance)** — กรองเว็บไซต์และทำ blocklisting ไม่ให้ host ไปเว็บอันตราย
  - **NAC (Network Admission Control)** — อนุญาตเฉพาะระบบที่ authorized และ compliant เชื่อมต่อเครือข่าย
- เทคโนโลยีเหล่านี้ทำงานร่วมกันให้การป้องกันมากกว่า host-based suites (หน้า 26) — รูปแสดง Cybersecurity Operations ประกอบด้วย Next Generation Firewall, Next Generation IPS, Endpoint HIDS Sensors, WSA, ESA, Other Infrastructure Devices, Deployment; ล้อมด้วย AMP Public/Private Cloud, Sandboxing, Talos/Threat Grid Intelligence, Third-party Integration

#### 9.3 Host-Based Intrusion Prevention

**Host-Based Firewalls** (หน้า 28-29)
- **Host-based personal firewalls** = ซอฟต์แวร์ standalone ควบคุม traffic เข้า/ออกคอมพิวเตอร์ (หน้า 28)
- อาจใช้ชุด policy ที่กำหนดไว้ หรือ **profiles** ควบคุม packets (หน้า 28)
- ตั้งให้แจ้งเตือนผู้ใช้เมื่อพบพฤติกรรมน่าสงสัยได้ (หน้า 28)
- **Distributed firewalls** = รวมคุณสมบัติ host-based firewall กับ **centralized management** (หน้า 28)
- ไม่ว่าติดตั้งบน host ทั้งหมดหรือแบบ distributed host-based firewall เป็นชั้นสำคัญของ network security ร่วมกับ network-based firewalls (หน้า 29)
- ตัวอย่าง (หน้า 29):
  - **Windows Defender Firewall** — ใช้แนวทาง **profile-based**
  - **iptables** — ให้ admin Linux ตั้ง network access rules ที่เป็นส่วนของ **Linux kernel Netfilter modules**
  - **nftables** — Linux firewall ที่ใช้ **simple virtual machine ใน Linux kernel**
  - **TCP Wrappers** — ระบบ **rule-based access control และ logging** สำหรับ Linux

**Host-Based Intrusion Detection** (หน้า 30)
- **HIDS** ออกแบบมาป้องกัน host จาก malware ทั้ง **known และ unknown**
- monitor และรายงานละเอียดเกี่ยวกับ system configuration และ application activity
- เป็นแอปพลิเคชันครบวงจรที่ **รวม antimalware กับ firewall**

**HIDS Operation** (หน้า 31)
- ใช้ทั้งกลยุทธ์ **proactive และ reactive**
- ใช้ **signatures** ตรวจจับ known malware และป้องกันการติดเชื้อ
- กลยุทธ์เพิ่มเติมเพื่อตรวจจับ intrusion ที่หลบ signature ได้:
  - **Anomaly-based** — ถ้าพบ intrusion จะ log รายละเอียด, ส่ง alert ไปยังระบบ security management และดำเนินการป้องกันการโจมตี
  - **Policy-based** — อาจพยายามปิด processes ที่ละเมิดกฎ, log เหตุการณ์ และแจ้งเตือนเจ้าหน้าที่; บางระบบ admin สร้าง custom policies แล้วกระจายจาก central policy management system ไปยัง hosts ได้

**HIDS Products** (หน้า 32)
- ใช้ซอฟต์แวร์บน host ร่วมกับ centralized security management ที่เชื่อมกับ network security monitoring services และ threat intelligence
- ตัวอย่าง: **Cisco AMP, AlienVault USM, Tripwire, OSSEC (Open Source HIDS SECurity)**
- **OSSEC** ใช้ **central manager server** และ **agents** บนแต่ละ host รับและวิเคราะห์ alerts จากอุปกรณ์เครือข่ายและ firewalls ผ่าน **syslog**

#### 9.4 Application Security

**Attack Surface** (หน้า 34)
- **Attack surface** = ผลรวมของช่องโหว่ในแต่ละระบบที่ attacker เข้าถึงได้ และยังขยายต่อเนื่อง
- อุปกรณ์เชื่อมต่อเครือข่ายมากขึ้นผ่าน **IoT** และ **BYOD (Bring Your Own Device)**
- **SANS Institute** แบ่ง attack surface เป็น 3 ส่วน:
  - **Network Attack Surface** — exploit ช่องโหว่ในเครือข่าย
  - **Software Attack Surface** — exploit ช่องโหว่ใน web, cloud, หรือ host-based software applications
  - **Human Attack Surface** — exploit จุดอ่อนในพฤติกรรมผู้ใช้

**Application Block List and Allow List** (หน้า 35-36)
- **Blocklisting** — จำกัดการเข้าถึงภัยโดยสร้างรายการ application ที่ห้าม (หน้า 35)
- **Application block lists** กำหนดว่า app ใด **ห้ามรัน**; **allow lists** กำหนดว่าโปรแกรมใด **อนุญาตให้รัน** (หน้า 35)
- รูปแสดงการตั้งค่า block list/allow list ใน **Windows Local Group Policy Editor** (หน้า 35)
- เว็บไซต์ก็ทำ allow-list / block-list ได้ (หน้า 36)
- Block lists สร้างเองได้ หรือได้จาก security services ซึ่งอัปเดตต่อเนื่องและกระจายไปยัง firewalls และระบบ security อื่น (หน้า 36)

**System-Based Sandboxing** (หน้า 37-38)
- **Sandboxing** = เทคนิคให้ไฟล์น่าสงสัยถูกรันและวิเคราะห์ใน **สภาพแวดล้อมที่ปลอดภัย** (หน้า 37)
- Malware จะเข้ามาได้แม้มี perimeter/host security ที่แข็งแรงที่สุด; HIDS และระบบตรวจจับอื่นสร้าง alerts กับ malware ที่สงสัยว่าเข้ามาและรันบน host แล้ว (หน้า 37)
- **Cuckoo Sandbox** — malware analysis sandbox ฟรีที่นิยม (github.com/cuckoosandbox) (หน้า 37)
- **ANY.RUN** — online sandbox ให้ upload ตัวอย่าง malware มาวิเคราะห์ มี interactive reporting ละเอียด และรัน malware พร้อมจับ screenshots ถ้ามี interactive elements แสดงบนหน้าจอ sandbox (หน้า 38)

**Video - Using a Sandbox to Launch Malware** (หน้า 39) — Objectives:
- รัน malware ใน sandbox ด้วย virtual machines
- รัน network services simulator (สไลด์เขียน "stimulator")
- ใช้ DNS redirector
- ใช้ **Process Monitor** จับและกรอง events
- ใช้ **Process Explorer** ติดตาม process
- ถ่าย snapshot ของ Windows registry ก่อนและหลัง
- ใช้ **Wireshark** ตรวจ network traffic ที่ malware สร้าง

**Lab - Online Malware Investigation Tools** (หน้า 40): Part 1 Perform Static Analysis, Part 2 Reviewing Dynamic Analysis Results, Part 3 Learn More About the Exploit

### คำศัพท์สำคัญ

| คำศัพท์ (English) | คำอธิบายภาษาไทย | นิยามสั้น (English) |
|---|---|---|
| Hardening | ทำให้ OS ปลอดภัยขึ้น: ตั้งค่า, ลบสิ่งไม่จำเป็น, patch (หน้า 3) | Securing an OS by reducing weaknesses |
| Baseline | ค่าอ้างอิงประสิทธิภาพ/พฤติกรรมปกติไว้เปรียบเทียบ (หน้า 3, 9) | Reference of expected normal behavior |
| Rogue antivirus | antivirus ปลอมจาก popup ที่ติดตั้ง malware (หน้า 4) | Fake security software that installs malware |
| Fileless malware/attack | malware ใช้โปรแกรมถูกต้องและเครื่องมือของ OS เช่น PowerShell (หน้า 4) | Malware using legitimate programs/OS native tools |
| VBA | ภาษาใน Microsoft macros ใช้เขียน malware ได้ (หน้า 4) | Visual Basic for Applications |
| Unapproved / non-compliant software | ซอฟต์แวร์ที่ไม่ได้รับอนุมัติ ต้องลบ (หน้า 4) | Software not authorized by the organization |
| Patch | code update ป้องกัน malware ใหม่ (หน้า 5) | Code update that prevents a successful attack |
| Patch management tool | จัดการ patch ในองค์กรแทน vendor service (หน้า 5) | Tool to manage patches locally |
| Automated patch service | บริการ patch ที่ admin ควบคุมจาก local server (หน้า 6) | Centrally controlled patch deployment |
| Third-party applications | แอปจากผู้ผลิตอื่น เช่น Adobe Acrobat, Java, Chrome (หน้า 6) | Non-OS vendor software |
| Endpoint | host ที่เข้าถึง/ถูกเข้าถึงในเครือข่าย (หน้า 18, 21) | Host on the network (computers, servers, etc.) |
| Host-based firewall | firewall บนอุปกรณ์ จำกัด traffic เข้า/ออก (หน้า 7, 24) | Firewall software on a host |
| HIDS | ระบบตรวจจับการบุกรุกบน host (หน้า 7, 8, 30) | Host-based Intrusion Detection System |
| HIPS | ระบบป้องกันการบุกรุกบน host (หน้า 7) | Host-based Intrusion Prevention System |
| NIDS | ระบบตรวจจับการบุกรุกระดับเครือข่าย (หน้า 8) | Network Intrusion Detection System |
| Snort | IDS open-source (1998) (หน้า 8) | Popular open-source IDS |
| Signature-based (Misuse-based) IDS | เทียบกับฐานข้อมูล signature ที่รู้จัก (หน้า 9) | Matches known attack signatures |
| Anomaly-based IDS | ตรวจสิ่งที่เบี่ยงจาก baseline (หน้า 9) | Flags deviations from normal baseline |
| Hybrid IDS | รวม signature + anomaly (หน้า 9) | Combines both detection modes |
| EDR | monitor/เก็บ/วิเคราะห์ข้อมูล endpoint และตอบสนองภัย (หน้า 7, 10) | Endpoint Detection and Response |
| Threat Hunting | ค้นหาภัยที่ซ่อนอยู่เชิงรุก (หน้า 10) | Proactive search for hidden threats |
| Behavioral Analytics | ใช้ ML หาพฤติกรรมผิดปกติ (หน้า 10) | ML-based anomaly detection |
| Forensics | การวิเคราะห์หลักฐานย้อนหลัง (หน้า 10) | Post-incident evidence analysis |
| DLP | ป้องกันข้อมูลสำคัญสูญหาย/รั่วไหล (หน้า 7, 11) | Data Loss Prevention |
| Network / Endpoint / Cloud DLP | 3 ชนิดของ DLP (หน้า 11) | DLP types |
| NGFW | firewall รุ่นใหม่ รวมฟังก์ชันกรองหลายอย่าง (หน้า 7, 22) | Next-Generation Firewall |
| Deep Packet Inspection | ความสามารถหนึ่งของ NGFW ตามรูป (หน้า 22) | Inspecting packet contents |
| EFS | เข้ารหัสไฟล์/โฟลเดอร์/drive ใน Windows (หน้า 12) | Encrypting File System |
| FDE | เข้ารหัสทั้ง drive รวม temp files และ memory (หน้า 12) | Full Disk Encryption |
| BitLocker | FDE ของ Windows ต้องใช้ TPM (หน้า 12) | Windows full-disk encryption |
| TPM | ชิปบน motherboard เก็บ keys, certificates, passwords (หน้า 12) | Trusted Platform Module |
| BitLocker To Go | เข้ารหัส removable drives ไม่ใช้ TPM ใช้ password (หน้า 12) | Encryption for removable drives |
| Boot integrity | ระบบไม่ถูกแก้ไขระหว่าง OS โหลด (หน้า 13) | Assurance boot process is unaltered |
| Firmware | คำสั่งพื้นฐานบนชิปของ motherboard (หน้า 13) | Low-level software on a chip |
| BIOS / UEFI | firmware เก่า / รุ่นใหม่ (หน้า 13) | Basic Input-Output System / Unified Extensible Firmware Interface |
| Secure Boot | boot ด้วย trusted software เท่านั้น (หน้า 13) | Boots only trusted software |
| Measured Boot | validation แข็งแรงกว่า Secure Boot (หน้า 13) | Stronger boot validation |
| AES encryption engine | ฮาร์ดแวร์เข้ารหัสใน Apple (หน้า 14) | Hardware AES encryption |
| Apple Data Protection / FileVault | การเข้ารหัส storage ของ Apple (หน้า 14) | Apple storage encryption |
| Boot ROM | ส่วนที่ทำ secure boot ของ Apple (หน้า 14) | Apple's root of secure boot |
| Find My Mac | ตามหา/ล็อก/ลบเครื่องจากระยะไกล (หน้า 15) | Device location and remote wipe |
| XProtect | antimalware แบบ signature ของ Apple (หน้า 15) | Apple signature-based antimalware |
| MRT | Malware Removal Tool ของ Apple (หน้า 15) | Removes existing malware |
| Gatekeeper | อนุญาตเฉพาะซอฟต์แวร์ที่ signed และ notarized (หน้า 15) | Allows only signed, notarized apps |
| Cable lock | ล็อกอุปกรณ์ด้วยสายเคเบิล (หน้า 16) | Physical device lock |
| Faraday cage (security cage) | กรงกั้นสนามแม่เหล็กไฟฟ้า (หน้า 16) | Enclosure blocking EM fields |
| Keyed entry lock / Deadbolt / Cipher lock | ชนิดล็อกประตู (หน้า 16) | Door lock types |
| RFID | ใช้คลื่นวิทยุระบุและติดตามวัตถุ (หน้า 16) | Radio Frequency Identification |
| Ransomware | malware เรียกค่าไถ่ (หน้า 6, 18) | Extortion malware |
| Crypto jacking | ขโมยทรัพยากรระบบไปขุด crypto (หน้า 18) | Stealing resources for crypto mining |
| DoS | ทำให้บริการช้าหรือหยุด (หน้า 20) | Denial of Service |
| Deface | เปลี่ยนหน้าเว็บโดยผู้บุกรุก (หน้า 20) | Vandalizing a website |
| Network perimeter | ขอบเขตเครือข่ายด้านนอก (หน้า 20) | Boundary of the network |
| VPN | การเชื่อมต่อระยะไกลแบบปลอดภัย (หน้า 20, 23) | Virtual Private Network |
| IPS | ระบบป้องกันการบุกรุก (หน้า 20, 25) | Intrusion Prevention System |
| AAA | บริการ authentication/authorization/accounting (หน้า 20) | AAA services server (อธิบายเพิ่ม: ชื่อเต็ม) |
| MAC address table overflow / Spoofing / DHCP attacks / LAN storm / STP manipulation / VLAN attacks | การโจมตี LAN infrastructure (หน้า 21) | LAN-related attacks |
| Signature-based / Heuristics-based / Behavior-based | 3 แนวทางตรวจจับของ antimalware (หน้า 23) | Antimalware detection approaches |
| Host-based Security Suite | ชุด security ครบบน host (หน้า 24) | Layered host protection suite |
| Layered defense | การป้องกันหลายชั้น (หน้า 24) | Defense in multiple layers |
| AV-TEST | แล็บทดสอบอิสระ (หน้า 24) | Independent testing laboratory |
| Borderless network | เครือข่ายไร้ขอบเขตชัดเจน (หน้า 25) | Network without a fixed perimeter |
| AMP | Advanced Malware Protection (หน้า 25, 32) | Endpoint malware protection |
| ESA | Email Security Appliance (หน้า 25) | Filters spam/malicious email |
| WSA | Web Security Appliance (หน้า 25) | Filters websites, blocklisting |
| NAC | Network Admission Control (หน้า 25) | Allows only authorized, compliant systems |
| Talos / Threat Grid | threat intelligence ในรูป (หน้า 26) | Threat intelligence sources |
| Profile-based firewall | firewall ที่ใช้ profiles (หน้า 28-29) | Firewall using predefined profiles |
| Distributed firewall | host-based firewall + centralized management (หน้า 28) | Centrally managed host firewalls |
| iptables / Netfilter | firewall ของ Linux ใน kernel Netfilter modules (หน้า 29) | Linux firewall |
| nftables | Linux firewall ใช้ simple VM ใน kernel (หน้า 29) | Linux firewall |
| TCP Wrappers | rule-based access control + logging ของ Linux (หน้า 29) | Linux access control |
| Proactive / Reactive | เชิงรุก / เชิงรับ (หน้า 31) | Prevent before / respond after |
| Policy-based (HIDS) | ปิด process ที่ละเมิดกฎ (หน้า 31) | Enforces rule violations |
| AlienVault USM / Tripwire | ผลิตภัณฑ์ HIDS (หน้า 32) | HIDS products |
| OSSEC | HIDS open source ใช้ manager + agents + syslog (หน้า 32) | Open Source HIDS SECurity |
| Syslog | ช่องทางส่ง log/alert (หน้า 32) | Logging protocol |
| Agent | ซอฟต์แวร์บนแต่ละ host ของ OSSEC (หน้า 32) | Host-installed component |
| Attack surface | ผลรวมช่องโหว่ที่ attacker เข้าถึงได้ (หน้า 34) | Total accessible vulnerabilities |
| Network / Software / Human Attack Surface | 3 ส่วนของ attack surface ตาม SANS (หน้า 34) | SANS attack surface components |
| SANS Institute | องค์กรที่แบ่ง attack surface (หน้า 34) | Security training/research organization |
| IoT | อุปกรณ์ Internet of Things (หน้า 34) | Internet of Things |
| BYOD | นำอุปกรณ์ส่วนตัวมาใช้ (หน้า 34) | Bring Your Own Device |
| Blocklisting / Block list | รายการที่ห้าม (หน้า 35-36) | List of prohibited apps/sites |
| Allow list | รายการที่อนุญาต (หน้า 35-36) | List of permitted apps/sites |
| Local Group Policy Editor | ที่ตั้งค่า block/allow list ใน Windows (หน้า 35) | Windows policy editor |
| Sandboxing | รันไฟล์น่าสงสัยในสภาพแวดล้อมปลอดภัย (หน้า 37) | Safe environment for executing suspicious files |
| Static / Dynamic analysis | วิเคราะห์ malware แบบไม่รัน / รัน (หน้า 40) | Malware analysis types (อธิบายเพิ่ม: ความหมายไม่ได้อธิบายในสไลด์) |

### เครื่องมือ (Tools) ที่กล่าวถึง

| Tool | ใช้ทำอะไร | คำสั่ง/ตัวอย่างในไฟล์ |
|---|---|---|
| Windows PowerShell | ถูกใช้ใน fileless attacks (หน้า 4) | — |
| Python / Bash / VBA | scripting languages ที่ใช้สร้าง malware ได้ (หน้า 4) | VBA ใช้ใน Microsoft macros |
| Patch management tool / Automated patch service | จัดการ patch ในองค์กร (หน้า 5-6) | admin approve/decline, force update, reports, local server |
| Snort | open-source IDS (หน้า 8) | พัฒนาปี 1998 |
| EFS | เข้ารหัสไฟล์/โฟลเดอร์/drive (หน้า 12) | — |
| BitLocker | FDE ใน Windows (หน้า 12) | ต้องเปิด TPM ใน BIOS |
| BitLocker To Go | เข้ารหัส removable drives (หน้า 12) | ไม่ใช้ TPM ใช้ password |
| FileVault / Apple Data Protection | เข้ารหัส storage บน Apple (หน้า 14) | ใช้ hardware AES engine |
| Find My Mac | ตามหา, ล็อก, ลบเครื่อง Mac (หน้า 15) | — |
| XProtect | antimalware แบบ signature บน macOS (หน้า 15) | — |
| MRT (Malware Removal Tool) | ลบ malware บน macOS (หน้า 15) | monitor ตอน restart และ login |
| Gatekeeper | ตรวจ software signed/notarized (หน้า 15) | — |
| AV-TEST | รีวิว/ทดสอบ security products (หน้า 24) | — |
| Cisco AMP | endpoint malware protection / HIDS product (หน้า 25, 32) | — |
| Cisco ESA | กรอง spam/malicious email (หน้า 25) | — |
| WSA | กรองเว็บ, blocklisting (หน้า 25) | — |
| NAC | ควบคุมการเข้าเครือข่าย (หน้า 25) | — |
| Windows Defender Firewall | host-based firewall แบบ profile-based (หน้า 29) | — |
| iptables | Linux firewall (Netfilter) (หน้า 29) | — |
| nftables | Linux firewall (simple VM ใน kernel) (หน้า 29) | — |
| TCP Wrappers | access control + logging บน Linux (หน้า 29) | — |
| AlienVault USM | HIDS product (หน้า 32) | — |
| Tripwire | HIDS product (หน้า 32) | — |
| OSSEC | open source HIDS (หน้า 32) | central manager server + agents, รับ alerts ผ่าน syslog |
| Windows Local Group Policy Editor | ตั้ง application block list / allow list (หน้า 35) | — |
| Cuckoo Sandbox | malware analysis sandbox ฟรี (หน้า 37) | github.com/cuckoosandbox |
| ANY.RUN | online interactive sandbox (หน้า 38) | upload malware sample, ได้ screenshots และ report |
| Virtual machines / network services simulator / DNS redirector | ใช้ในการรัน malware ใน sandbox (หน้า 39) | Video objectives |
| Process Monitor | จับและกรอง events (หน้า 39) | — |
| Process Explorer | ติดตาม process (หน้า 39) | — |
| Wireshark | ตรวจ network traffic ของ malware (หน้า 39) | — |

### จุดที่น่าจะออกสอบ
- สิ่งที่ admin และองค์กรต้องทำเพื่อ harden OS และความหมายของ baseline (หน้า 3)
- Points to Remember: rogue antivirus, fileless attacks (ใช้ PowerShell / native tools), scripts เป็น malware ได้, ลบ unapproved software (หน้า 4)
- ประโยชน์ของ automated patch service (5 ข้อ) และต้องทดสอบ patch ก่อน deploy, อัปเดต third-party apps ด้วย (หน้า 5-6)
- นิยาม host-based solutions: host-based firewall, HIDS, HIPS, EDR, DLP, NGFW — แยก HIDS (detect) กับ HIPS (prevent) (หน้า 7)
- HIDS vs NIDS; Snort (1998) (หน้า 8)
- IDS detection modes: Signature-based (=Misuse-based, พบมากที่สุด), Anomaly-based (baseline), Hybrid (หน้า 9)
- EDR operational flow 4 ขั้น และ 5 capabilities (หน้า 10)
- DLP 3 ชนิด: Network, Endpoint, Cloud (หน้า 11)
- EFS vs FDE; BitLocker ต้องใช้ TPM; BitLocker To Go ไม่ใช้ TPM ใช้ password; TPM เก็บอะไร (หน้า 12)
- Boot integrity; Secure Boot vs Measured Boot (Measured แข็งแรงกว่า) (หน้า 13)
- Apple features: XProtect (signature), MRT, Gatekeeper (signed/notarized), FileVault, Boot ROM (หน้า 14-15)
- Physical protection: Faraday cage, ชนิดล็อกประตู (keyed / deadbolt / cipher), RFID (หน้า 16)
- ตัวเลขสถิติ endpoint threats (ransomware ทุก 11 วินาที, $6 trillion, 8 ล้าน crypto jacking, spam 8-10%, macOS 4.8 → 14.2, เปลี่ยนภายใน 24 ชม.) (หน้า 18)
- 2 องค์ประกอบ LAN ที่ต้องป้องกัน และชนิด LAN attacks (หน้า 21)
- Antimalware 3 แนวทาง: signature / heuristics / behavior (หน้า 23)
- Host-based firewall จำกัดเฉพาะ connection ที่ host เริ่ม; security suite = layered defense (หน้า 24)
- AMP, ESA, WSA, NAC ทำอะไร (หน้า 25)
- ตัวอย่าง host-based firewalls: Windows Defender Firewall (profile-based), iptables (Netfilter), nftables (simple VM), TCP Wrappers; distributed firewall (หน้า 28-29)
- HIDS: known + unknown malware, รวม antimalware + firewall, proactive + reactive, anomaly-based vs policy-based (หน้า 30-31)
- HIDS products และ OSSEC (manager + agents + syslog) (หน้า 32)
- Attack surface 3 ส่วนตาม SANS: Network / Software / Human (หน้า 34)
- Block list vs Allow list (Local Group Policy Editor) (หน้า 35-36)
- Sandboxing; Cuckoo Sandbox vs ANY.RUN (หน้า 37-38)
