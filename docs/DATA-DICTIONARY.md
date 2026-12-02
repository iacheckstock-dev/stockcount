# Data Dictionary — ไฟล์ Google Sheets หลัก (SCHEMA_VERSION 13 · ระบบ v2.9.5 · หน้า Admin v2.10.1)

โครงสร้างกำหนดใน `gas/Code.gs` (ตัวแปร `SHEETS`) ชีตถูกสร้างและเติมคอลัมน์ใหม่อัตโนมัติ (ไม่ลบหรือย้ายคอลัมน์เดิม)
ทุกชีตมีหัวคอลัมน์แถวที่ 1 คอลัมน์รหัส (บาร์โค้ด รหัสสินค้า Location ฯลฯ) เก็บเป็นข้อความ กันเลข 0 นำหน้าหายและการแสดงเป็น 8.85E+12

**ระดับข้อมูล** — 🔒 ลับ (ต้นทุน มูลค่า ราคา ยอดบัญชี) · 🟡 ภายใน (ผลนับ รายชื่อ อีเมล) · ⚪ ระบบ
ไฟล์นี้ต้องแชร์เฉพาะผู้มีหน้าที่ เพราะมีทั้ง 🔒 และ 🟡 อยู่ในไฟล์เดียว

## ภาพรวม

| กลุ่ม | ชีต | เขียนโดย | แก้มือได้ไหม | ระดับ |
|---|---|---|---|---|
| ตั้งค่า | Config, Staff | Admin / ตั้งค่าครั้งแรก | Staff: ได้ · Config: ไม่ควร (ใช้หน้า Admin) | ⚪ / 🟡 |
| ข้อมูลต้นทาง | SAP_Snapshot, POS_Snapshot | อัปโหลดในหน้า Admin | ไม่ได้ | 🔒 |
| Master | Barcode_Map, SAP_POS_Compare, Map_Decisions, Master_Check, Device_Master | ระบบ (สร้างใหม่ทุกครั้งที่ข้อมูลเปลี่ยน) | ไม่ได้ | 🔒 / ⚪ |
| เครื่อง | Devices, Device_Checks, Device_Log | API + หน้า Admin | ไม่ได้ (ใช้หน้า Admin) | ⚪ |
| การนับ | Count_Log, Quarantine, Import_Files | API / นำเข้าไฟล์ | **ห้ามแก้** (append-only) | 🟡 |
| Location | Locations, Loc_Members, Loc_Checks | API + หน้า Admin | ไม่ได้ | 🟡 |
| สรุป (เฟส 3–4) | Dash_Data, Count_History | ยังไม่ใช้ | — | 🔒 |
| ตรวจสอบ | Admin_Log | ระบบ | **ห้ามแก้** | 🟡 |

## ความเชื่อมโยงหลัก

| จาก | คอลัมน์ | ไปที่ | คอลัมน์ |
|---|---|---|---|
| Count_Log | Device_ID | Devices | Device_ID |
| Count_Log | Staff_Code | Staff | Staff_Code |
| Count_Log | Material / Barcode | Barcode_Map | Material / Barcode |
| Count_Log | Location | Locations, Loc_Members | Location |
| Count_Log | Ref_ID | Count_Log | Log_ID (รายการที่ถูกยกเลิก/ปรับ) |
| Count_Log, Loc_Members, Loc_Checks | Project_ID | Config | PROJECT_ID |
| Loc_Members | Device_ID | Devices | Device_ID |
| Device_Master | (ทั้งตาราง) | Config | MASTER_APPROVED_HASH (checksum) |
| Map_Decisions | Key | ข้อขัดแย้งที่ตรวจพบตอนสร้าง Master | — |

---

## ตั้งค่า

### Config — ค่าระบบ 1 แถวต่อ 1 ค่า
`Key` · `Value` · `Note`

