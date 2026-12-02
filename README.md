# stockcount

ระบบตรวจนับสินค้าในร้านค้า (Stock Count System) แทน Honeywell Dolphin 60S

- Handheld: Zebra TC21 + PWA (เฟส 2)
- Backend: Google Apps Script + Google Sheets + Google Drive
- สเปกการออกแบบ: เอกสาร Docs "สเปกระบบตรวจนับสต๊อก" (ไม่เก็บใน repo)

> repo นี้เก็บเฉพาะโค้ด ไม่มีข้อมูลสต๊อก ต้นทุน รหัสลับ หรือ token ใด ๆ — ห้าม commit ไฟล์ SAP/POS จริง

## โครงสร้าง

| โฟลเดอร์ | เนื้อหา |
|---|---|
| `gas/` | โค้ด Apps Script: `Code.gs` (เซิร์ฟเวอร์/Admin), `Api.gs` (API ของเครื่อง), `Core.gs` (ตรรกะล้วน), `Admin.html` (หน้า Admin) |
| `app/` | เว็บแอป TC21 (PWA บน GitHub Pages): `index.html`, `app.js`, `db.js`, `sw.js`, `labels.html` (พิมพ์ป้าย) |
| `docs/` | เอกสารเทคนิคและคู่มือติดตั้ง (ดูหัวข้อเอกสาร) |
| `tests/` | ชุดทดสอบบน Node (ไม่ต้องใช้บัญชี Google) |

## เอกสาร

| เอกสาร | เนื้อหา |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | ภาพรวม Tech stack แผนภาพสถาปัตยกรรม ส่วนประกอบ หลักการออกแบบ สภาพแวดล้อม |
| [DATA-FLOW.md](docs/DATA-FLOW.md) | เส้นทางข้อมูลตั้งแต่ไฟล์ SAP/POS ถึงผลนับ และจุดควบคุม C1–C24 |
| [DATA-DICTIONARY.md](docs/DATA-DICTIONARY.md) | ทุกชีตและคอลัมน์ ความเชื่อมโยง ระดับความลับ |
| [API.md](docs/API.md) | API ของเครื่อง TC21 (action คำขอ คำตอบ ข้อผิดพลาด) + ฟังก์ชันฝั่งหน้า Admin |
| [UAT.md](docs/UAT.md) | สรุปผลทดสอบ UAT ทั้งหมด (รอบ 1–32) จัดตามหมวดความสามารถ: ทดสอบอะไร ผลอย่างไร พบอะไร แก้ในเวอร์ชันไหน |
| [DEPLOY-PHASE1.md](docs/DEPLOY-PHASE1.md) · [DEPLOY-PHASE2.md](docs/DEPLOY-PHASE2.md) | ติดตั้ง ตั้งค่า Deploy อัปเดตเวอร์ชัน DataWedge (ขั้นตอนสำหรับผู้ใช้อยู่ในคู่มือฉบับเต็ม) |
| [CHANGELOG.md](CHANGELOG.md) | ประวัติเวอร์ชันและวิธีอัปเดต |

เอกสารภายใน (ไม่อยู่ใน repo): สเปกการออกแบบ · การเข้าถึงและความปลอดภัย · Checklist ทดสอบ (ผลละเอียดทีละข้อ · รูปหน้าจอ) · **คู่มือวิธีการใช้งานฉบับเต็ม (PDF)** — เก็บใน Google Drive ของบัญชีระบบ เปิดได้จากปุ่ม ? วิธีใช้ ในหน้า Admin (ลิงก์อยู่ในชีต Config ไม่อยู่ในโค้ด)

## สถานะ