| Key | ความหมาย |
|---|---|
| SCHEMA_VERSION | เวอร์ชันโครงสร้างชีต ต่ำกว่าโค้ด = อัปเกรดอัตโนมัติ (v2.5.3: ทีละคำขอ มีล็อก · v2.5.4: สถานะอัปเกรดเสร็จเก็บใน Script Properties `SCHEMA_DONE` ด้วย) · ชื่อในชีต Config ต้องไม่ซ้ำ — ถ้าซ้ำ ระบบใช้แถวแรก และซ่อมเองตอนอัปเกรด (`CONFIG_DEDUP`) |
| PROJECT_ID | รหัสรอบนับ เช่น `2026Q4` |
| COUNT_DATE | วันนับ (yyyy-mm-dd) เทียบกับยอด SAP สิ้นวันก่อนหน้า (D−1) |
| ROUND_STATUS | `NONE` → `SETUP` → `COUNTING` (เมื่อได้รายการแรก) → `COUNT_CLOSED` (กด "ปิดการนับ" · v2.5.0) ⇄ `COUNTING` (กด "เปิดการนับอีกครั้ง") → `CLOSING` (ปิดรอบค้างกลางทาง ทำต่อได้) → `CLOSED` (v2.5.2) · `ARCHIVED` = ไฟล์สำรองของรอบที่ปิดแล้ว (ดูอย่างเดียว) |
| ROUND_TYPE | ประเภทรอบ `REAL` รอบจริง / `PILOT` รอบทดลอง — เลือกตอนเปิดรอบ (v2.5.2) · ปิดรอบในโหมดทดสอบ (เฉพาะรหัสใน `TEST_ROUND_IDS` ในโค้ด) บันทึกเป็น `TEST` · ตั้งแต่ v2.8.1 `TEST_ROUND_IDS` ว่าง = ปิดโหมดทดสอบ |
| CLOSE_STATE | ข้อมูลระหว่างปิดรอบ (JSON) ใช้ทำต่อเมื่อค้างหลังไฟล์สำรองตรวจผ่าน · ว่าง = ไม่มีค้าง (v2.5.2) |
| COUNT_CLOSED_AT / _BY | เวลาและรหัสผู้ตรวจสอบที่กดปิดการนับ (v2.5.0) · ว่างเมื่อเปิดการนับอีกครั้ง |
| LAST_RECONCILE | ผลกระทบยอดทั้งรอบครั้งล่าสุด (JSON: at, ok, project, lastRow, lines) — เงื่อนไขปิดรอบ K4 (v2.5.0) |
| SUMMARY_SAVED | ผลสรุปที่บันทึกล่าสุด (JSON: project, run, at, sig) — เงื่อนไขปิดรอบ K5 (v2.5.0) |
| DRIVE_FOLDER_ID | โฟลเดอร์ Drive เก็บไฟล์นำเข้าและ Archive |
| SAP_FILE_NAME / _DATE / _UPLOADED_AT / _UPLOADED_BY | ไฟล์ SAP ล่าสุดที่อัปโหลด |
| SAP_D1_CONFIRMED | ผู้ยืนยันว่าบัญชีปิดยอด D−1 แล้วตอนอัปโหลด |
| POS_FILE_NAME / _DATE / _UPLOADED_AT / _UPLOADED_BY | ไฟล์ POS ล่าสุดที่อัปโหลด |
| MASTER_APPROVED_HASH | checksum ของคู่บาร์โค้ด→สินค้าที่อนุมัติ |
| MASTER_APPROVED_VERSION / _AT / _BY / _COUNT / _PROJECT | ครั้งที่ เวลา ผู้อนุมัติ จำนวนรายการ และรอบที่อนุมัติ |
| MASTER_APPROVED_ACK | รหัสคำเตือนที่รับทราบแล้ว (คั่นด้วย ,) |
| APP_URL | ที่อยู่เว็บแอป (ใช้ในลิงก์ป้ายและหน้า Admin) |
| API_URL | URL ของ Web app ที่ใช้งานจริง ต้องตรงกับ `app/config.json` |
| MEMBERS_MIGRATED | รอบที่ย้ายข้อมูลเป็นผู้ดูแล/ผู้ช่วยแล้ว (v2.2.0) |
| STORE_NAME | ชื่อร้าน / สาขา บนรายงานผลต่าง (v2.9.0) · **คงไว้ข้ามรอบ** (ปิดรอบไม่ล้าง) · แก้ที่การ์ดรอบนับ · บันทึก `SET_STORE_NAME` |
| MANUAL_URL / MANUAL_LABEL | ลิงก์คู่มือฉบับเต็ม PDF ใน Google Drive และคำอธิบาย (v2.9.5) · **คงไว้ข้ามรอบ** · รับเฉพาะ `https://drive.google.com/…` หรือ `https://docs.google.com/…` · ตั้งที่ปุ่ม ? วิธีใช้ · บันทึก `SET_MANUAL_URL` · ไม่เก็บในโค้ดเพราะ repo เป็นสาธารณะ |

### Staff — รายชื่อผู้ตรวจสอบ 🟡
| คอลัมน์ | ความหมาย |
|---|---|
| Staff_Code | รหัสบนบัตร (บัตรพิมพ์เป็น `EMP:<รหัส>`) |
| Name | ชื่อที่แสดงบนเครื่องและหน้า Admin |
| Role | ตำแหน่ง (แสดงผลเท่านั้น ไม่ใช้กำหนดสิทธิ์) |
| Active | `N` = ใช้ไม่ได้ ค่าอื่น = ใช้ได้ |

v2.5.5: จัดการได้จากหน้า Admin → แท็บ "พนักงาน" (บันทึก Admin_Log `STAFF_ADD` / `STAFF_EDIT` / `STAFF_OFF` / `STAFF_ON` พร้อมรหัสผู้กด) · รหัสแก้ไม่ได้ ไม่มีลบ · เครื่องได้รายชื่อใหม่ภายใน ~1 นาที (`staffRev`)

## ข้อมูลต้นทาง

### SAP_Snapshot, POS_Snapshot 🔒
สำเนาข้อมูลดิบจากไฟล์ที่อัปโหลดล่าสุด หัวคอลัมน์ตามไฟล์ต้นทาง (ไม่มีโครงสร้างตายตัว)
- SAP ต้องมี: Material, Descriptio, Plant, Qty-UR, Qty-IT, Qty-QI, Qty-BL, Barcode, Cust-mat (ใช้ถ้ามี: Amt-UR, MOV, UOM)
- POS ต้องมี: Item_No, Cust_Mat, Barcode, Bal_qty (ใช้ถ้ามี: Retail_Price, Short_Style)

## Master

### Barcode_Map — บาร์โค้ดที่ใช้นับ 1 แถวต่อบาร์โค้ด 🔒
| คอลัมน์ | ความหมาย |
|---|---|
| Barcode | บาร์โค้ด (ว่าง = สินค้าไม่มีบาร์โค้ด ต้องป้อนเอง) |
| Material | รหัสสินค้า SAP (คีย์หลักของสินค้า) |
| Cust_Mat | รหัสที่ใช้หน้าร้าน (แสดงบนการ์ด) |
| Name | ชื่อสินค้า |
| Source / Source_TH | ที่มาของบาร์โค้ด: `SAP` · `POS_FILL` เติมจาก POS · `POS` · `DECIDED` Admin เลือก · `NONE` ไม่มีบาร์โค้ด · `PENDING` รอตัดสิน |
| Book_Qty / Book_Source | ยอดบัญชีที่ใช้เทียบ และมาจาก `SAP` หรือ `POS` (ชั่วคราวก่อนมี SAP) |
| SAP_Qty / POS_Qty | ยอดใช้ได้ (Qty-UR) จาก SAP / ยอดคงเหลือจาก POS |
| Unit_Cost | ต้นทุนต่อหน่วย (Amt-UR ÷ Qty-UR หรือ MOV) |
| SAP_IT / SAP_QI / SAP_BL | ยอดระหว่างทาง / รอตรวจคุณภาพ / ระงับใช้ ตาม SAP |
| Retail_Price | ราคาขายจาก POS |
| Status | ผลเทียบ SAP กับ POS: ตรง · ยอดต่าง · มีเฉพาะ SAP · มีเฉพาะ POS · เติมบาร์โค้ด · ขัดแย้ง · ยังไม่มี SAP |

### SAP_POS_Compare — เทียบ SAP กับ POS 1 แถวต่อสินค้า 🔒
`Material` · `Cust_Mat` · `Name` · `Status` (ค่าเดียวกับ Barcode_Map) · `SAP_Barcode` · `POS_Barcode` · `Final_Barcode` (ที่ใช้จริง) ·
`SAP_Qty` · `POS_Qty` · `Diff` (SAP − POS) · `SAP_IT` · `SAP_QI` · `SAP_BL`

### Map_Decisions — การตัดสินข้อขัดแย้งของหัวหน้าทีม
| คอลัมน์ | ความหมาย |
|---|---|
| Key | รหัสข้อขัดแย้ง (ไม่ซ้ำ) |
| Type / Id | ชนิดข้อขัดแย้ง และบาร์โค้ดหรือรหัสสินค้าที่เกี่ยวข้อง |
| Decision | ตัวเลือกที่เลือก |
| Decided_By / Decided_At | อีเมลผู้ตัดสิน / เวลา |

### Master_Check — ประวัติการตรวจความพร้อมและการอนุมัติ (เพิ่มอย่างเดียว)
| คอลัมน์ | ความหมาย |
|---|---|
| Time | เวลา |
| Kind | `CHECK: <เหตุ>` ตรวจหลังข้อมูลเปลี่ยน · `APPROVE vN` อนุมัติครั้งที่ N |
| Master_Hash | checksum ของ Master ณ ตอนนั้น |
| Level | `BLOCK` ห้ามผ่าน · `WARN` ต้องรับทราบ · `INFO` แจ้งให้ทราบ |
| Item / Count | หัวข้อที่ตรวจ / จำนวนรายการที่พบ |
| Result | ผ่าน · บล็อก · เตือน · แจ้งให้ทราบ · อนุมัติ |
| Note / By | รายละเอียด / อีเมลผู้ทำ |

### Device_Master — รายการที่ส่งลงเครื่อง
`Barcode` · `Material` · `Cust_Mat` · `Name` — ไม่มียอดหรือราคา · แถวที่ Barcode ว่าง = สินค้าป้อนเอง