- [x] เฟส 1 — สร้างชีต, เปิดรอบ, นำเข้า SAP/POS, Barcode_Map, ตรวจความพร้อม, ตัดสินขัดแย้ง, อนุมัติ Master, เทียบ SAP กับ POS → [คู่มือติดตั้ง](docs/DEPLOY-PHASE1.md)
- [x] เฟส 2 — เว็บแอป TC21 (PWA), จับคู่เครื่อง, ตรวจความพร้อม, หน้านับ, แก้ยอด Location, คิวออฟไลน์, sync, export/นำเข้าไฟล์, พิมพ์ป้าย → [คู่มือติดตั้ง](docs/DEPLOY-PHASE2.md)
- [x] เฟส 3 — สรุปผลนับ, ปรับยอดด้วยมือ, ใบเดินตรวจ, หน้าตรวจสอบ (Audit), รายงานผลต่างลงนาม
- [x] เฟส 4 — ปิดการนับ, เงื่อนไขปิดรอบ K1–K7, สำรองไฟล์และตรวจไฟล์สำรอง, รอบที่ปิดแล้ว, วิธีใช้ในแอปและหน้า Admin, คู่มือฉบับเต็ม
- [ ] เฟส 5 — ทีมทดลองใช้จริงร่วมกัน (รอบ `PILOT`)
- เวอร์ชันปัจจุบัน: **ระบบ 2.9.5** (Code.gs · Api.gs · แอป TC21) · **หน้า Admin 2.10.1** (หน้าตาอย่างเดียว) — ดู [CHANGELOG.md](CHANGELOG.md)
- UAT ผ่านแล้ว 32 รอบ (ล่าสุด 30 พ.ย. 2026) — สรุปใน [docs/UAT.md](docs/UAT.md)

## ทดสอบ

```bash
cd tests && npm install
node run.js                     # ข้อมูลสังเคราะห์
SAMPLE_SAP=/path/ZMMD002A.xls SAMPLE_POS=/path/Stock_Shop_POS.xls node run.js      # + ไฟล์จริง
SAMPLE_SAP=... SAMPLE_POS=... node gas-mock.js   # จำลอง Apps Script ทั้ง flow
SAMPLE_SAP=... SAMPLE_POS=... node api-test.js   # API ของเครื่อง (+ SAMPLE_DOLPHIN=ไฟล์ Dolphin)
SAMPLE_SAP=... SAMPLE_POS=... node multi-test.js # หลายเครื่องนับ Location เดียวกัน (โอนการดูแล · เปิดซ้อน · ปล่อยคืน)
SAMPLE_SAP=... SAMPLE_POS=... node close-test.js # ปิดการนับ + เงื่อนไขปิดรอบ K1–K7 ครบทุกข้อ (v2.5.0)
SAMPLE_SAP=... SAMPLE_POS=... node closeround-test.js # ปิดรอบ: สำรอง → ตรวจไฟล์สำรอง → ล้างชีตงาน · ค้างกลางทาง · โหมดทดสอบ (v2.5.2)
node config-test.js                              # Config ชื่อซ้ำ + อัปเกรดโครงสร้างชีตพร้อมกัน (v2.5.3)
SAMPLE_SAP=... SAMPLE_POS=... node staff-test.js # จัดการพนักงาน · staffRev · พร้อมรอบนี้ (v2.5.5)
SAMPLE_SAP=... SAMPLE_POS=... node mock-server.js &   # เซิร์ฟเวอร์จำลอง http://localhost:8787/app/
python3 e2e.py                                   # E2E เว็บแอปด้วย Chrome (Playwright)
python3 e2e_multi.py                             # E2E สองเครื่อง (รัน mock-server ใหม่ก่อน)
SAMPLE_SAP=... SAMPLE_POS=... node index-test.js    # ดัชนี Count_Log ให้ผลเท่ากับอ่านทั้งชีต (v2.3.0)
SAMPLE_SAP=... SAMPLE_POS=... node audit-test.js    # หน้าตรวจสอบ: ค้นตาม SKU / Location / ผู้ตรวจ (v2.6.0)
SAMPLE_SAP=... SAMPLE_POS=... node variance-test.js # สรุปผล · รายงานผลต่าง · เตือนตอนปิดรอบ · ผลตรวจล้าสมัย (v2.9.x)
SAMPLE_SAP=... SAMPLE_POS=... node perf-test.js     # วัดงานฝั่งเซิร์ฟเวอร์ตอนข้อมูลเต็มรอบ (~11,000 แถว)
python3 admin-ui.py                              # หน้า Admin ด้วย Chrome (แท็บ · กล่อง · หน้าพิมพ์)
```