## เครื่อง

### Devices — 1 แถวต่อเครื่อง
| คอลัมน์ | ความหมาย |
|---|---|
| Device_ID | รหัสเครื่อง เช่น `TC21-01` (ตรงกับสติกเกอร์) |
| Name | ชื่อที่แสดง |
| Active | `Y` ใช้ได้ · ค่าอื่น = ปิดใช้งาน (token ใช้ไม่ได้ทันที) |
| Last_Seq / Gaps | Seq สูงสุดที่ได้รับในรอบนี้ / จำนวน Seq ที่ขาด |
| Last_Sync | เวลาที่ส่งข้อมูลล่าสุด |
| App_Version | เวอร์ชันแอปที่เครื่องรายงาน |
| Last_Check_At / Last_Check | ผลตรวจความพร้อมล่าสุด |
| Check_Project | รอบที่ตรวจความพร้อมครั้งล่าสุด (v2.5.5) — ใช้ในคอลัมน์ "พร้อมรอบนี้" ของหน้า Admin |
| Paired_At | เวลาที่จับคู่ |
| Token_Hash | SHA-256 ของ token (ไม่เก็บ token จริง) |
| Pair_Code / Pair_Expires / Pair_Fails | รหัสจับคู่ที่ยังไม่ใช้ / หมดอายุ (ms) / จำนวนครั้งที่ใส่ผิด |
| Revoked_At / Revoke_Reason / Repaired_At | เวลาที่ยกเลิกเครื่อง · เหตุผล (เสีย / หาย / เลิกใช้) · เวลาที่จับคู่กลับมา (v2.2.3) — รายการที่ยิงระหว่าง Revoked_At–Repaired_At บันทึก `REVOKED_DEVICE_DATA` |

### Device_Checks — ผลตรวจความพร้อมของเครื่อง (เพิ่มอย่างเดียว)
`Time` · `Device_ID` · `Staff` · `App_Version` · `Result` (ผ่าน / ไม่ผ่าน) · `Detail` (✓ ⚠ ✗ ทีละข้อ)

### Device_Log — เหตุการณ์ของเครื่องระหว่างนับ (v2.6.1 · เพิ่มอย่างเดียว)
เครื่องจดเฉพาะตอนมีปัญหา ระหว่างมีรอบเปิด (SETUP / COUNTING / COUNT_CLOSED) แล้วส่งมากับคำขอ sync ถัดไป · กันซ้ำด้วย Incident_ID · รับเฉพาะของรอบปัจจุบัน · ล้างตอนปิดรอบ (อยู่ในไฟล์สำรอง)

| คอลัมน์ | ความหมาย |
|---|---|
| Incident_ID | รหัสเหตุการณ์จากเครื่อง (กันซ้ำ) |
| Project_ID · Device_ID · Staff_Code | รอบ · เครื่อง · ผู้ตรวจที่ใช้เครื่องตอนนั้น |
| Type | OFFLINE เน็ตหลุด · SLOW เซิร์ฟเวอร์ช้า/ไม่ว่าง · RESTART แอปปิดแล้วเปิดใหม่ · REJECTED เซิร์ฟเวอร์ไม่รับรายการ · REVOKED เครื่องถูกยกเลิก/จับคู่ใหม่ |
| Start_Time · End_Time · Minutes | ช่วงเวลา (นาฬิกาเครื่อง) |
| Scans | ยิงระหว่างเหตุการณ์ (REJECTED = จำนวนที่ไม่รับ) |
| Pending · Drained_At | ค้างส่งตอนจบเหตุการณ์ · เวลาที่ส่งค้างครบ (ว่าง = ยังไม่ครบภายใน 30 นาที) |
| Detail · App_Version · Received_Time | รายละเอียด (เช่น หมดเวลา×2 · อัปเดตแอป) · เวอร์ชันแอป · เวลาเซิร์ฟเวอร์รับ |

เกณฑ์จด: เน็ตหลุด ≥ 1 นาที หรือมีการยิงระหว่างนั้น · ช้า/ไม่ว่าง พลาด ≥ 2 ครั้ง หรือ ≥ 1 นาที · แอปปิด ≥ 1 นาที หรือมีค้าง หรือเปลี่ยนเวอร์ชัน · ไม่รับรายการ / ถูกยกเลิก ทุกครั้ง

## การนับ

### Count_Log — ทุกรายการนับ (append-only, ห้ามแก้หรือลบ) 🟡
| คอลัมน์ | ความหมาย |
|---|---|
| Log_ID | `<Device_ID>-<Seq 6 หลัก>` ไม่ซ้ำ ใช้กันส่งซ้ำ |
| Project_ID | รอบนับ |
| Device_ID / Seq | เครื่อง / ลำดับในเครื่อง (ต่อเนื่อง) |
| Staff_Code | ผู้ตรวจที่ยิงบัตรไว้ |
| Location | ชื่อ Location (ตัวอักษรโซน + เลข ไม่มี 0 นำหน้า เช่น `A1`) |
| Barcode / Material | บาร์โค้ดที่ยิง / รหัสสินค้า (ว่าง = บาร์โค้ดไม่รู้จัก) |
| Qty | จำนวน (ติดลบได้สำหรับรายการปรับ) |
| Entry_Type | `SCAN` ยิง · `MANUAL` ป้อนเอง · `VOID` ยกเลิกรายการ · `RECOUNT_SET` ผู้ดูแลปรับยอดรวมให้เป็นยอดจริง/ล้าง Location · `SELF_SET` ผู้ช่วยปรับยอดของตัวเอง/ล้างยอดของตัวเอง (v2.3.1) · สงวนไว้: `FOUND` `SWAP` `SALE` `HOLD` |
| Ref_ID | Log_ID ของรายการที่ถูกยกเลิก (สำหรับ VOID) |
| Reason / Note | เหตุผล เช่น "แก้ยอด Location 5 → 4" |
| Scan_Time | เวลาบนเครื่องตอนยิง |
| Received_Time | เวลาที่เซิร์ฟเวอร์รับ |
| Source | `SYNC` ส่งจากเครื่อง · `FILE` นำเข้าไฟล์ Export |
| Entered_By / Requested_By | ผู้ป้อน / ผู้ขอให้แก้ (ถ้ามี) |
| Basis | RECOUNT_SET: ยอดรวม SKU ทุกเครื่องที่ผู้แก้เห็นตอนแก้ ใช้ตรวจการแก้ชนกัน (v2.2.0) · SELF_SET: ยอดของเครื่องผู้ช่วยที่เห็นตอนแก้ (v2.3.1) |

ยอดของ Location = ผลรวม Qty ทุกแถวของ Location นั้น (รวมรายการปรับ) — ไม่มีแถวไหนถูกแก้ทับ

### Quarantine — รายการที่ไม่รวมยอด
`Received_Time` · `Device_ID` · `Log_ID` · `Project_ID` · `Payload` (JSON ทั้งรายการ) · `Reason` (รอบไม่ตรง / รอบปิดแล้ว)

### Import_Files — ประวัติการนำเข้าไฟล์ Export
`Time` · `File_Name` · `Checksum` · `Lines` · `Existing` (มีอยู่แล้ว) · `Added` (เพิ่มใหม่) · `By`

## Location

### Locations — สรุปสถานะ 1 แถวต่อ Location
| คอลัมน์ | ความหมาย |
|---|---|
| Location / Zone | ชื่อ / ตัวอักษรโซน |
| Status | กำลังนับ · พัก · ปิดแล้ว |
| Owner | เครื่องและผู้ตรวจที่เป็นผู้ดูแล |
| Open_By | ผู้ดูแลขณะยังไม่ปิด (ว่างเมื่อปิด) |
| Members | สรุปทุกเครื่อง: บทบาทและสถานะ |
| Status_Detail | เช่น "2 เครื่อง · เครื่องอื่นส่งครบ 1/1" (v2.7.0) |
| Counters / Devices | ผู้ตรวจ / เครื่องทั้งหมดที่เคยนับ |
| Opened_At / Closed_Time | เวลาเปิดครั้งแรก / เวลาปิดล่าสุด |
| Last_Check | ผลเทียบยอดกับเครื่องล่าสุด: OK · MISMATCH · WAIT |
| Edits | จำนวนครั้งที่แก้ยอด |
| Flag | ธงที่หน้า Admin แสดง: "มีรายการหลังปิด — ตรวจซ้ำ" และ/หรือ Flag_Check |
| Flag_Check | "ต้องตรวจซ้ำ: …" จากการแก้ชนกัน หรือปิดในสภาพไม่ครบ · ล้างเมื่อปิดใหม่แบบครบ |
| Close_Cover | JSON: Seq สูงสุดของแต่ละเครื่องที่ครอบคลุมตอนปิด ใช้ตรวจรายการหลังปิด |
| Close_Total | ยอดรวมที่ผู้ดูแลเห็นตอนปิด |
| Updated_At | เวลาแก้ไขล่าสุด |

### Loc_Members — บทบาทต่อ Location ต่อเครื่อง (v2.2.0)
| คอลัมน์ | ความหมาย |
|---|---|
| Project_ID / Location / Device_ID | คีย์ร่วม |
| Role | `OWNER` ผู้ดูแล · `HELPER` เครื่องที่มีข้อมูลแต่ไม่ใช่ผู้ดูแล — v2.7.0: ถูกโอนออก / เปิดซ้อน (เดิม = ผู้ช่วย) |
| State | `COUNTING` กำลังนับ · `PAUSED` พัก (ผู้ดูแล) · `SUBMITTED` ออกจาก Location แล้ว (เดิม ส่งงานแล้ว) · `CLOSED` ปิดแล้ว (ผู้ดูแล) |
| Staff | ผู้ตรวจล่าสุดของเครื่องนั้น |
| Joined_At / State_At | เข้าร่วมครั้งแรก / สถานะเปลี่ยนล่าสุด |
| Cover_Seq | Seq ที่การส่งงาน/พัก/ปิดล่าสุดครอบคลุม |
| Sub_Lines / Sub_Qty | จำนวนรายการ / ชิ้นของเครื่องนี้ตอนส่งงาน |
| Match | ผลตรวจว่าเซิร์ฟเวอร์ได้รับครบ: OK · MISMATCH · WAIT |
| Sub_By | `SELF` กดเอง · `AUTO` ยิงป้ายอื่น · `CLOSE` แอปรุ่นเก่า · `ADMIN` หัวหน้าทีมทำแทน · `MIGRATE` ย้ายจากรุ่นก่อน |
| Ev_At | เวลาของเหตุการณ์ล่าสุดที่ใช้ (กันเหตุการณ์เก่าทับของใหม่) |
| Updated_At | เวลาแก้ไขล่าสุด |

### Loc_Checks — ประวัติทุกเหตุการณ์ของ Location (เพิ่มอย่างเดียว)
| คอลัมน์ | ความหมาย |
|---|---|
| Time / Project_ID / Device_ID / Location / Staff | เมื่อไร รอบไหน เครื่องไหน ที่ไหน ใคร |
| Event | `OPEN` `PAUSE` `CLOSE` `EDIT` · `EDIT_CONFLICT` · `TRANSFER` · `FLAG_RESOLVE` · `ADMIN_LOG_FAIL` (v2.3.8: สำรองบันทึกที่เขียน Admin_Log ไม่ติด) · `RELEASE` (v2.7.0: ปล่อยคืนเมื่อยิงป้ายผิดก่อนยิงสินค้า) · `SUBMIT` (ตั้งแต่ v2.7.0 = เครื่องออกจาก Location เพราะนับซ้อน / ถูกโอนออก) · `JOIN` `ADMIN_SUBMIT` มาจากระบบผู้ช่วยก่อน v2.7.0 |
| Dev_Lines / Dev_Qty | ยอดของเครื่องตามที่เครื่องส่งมา |
| Srv_Lines / Srv_Qty | ยอดของเครื่องนั้นที่เซิร์ฟเวอร์มี |
| Match | OK · MISMATCH · WAIT (ว่างสำหรับ OPEN/JOIN) |
| Up_To_Seq | Seq สูงสุดที่เหตุการณ์ครอบคลุม |
| Note | รายละเอียด เช่น "ปิดอัตโนมัติ — ยิงป้าย Location ถัดไป" (v2.7.4) · เหตุผลของหัวหน้าทีม · (ก่อน v2.7.0 มี "ส่งงานอัตโนมัติ", "กลับมาช่วยอีกครั้ง" ของระบบผู้ช่วยที่เลิกใช้แล้ว) |

## สรุปผลนับ (เฟส 3 · v2.4.0)

### Variance — ผลสรุปราย SKU ทุกครั้งที่กด "สรุปผลและบันทึก" (เพิ่มอย่างเดียว) 🔒

| คอลัมน์ | ความหมาย |
|---|---|
| Run · Time | ครั้งที่บันทึก (1, 2, …) · เวลา — ทุกครั้งต่อท้าย ดูย้อนได้ว่าผลต่างเปลี่ยนอย่างไร |
| Project_ID · SAP_File | รอบ · ไฟล์ SAP ที่ใช้เทียบ (ชื่อ + เวลาโหลด) |
| Material · Name | รหัสสินค้า (ยิงแต่ไม่มีใน Master = `BC:บาร์โค้ด`, Name = `(ไม่มีใน Master)`) |
| Book_Qty · Book_Source | ยอดบัญชี = SAP Unrestricted (UR) ของไฟล์ล่าสุด · ไม่มี SAP = POS |
| Device_Qty · Adjust_Qty · Final_Qty | นับจากเครื่อง · ปรับด้วยมือ (ผลรวมชีต Adjustments ของรหัสนั้น · v2.4.2) · ยอดสุดท้าย = นับ + ปรับ |
| Diff_Qty · Unit_Cost · Diff_Value | ต่าง = สุดท้าย − บัญชี · ต้นทุนต่อหน่วย · มูลค่าผลต่าง (บาท) |
| SAP_IT · SAP_QI · SAP_BL | สต็อกระหว่างทาง / รอตรวจ / ถูกบล็อก — ไม่รวมในยอดเทียบ แสดงไว้สอบถามเป็นกรณี |
| Locations | Location ที่นับได้และจำนวน เช่น `C3=2, D6=1` (เรียงแบบคน · v2.4.1 ทุกแถว · v2.4.0 เฉพาะแถวไม่มีใน Master) |
| Barcode | (v2.4.1) บาร์โค้ดทุกตัวของรหัส คั่นด้วยช่องว่าง · แถวไม่มีใน Master = บาร์โค้ดที่ยิง |

### Adjustments — บรรทัดปรับยอดด้วยมือ (v2.4.2 · เพิ่มอย่างเดียว เขียนผ่านฟอร์มในหน้า Admin) 🔒

| คอลัมน์ | ความหมาย |
|---|---|
| Adj_ID · Time · Project_ID | เลขที่ `ADJ-0001` (เรียงต่อ) · เวลาบันทึก · รอบ |
| Material · Name | รหัสสินค้า (ต้องมีใน Master) · ชื่อ |
| Qty | ± ชิ้น — ยอดสุดท้าย = นับจากเครื่อง + ผลรวม Qty ของรหัสนั้น (รวมบรรทัดกลับรายการ) |
| Reason · Note | `นับทวนกับพนักงานหน้าร้าน` / `สินค้าโอนระหว่างทาง` / `อื่น ๆ` (ต้องมี Note) / `กลับรายการ` (Note = เหตุผลที่กลับ) |
| Location | ไม่บังคับ · ถ้าระบุต้องมีในรอบ |
| Staff_Code · By | ผู้คีย์ (รหัสผู้ตรวจสอบที่เลือกในฟอร์ม) · อีเมลบัญชีที่กด |
| Ref_ID | เฉพาะบรรทัดกลับรายการ: เลขที่บรรทัดเดิม (กลับได้ครั้งเดียว) |
| Book_Qty · Final_Before · Final_After | ยอดบัญชี · ยอดสุดท้ายก่อนและหลังบรรทัดนี้ ณ ตอนบันทึก (หลักฐาน "ปรับเท่าบัญชีพอดี") |

### Dash_Data

ตัวเลขภาพรวมของการบันทึกครั้งล่าสุด: `SUMMARY_RUN` `BOOK_QTY` `FINAL_QTY` `DIFF_QTY` `DIFF_VALUE` `SKUS_OVER` `SKUS_SHORT` `UNMAPPED` `LOCATIONS_CLOSED` `SAP_FILE` `SUMMARY_SIG` (v2.4.1 ลายนิ้วมือของผล ใช้บอกว่าบันทึกครั้งนี้ตัวเลขเหมือนครั้งก่อน)

### Count_History — สรุปรอบที่ปิดแล้ว 🔒
`Project_ID` · `Count_Date` · `SAP_Qty` · `Net_Count` · `Diff_Qty` · `Diff_Value` · `Diff_Items` · `Edits` · `Archive_Link` · `Checksum` · `Final_Run` · `Lines` · `Closed_At` · `Closed_By` · `Round_Type` · `Archive_ID` (6 คอลัมน์หลังเพิ่มใน v2.5.2)

เขียนตอนปิดรอบ 1 แถวต่อรอบ (ไม่ล้าง) · `Checksum` = ลายนิ้วมือของ Count_Log / Adjustments / Variance ในไฟล์สำรอง (`Count_Log:xxxx|Adjustments:xxxx|Variance:xxxx`) ใช้ปุ่ม "ตรวจไฟล์สำรอง" เทียบว่าไฟล์สำรองถูกแก้หลังปิดรอบหรือไม่ · รหัสรอบที่มีในชีตนี้แล้ว เปิดรอบซ้ำไม่ได้

**ปิดรอบ (v2.5.2)** — สำเนาทั้งไฟล์ไปโฟลเดอร์ `Archive` ใต้ DRIVE_FOLDER_ID ชื่อ `ARCHIVED · <รอบ> [· รอบทดลอง] · ปิด <วันที่>` · ในไฟล์สำรอง: Admin_Log เหลือเฉพาะแถวของรอบนั้น · สถานะ `ARCHIVED` · ทุกชีตป้องกันแบบเตือน · เปิดดูใน Google Sheets หรือ File → Download → Microsoft Excel ได้
หลังไฟล์สำรองตรวจผ่าน ไฟล์หลักล้าง: Count_Log · Adjustments · Variance · Dash_Data · Locations · Loc_Members · Loc_Checks · Device_Checks · Device_Log · Quarantine · SAP_Snapshot · POS_Snapshot · Barcode_Map · Map_Decisions · SAP_POS_Compare · Master_Check · Device_Master · Import_Files และค่า Config ของรอบ · **เก็บไว้:** Staff · Devices · Count_History · Admin_Log · ไฟล์ใน Drive

## ตรวจสอบ

### Admin_Log — ทุกการกระทำของหัวหน้าทีมและเหตุการณ์สำคัญ (ห้ามแก้)
| คอลัมน์ | ความหมาย |
|---|---|
| Time / By | เวลา / อีเมลผู้ทำ (หรือระบบ) |
| Action | `SETUP` `OPEN_ROUND` `RESET_ROUND` `UPLOAD_SAP` `UPLOAD_POS` `DECIDE_CONFLICT` `ACK_WARNING` `APPROVE_MASTER` `SET_API_URL` `DEVICE_ADD` `DEVICE_PAIR_CODE` `DEVICE_PAIRED` `DEVICE_REVOKE` `DEVICE_ENABLE` `IMPORT_FILE` `ROUND_COUNTING` `QUARANTINE` `LOC_SUBMIT_FOR` `LOC_TRANSFER` `MIGRATE_MEMBERS` · `LOC_FLAG_RESOLVE` `LOC_FLAG_CLEARED` `INDEX_FIX` `RECONCILE` `ADMIN_LOG_WARN_ACK` · `<ACTION>_FAILED` (v2.3.8: บันทึกก่อนทำ แล้วทำไม่สำเร็จ) |
| Target / Detail | สิ่งที่ถูกกระทำ / รายละเอียด |
| Project_ID | รหัสรอบตอนบันทึก (v2.5.0) · แถวก่อน v2.5.0 ว่าง — หน้า Admin ใช้รอบจาก `OPEN_ROUND` ก่อนหน้า (อ่านอย่างเดียว ไม่เขียนกลับ) |

**Admin_Log เก็บต่อเนื่องข้ามรอบ ไม่ล้างตอนปิดรอบ** (ตัดสิน Q2 เฟส 4 · 17 พ.ย.) — หน้า Admin → บันทึก Admin แสดงเฉพาะรอบปัจจุบัน ติ๊ก "แสดงทุกรอบ" เพื่อดูทั้งหมด · ตอนปิดรอบ (v2.5.1) ไฟล์สำรองเก็บเฉพาะแถวของรอบนั้น
Action ที่เพิ่มใน v2.6–2.9.5: `ADJUST` / `ADJUST_REVERSE` (ปรับยอดด้วยมือ / กลับรายการ) · `SUMMARY_SAVE` · `PRINT_VARIANCE` (พิมพ์รายงานผลต่าง: ผลสรุปครั้งที่ n · v2.9.0) · `SET_STORE_NAME` (v2.9.0) · `SET_MANUAL_URL` (v2.9.5) · `LOC_RELEASE` (ปล่อย Location คืนเมื่อยิงป้ายผิด) · `LOC_DOUBLE_OPEN` · `DEVICE_REPAIRED` · `DEVICE_UNPAIRED` · `REVOKED_DEVICE_DATA` · `INDEX_REBUILD` · `INDEX_SAVE_FAIL` — รายการรหัสทั้งหมด 51 รหัสพร้อมชื่อไทยและสิ่งที่ควรดู อยู่ที่ `ACT_TH` ใน `gas/Admin.html` (แท็บบันทึก Admin แสดงชื่อไทยใต้รหัส · v2.9.3) และภาคผนวกของคู่มือ
Action ที่เพิ่มใน v2.5.3: `CONFIG_DEDUP` (ลบแถว Config ชื่อซ้ำตอนอัปเกรดโครงสร้าง)
Action ที่เพิ่มใน v2.5.2: `CLOSE_ROUND_START` (ผู้กด + ประเภท + ยอดแต่ละชีตก่อนสำรอง — บันทึกก่อนทำ) · `ARCHIVE_VERIFY` / `ARCHIVE_VERIFY_FAILED` (ผลตรวจไฟล์สำรอง: จำนวนแถวทุกชีต + checksum) · `CLOSE_ROUND_CLEAR` (ล้างชีตงาน) · `CLOSE_ROUND` (ปิดรอบเสร็จ + ลิงก์ไฟล์สำรอง) · `ARCHIVE_CHECK` (กด "ตรวจไฟล์สำรอง" ภายหลัง)
Action ที่เพิ่มใน v2.5.0: `COUNT_CLOSE` (ผู้กด + จำนวน Location ที่ยังไม่ปิด / เครื่องที่ยังไม่พร้อมตอนกด) · `COUNT_REOPEN` (ผู้กด + เหตุผล + จำนวนรายการที่รับระหว่างปิด) · `SYNC_AFTER_COUNT_CLOSE` (รับรายการระหว่างปิดการนับ · แยกจำนวนที่ยิงหลังเวลาปิด)
