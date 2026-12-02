# API ของระบบ (API_VERSION 2 · ระบบ v2.9.5 · หน้า Admin v2.10.1)

เอกสารนี้มี 2 ส่วน: **(ก) API ของเครื่อง TC21** (`gas/Api.gs` ผ่าน Web app) และ **(ข) ฟังก์ชันฝั่งหน้า Admin** (`gas/Code.gs` เรียกผ่าน `google.script.run` — ท้ายเอกสาร)

## (ก) API ของเครื่อง TC21

Web app ของ Apps Script (`gas/Api.gs`) Deploy แบบ **Execute as: Me · Who has access: Anyone**
URL ลงท้าย `/exec` ตั้งไว้ใน `app/config.json` (`apiUrl`) และชีต Config (`API_URL`)
การเข้าถึงไม่ได้พึ่งการซ่อน URL: ทุก action ยกเว้น `ping` และ `pair` ต้องมี device token

## รูปแบบคำขอ

- `POST` เนื้อหาเป็น JSON ส่งด้วย `Content-Type: text/plain` (เลี่ยง CORS preflight ซึ่ง Apps Script ไม่รองรับ)
- ทุกคำขอมี `action` และ (ยกเว้น ping/pair) `deviceId`, `token`, `appVersion`

```json
{ "action": "sync", "deviceId": "TC21-01", "token": "<64 ตัวอักษร>", "appVersion": "2.2.0", "entries": [], "events": [] }
```

- ทุกคำตอบมี `ok`, `serverTime` (ms), `serverVersion` (เช่น `2.2.0`)
- ผิดพลาด: `{ "ok": false, "error": "<CODE>", "message": "<ข้อความภาษาไทย>" }`

`GET ?action=ping` → `{ ok, serverTime, api, serverVersion }` (ใช้ปุ่มทดสอบในหน้า Admin)

## สรุป action

| action | ต้องมี token | ใช้ตอนไหน | เขียนข้อมูล |
|---|---|---|---|
| `ping` | ไม่ | ทดสอบการเชื่อมต่อ | — |
| `pair` | ไม่ (ใช้รหัสจับคู่) | ตั้งเครื่องครั้งแรก / จับคู่ใหม่ | Devices, Admin_Log |
| `bootstrap` | ใช่ | เปิดแอป / ตรวจความพร้อม | Devices (Last_Sync) |
| `master` | ใช่ | โหลดรายการบาร์โค้ดที่อนุมัติ | — |
| `stock` | ใช่ | โหลดยอดบัญชีต่อสินค้า (แสดงในช่อง SKU) | — |
| `sync` | ใช่ | ส่งรายการนับและเหตุการณ์ Location ทุก 2–3 วินาทีเมื่อมีของค้าง | Count_Log, Quarantine, Locations, Loc_Members, Loc_Checks, Devices |
| `locInfo` | ใช่ | เปิด Location / ดูยอดรวม / ก่อนแก้ยอดหรือปิด | Loc_Members (ย้ายข้อมูลครั้งแรก) |
| `myLocs` | ใช่ | หน้า Location ที่นับแล้ว / หลังจับคู่ใหม่ | — |
| `sku` | ใช่ | ⋮ → ค้นหา SKU (v2.4.1) | — |
| `check` | ใช่ | ส่งผลตรวจความพร้อม | Device_Checks, Devices |
| `hello` | ใช่ | รายงานตัวทุก 1 นาที (v2.2.2) | CacheService เท่านั้น (ไม่เขียนชีต) |
| `staff` | ใช่ | รายชื่อผู้ตรวจสอบล่าสุด (v2.5.5): `staffRev` ไม่ตรง / ยิงบัตรที่ไม่รู้จัก | — |
| `unpair` | ใช่ | ผู้ใช้กด "ยกเลิกการจับคู่เครื่องนี้" (v2.2.2) | Devices (ล้าง token), Admin_Log |
| `locStatus` | ใช่ | แอปรุ่นก่อน 2.2.0 (เก็บไว้ให้เข้ากันได้) | — |

---

## pair
คำขอ: `{ action, deviceId, code, appVersion }` — `code` = รหัส 6 หลักจากหน้า Admin (อายุ 30 นาที)

คำตอบ: `{ ok, deviceId, token, deviceName, maxSeqAll }`
- `token` ส่งครั้งเดียว เซิร์ฟเวอร์เก็บเฉพาะ SHA-256 · token เดิมของเครื่องใช้ไม่ได้ทันที
- `maxSeqAll` = Seq สูงสุดที่เซิร์ฟเวอร์เคยได้รับจากเครื่องนี้ (ทุกรอบ) เครื่องต้องเริ่ม Seq ต่อจากเลขนี้

ข้อผิดพลาด: `UNKNOWN_DEVICE` · `DEVICE_DISABLED` · `NO_PAIR_CODE` (ไม่มี/หมดอายุ) · `BAD_PAIR_CODE` (ผิดครบ 5 ครั้ง รหัสถูกยกเลิก)

### pair: เครื่องเดิมกลับมาหลังถูกยกเลิก (v2.2.3)
คำขอเพิ่ม `pendingCount, pendingFrom, pendingTo, staff` (ไม่บังคับ) เพื่อบันทึกใน Admin_Log
- ถ้าเครื่องมี Revoked_At และยังไม่มี Repaired_At → ตั้ง Repaired_At = เวลาจับคู่ และบันทึก `DEVICE_REPAIRED`
- แอปเรียกจากหน้า "เครื่องนี้ถูกยกเลิก" → จับคู่ใหม่ (เก็บข้อมูลเดิม) · รายการค้างส่งต่อด้วย sync ตามปกติ (ตัดซ้ำด้วย Log_ID)
- sync: รายการที่ scanTime อยู่ในช่วง Revoked_At–Repaired_At → `REVOKED_DEVICE_DATA` · เหตุผล LOST → Flag_Check "ต้องตรวจซ้ำ"
- แอปจำสถานะถูกยกเลิก (`BAD_TOKEN` / `DEVICE_DISABLED` / `UNKNOWN_DEVICE` จาก action ใดก็ได้ยกเว้น pair) และหยุดรับการยิงจนกว่าจะจับคู่สำเร็จ

## bootstrap
คำตอบ:
```json
{
  "ok": true,
  "project": { "id": "2026Q4", "countDate": "2026-11-04", "status": "COUNTING" },
  "master": { "approved": true, "hash": "<checksum>", "version": 3, "count": 2330 },
  "staff": [{ "code": "EMP-X", "name": "…", "role": "…" }],
  "stockVersion": "<SAP_UPLOADED_AT>|<POS_UPLOADED_AT>",
  "device": { "id": "TC21-01", "name": "…", "maxSeq": 120, "received": 120, "gaps": [], "maxSeqAll": 120 }
}
```
`master.approved` เป็น false เมื่อ Master ที่อนุมัติไม่ใช่ของรอบนี้ หรือข้อมูลเปลี่ยนหลังอนุมัติ

## master
คำตอบ: `{ ok, projectId, hash, version, rows: [[barcode, material, custMat, name], …] }` — แถวที่ barcode ว่าง = สินค้าป้อนเอง
เครื่องคำนวณ checksum เองเทียบกับ `hash` ก่อนใช้ · ข้อผิดพลาด: `MASTER_NOT_APPROVED`

## stock
คำตอบ: `{ ok, projectId, version, source: "SAP"|"POS", rows: [[material, bookQty], …] }`
เครื่องโหลดใหม่เมื่อ `stockVersion` จาก bootstrap/sync เปลี่ยน (เช่น อัปโหลด SAP หลังเริ่มนับ)

## sync
คำขอ:
```json
{
  "entries": [{
    "logId": "TC21-01-000121", "seq": 121, "projectId": "2026Q4", "staff": "EMP-X",
    "location": "A1", "barcode": "<13 หลัก>", "material": "<รหัสสินค้า>", "qty": 1,
    "type": "SCAN", "refId": "", "reason": "", "note": "", "scanTime": "2026-11-04 10:15:02",
    "basis": null
  }],
  "events": [{
    "id": "TC21-01-E1762412345678", "type": "CLOSE", "projectId": "2026Q4", "location": "A1", "staff": "EMP-X",
    "time": "2026-11-04 10:30:00", "lines": 42, "qty": 57, "fromSeq": 1, "upToSeq": 121, "total": 57, "auto": false, "at": 1762412345678
  }]
}
```

**entries** (สูงสุด ~20 รายการต่อครั้ง เรียงตาม Seq)
| ฟิลด์ | กติกา |
|---|---|
| logId | ต้องเท่ากับ `<deviceId>-<seq 6 หลัก>` |
| type | `SCAN` `MANUAL` `VOID` `RECOUNT_SET` (ผู้ดูแลแก้ยอดรวม) `SELF_SET` (ผู้ช่วยแก้ยอดของตัวเอง v2.3.1) (สงวนไว้: `FOUND` `SWAP` `SALE` `HOLD`) |
| qty | ตัวเลข |qty| ≤ 100,000 ติดลบได้สำหรับรายการปรับ |
| location | จำเป็น (ยกเว้น SALE) ปรับรูปแบบเป็นตัวอักษร + เลข ไม่มี 0 นำหน้า |
| barcode / material | ต้องมีอย่างน้อยหนึ่งค่า |
| refId | Log_ID ที่ถูกยกเลิก (VOID) |
| basis | RECOUNT_SET: ยอดรวม SKU ทุกเครื่องที่เห็นตอนแก้ · SELF_SET: ยอดของเครื่องนี้ (นับจากล้าง Location ครั้งล่าสุด) ที่เห็นตอนแก้ |

**events** (ส่งตามลำดับ `at` หยุดที่เหตุการณ์แรกที่ยังรอ)
| type | ความหมาย |
|---|---|
| `OPEN` | เปิด Location (เซิร์ฟเวอร์ตัดสินเป็นผู้ดูแลหรือผู้ช่วย) |
| `JOIN` | (ก่อน v2.7.0) เข้าร่วมเป็นผู้ช่วย — เซิร์ฟเวอร์ยังรับจากแอปรุ่นเก่า |
| `SUBMIT` | (ก่อน v2.7.0) ผู้ช่วยส่งงาน · ตั้งแต่ v2.7.0 = เครื่องออกจาก Location (นับซ้อน / ถูกโอนออก) |
| `PAUSE` | ผู้ดูแลออกไปที่อื่นชั่วคราว |
| `CLOSE` | ผู้ดูแลปิด (`total` = ยอดรวมทุกเครื่องที่เห็น) · `auto: true` (v2.7.4) = แอปปิดให้เองเพราะยิงป้าย Location ถัดไป → Loc_Checks หมายเหตุ "ปิดอัตโนมัติ — ยิงป้าย Location ถัดไป" (ไม่ส่งคำเตือนกลับเครื่อง) · เครื่องที่ไม่ใช่ผู้ดูแลกดปิด = ออกจาก Location (บันทึกเป็น `SUBMIT`) |
| `EDIT` | มีการแก้ยอด/ยกเลิกการแก้ใน Location |

`lines`/`qty` = ยอดของเครื่องนี้ใน Location · `fromSeq`–`upToSeq` = ช่วง Seq ทั้งเครื่องที่ต้องได้รับครบก่อนตัดสิน

คำตอบ:
```json
{
  "ok": true,
  "accepted": ["TC21-01-000121"], "duplicate": [], "quarantined": [],
  "rejected": [{ "logId": "…", "reason": "BAD_QTY" }],
  "events": [{ "id": "…", "location": "A1", "match": "OK", "srvLines": 42, "srvQty": 57, "role": "OWNER", "owner": "TC21-01", "state": "CLOSED" }],
  "seq": { "count": 121, "min": 1, "max": 121, "gaps": [] },
  "masterHash": "<checksum>", "stockVersion": "…"
}
```
- `duplicate` = มีอยู่แล้ว (ถือว่าส่งสำเร็จ) · `quarantined` = รอบไม่ตรงหรือรอบปิดแล้ว ไม่รวมยอด · `rejected` = ข้อมูลผิดรูปแบบ
- เหตุผลที่ rejected: `BAD_ENTRY` `BAD_SEQ` `BAD_LOG_ID` `BAD_TYPE` `BAD_QTY` `NO_LOCATION` `NO_ITEM`
- `match`: `OK` ตรง · `MISMATCH` ไม่ตรง · `WAIT` ยังได้รับไม่ครบ (เครื่องส่งเหตุการณ์ซ้ำทุก 30 วินาที) · `OPEN` สำหรับ OPEN/JOIN · `SKIP` รอบไม่ตรง
- `masterHash` / `stockVersion` เปลี่ยน = เครื่องรู้ว่าต้องโหลด Master หรือ Stock ใหม่

ข้อผิดพลาด: `BUSY` (มีเครื่องอื่นเขียนอยู่เกิน 25 วินาที เครื่องลองใหม่เอง)

```mermaid
sequenceDiagram
  participant T as TC21 (IndexedDB)
  participant A as Api.gs
  participant S as Sheets
  T->>T: ยิง → บันทึก entry (Seq ถัดไป) → เสียง/จอเขียว
  T->>A: sync (entries ค้าง ≤ 20 + events ที่ถึงคิว)
  A->>A: ScriptLock · ตรวจ token · ตรวจรูปแบบ · กันซ้ำด้วย Log_ID
  A->>S: Count_Log / Quarantine (append)
  A->>S: Loc_Members · Loc_Checks · Locations
  A-->>T: accepted / duplicate / rejected / events(match, role)
  T->>T: ตัดรายการที่ส่งสำเร็จ · WAIT = ลองใหม่ใน 30 วินาที
```

## locInfo
คำขอ: `{ location }`

คำตอบ:
```json
{
  "ok": true, "location": "D80", "status": "กำลังนับ", "flag": "",
  "owner": { "device": "TC21-02", "staff": "EMP-X", "name": "…", "role": "OWNER", "state": "COUNTING", "lines": 2, "qty": 2, "lastTime": "…" },
  "me": { "device": "TC21-03", "role": "HELPER", "state": "COUNTING", "match": "", "qty": 3 },
  "members": [ /* รูปแบบเดียวกับ owner ทุกเครื่อง */ ],
  "others": { "items": [["<material หรือ BC:barcode>", "<material>", "<barcode>", 2, 2]], "qty": 2 },
  "total": 5,
  "clr": 0,
  "edits": { "<material หรือ BC:barcode>": { "oe": 1, "by": "TC21-03", "at": "2026-11-11 10:21:00" } }
}
```
`clr` (v2.3.1) = Seq ของเครื่องนี้ตอนผู้ดูแลล้าง Location ครั้งล่าสุด — "ยอดของฉัน" ของผู้ช่วยนับเฉพาะรายการที่ Seq มากกว่านี้
`edits` (v2.3.1) = SKU ที่มีการแก้: `oe` = ผู้ดูแลแก้ยอดรวมแล้ว (ผู้ช่วยแก้ของตัวเองไม่ได้) · `by`/`at` = การแก้ล่าสุด (เครื่องอื่นใช้เตือนก่อนแก้)
`others.items[i][4]` (v2.3.6) = ยอดเครื่องอื่นนับหลังล้าง Location ครั้งล่าสุด (ใช้แสดงแยก "เครื่องอื่น") · `[3]` = ยอดเต็ม (ใช้รวมยอด) · `members[i].sc` = ยอดของเครื่องนั้นหลังล้าง

`others` = ยอดต่อ SKU ของ**เครื่องอื่น**ตามที่เซิร์ฟเวอร์มี เครื่องรวมกับยอดในเครื่องตัวเองเป็นยอดรวมทุกเครื่อง (รวมรายการที่ยังไม่ได้ส่ง)
`owner` = null แปลว่ายังไม่มีใครเปิด · `me` = null แปลว่าเครื่องนี้ยังไม่เคยร่วม
**v2.7.0 — 1 Location = 1 เครื่อง (ไม่มีผู้ช่วย):** `owner` เป็นเครื่องอื่น → แอปปฏิเสธเสมอ (กล่องบอกใครนับ / พัก / ปิดแล้ว / คนเดิมย้ายเครื่อง) · `allowJoin` และ Config `ALLOW_JOIN` ถูกลบ
**v2.7.1:** ผล sync ของเหตุการณ์ที่ได้ `role: HELPER` มี `ownerLabel` = "ชื่อพนักงาน (เครื่อง)" ของผู้ดูแล ใช้แสดงในกล่องเปิดซ้อน · โอนการดูแลไปเครื่องที่ยังไม่มีแถวใน Location นั้น → `Staff` = รหัสพนักงานล่าสุดของเครื่องนั้นในรอบ
`members[i].role = HELPER` ยังมีในข้อมูล = เครื่องที่มีข้อมูลใน Location แต่ไม่ใช่ผู้ดูแล (ถูกโอนออก / เปิดซ้อน) ไม่ใช่ผู้ช่วย
**sync — OPEN / JOIN ซ้อน:** เครื่องที่ไม่ใช่ผู้ดูแลส่ง OPEN (เปิดตอนออฟไลน์) หรือ JOIN (แอปรุ่นเก่า) → รับข้อมูลไว้ (`role: HELPER`) + ติด `Flag_Check` "ต้องตรวจซ้ำ: นับซ้อน …" (ครั้งเดียวต่อเครื่องจนกว่าธงจะถูกปิด) + System_Log `LOC_DOUBLE_OPEN` → แอปแจ้งให้หยุดยิงและส่ง `SUBMIT` (auto) ออกจาก Location
**sync — PAUSE ปล่อยคืน (v2.7.0):** ผู้ดูแลส่ง PAUSE โดย `lines = 0` · ผลตรวจ OK · ไม่มีรายการของเครื่องใดใน Location · ไม่มีเครื่องอื่น · ไม่มีธง → ลบแถว Loc_Members / Locations · คำตอบ `state: "RELEASED"` · Loc_Checks `RELEASE` · System_Log `LOC_RELEASE` (ยิงป้ายผิด ไม่ล็อก Location)
**ลบใน v2.7.0:** `apiLocSubmitFor` (ส่งงานแทน) — กรณีเครื่องเสียใช้ `apiLocTransfer` (โอนการดูแล) แล้วนับต่อ หรือล้างนับใหม่ถ้ามีค้างส่ง

## myLocs
คำตอบ: `{ ok, locs: [{ location, role, state, match, status, total, devices, flag, owner, mineSc, closedTime, closeTotal, helpers, helpersDone }], names: ["A1", "D80", …], at }`
- (v2.3.7) `mineSc` ยอดของเครื่องนี้หลังล้าง Location ครั้งล่าสุด · `closedTime` / `closeTotal` เวลาและยอดตอนปิด (ยังไม่ปิด = `""` / `null`) · `helpers` / `helpersDone` จำนวนผู้ช่วย / ที่ส่งงานแล้ว · `at` เวลาเซิร์ฟเวอร์ (แอปเก็บไว้แสดง "ยอดจากเซิร์ฟเวอร์เมื่อ" ตอนออฟไลน์)
- `locs` = Location ที่เครื่องนี้เคยร่วมในรอบนี้ (ใช้คืนบทบาทหลังจับคู่ใหม่)
- `names` = ชื่อ Location ทั้งรอบ (ใช้เตือนเมื่อพิมพ์ชื่อที่ไม่เคยมี)

## sku (v2.4.1)
คำขอ: `{ q }` = บาร์โค้ด หรือรหัสสินค้า (ตัวเล็กได้)
คำตอบ: `{ ok, q, key, mapped, material, name, barcodes: [..], book, dev, adj, final, diff, it, qi, bl, locs: [[Location, ชิ้น, สถานะ]], locStr, at }`
- (v2.4.2) `adj` ยอดปรับด้วยมือ (ชีต Adjustments) · `final = dev + adj` · `diff = final − book` · `locStr` = `"C3=2, D6=1"`
- `dev` = ยอดนับทุกเครื่องที่เซิร์ฟเวอร์มี (ดัชนี · ไม่ถือล็อก) · `locs` เรียงแบบคน ไม่รวม Location ที่ยอด SKU นี้เป็น 0
- ไม่มีใน Master: `mapped = false`, `key = "BC:<บาร์โค้ด>"`, `book` / `diff` = `null` (ยังเห็น Location ที่ยิง)
- ไม่ส่งต้นทุน / มูลค่า · `q` ว่าง → `BAD_REQUEST`

## check
คำขอ: `{ staff, items: [{ title, result: "OK"|"WARN"|"FAIL", detail }] }` → คำตอบ `{ ok, pass }` (ไม่มี FAIL = ผ่าน)

## เวลาตอบ (v2.2.6)
- ทุกคำตอบมี `ms` = เวลาทำงานที่เซิร์ฟเวอร์ · `sync` มี `lockWait` (รอคิวล็อก) และ `lockHold` (ถือล็อก) เป้าขั้น C: lockHold ≤ 500 ms
- `sync` มี `prof` (v2.3.0) แยกเวลาในช่วงถือล็อก (ms): `index` เปิดดัชนี · `append` เขียนแถว · `events` เหตุการณ์ Location · `refresh` ปรับสถานะ Location · `save` เก็บดัชนี · `flush` · `rebuilt: 1` = สร้างดัชนีใหม่จากชีตในคำขอนี้
- การอัปเดตแถวเครื่องใน Devices (Last_Seq / Last_Sync) และ heartbeat ทำหลังปล่อยล็อก (v2.3.0)
- แอปแยกข้อผิดพลาด: `NETWORK` (ส่งไม่ออก = ออฟไลน์ ไฟแดง) · `TIMEOUT` (เกินเวลารอ) / `BAD_REPLY` (Google ตอบเป็น HTML) / `BUSY` / `SERVER_ERROR` = เซิร์ฟเวอร์ช้าหรือมีปัญหา ไฟส้ม ทำงานต่อ
- `locInfo` รอได้ 10 วินาที · ถามทุก 15 วินาที (8 วินาทีตอนผู้ดูแลรอผู้ช่วย) ไม่ถามซ้อน ไม่หยุดเมื่อช้า
- `hello` ส่ง `perf` (สรุปเวลาตอบต่อชนิดคำขอ ตั้งแต่เปิดแอป) → เก็บใน heartbeat → หน้า Admin คอลัมน์ "ติดต่อล่าสุด"
- เหตุการณ์ Location ที่ตัดสินแล้ว (ไม่ใช่ WAIT) จำผลไว้ 6 ชม. (CacheService `ev_<เครื่อง>_<id>`) — ส่งซ้ำได้ผลเดิม ไม่บันทึก Loc_Checks ซ้ำ

## hello (v2.2.2)
คำขอ: `{ pending, location }` → `{ ok, round, project }` (v2.5.0: `round` = ROUND_STATUS ให้เครื่องรู้ว่าปิด / เปิดการนับภายใน 1 นาที · `sync` ตอบ `round` ด้วย)
- เก็บ `{ at, pending, loc }` ใน CacheService key `hb_<Device_ID>` อายุ 6 ชม. ไม่เขียนชีตและไม่ใช้ล็อก
- (v2.9.0) แอปรายงานตัว **ทันที** เมื่อปลุกจอ / กลับเข้าแอป (กันถี่ไม่เกิน 1 ครั้ง / 5 วินาที) นอกจากรอบปกติทุก 1 นาที — ใช้กับขั้นที่ 1 ปิดรอบ (K3: ต้องมีสัญญาณหลังปิดการนับและค้างส่ง 0)
- `sync` บันทึกค่าเดียวกันด้วย (`pendingAfter` = จำนวนที่ยังค้างหลังชุดนี้)
- หน้า Admin → เครื่อง TC21 → คอลัมน์ "ติดต่อล่าสุด": แดงเมื่อไม่ติดต่อเกิน 10 นาทีและครั้งล่าสุดรายงานว่ามีค้าง, เหลืองเมื่อไม่ติดต่อเกิน 10 นาที
- เครื่องที่ถูกยกเลิกจะได้ `DEVICE_DISABLED` / `BAD_TOKEN` ภายใน 1 นาที และขึ้นแถบแดงทันที
- ข้อจำกัด: ถ้าเครื่องออฟไลน์แล้วยิงต่อ เซิร์ฟเวอร์จะเห็นจำนวนค้างของครั้งสุดท้ายที่ติดต่อได้ ไม่ใช่ของปัจจุบัน

## เครื่องข้ามรอบ · รายชื่อผู้ตรวจสอบ (v2.5.5)
- `hello` → `{ ok, round, project, staffRev }` · `sync` ตอบ `round` และ `project` · `bootstrap` เพิ่ม `staffRev`, `closedProjects` (รอบใน Count_History)
- `project` ไม่ตรงกับรอบในเครื่อง → แอปหยุดยิง กล่อง "เปิดรอบใหม่แล้ว" จนกว่าจะตรวจความพร้อมใหม่ · เข้ารอบใหม่ → ล้างผู้ตรวจสอบที่ยิงไว้ · ล้างรายการของ `closedProjects` ที่ส่งครบแล้ว
- `staff` → `{ ok, staff:[{code,name,role}], staffRev }` (เฉพาะ Active) · `staffRev` = hash ของรายชื่อ (เปลี่ยนเมื่อเพิ่ม / แก้ / ปิดใช้)
- `check` รับ `project` → `Devices.Check_Project`
- หน้า Admin: `apiStaffState()` · `apiStaffAdd(by, code, name, role)` · `apiStaffEdit(by, code, name, role)` · `apiStaffActive(by, code, on, why)` · `apiDevicesState()` คืน `ready: { ok, why[] }` ต่อเครื่อง · v2.7.1 เพิ่ม `incidents: { "TC21-01": 2, … }` = จำนวนแถว Device_Log ของรอบนี้ต่อเครื่อง

## หน้า Admin อ่านอย่างเดียว (v2.5.6)
- `apiAdminLog(round, q, offset)` → `{ rows, total, offset, round, q, rounds:[{p,n}] }` · round = รหัสรอบ หรือ `*` ทุกรอบ · ค้นคำทุกคอลัมน์ · 100 แถวต่อครั้ง ใหม่ก่อน · ไม่ใช้ล็อก
- `apiRoundStatus()` → `{ projectId, status, statusTh }` · อ่าน Config อย่างเดียว · หน้า Admin ถามทุก 30 วินาทีระหว่าง SETUP
- `apiStaffEdits()` (v2.6.1) → `{ rows:[{ code, name, devices, lines, scan, manual, voids, edits, clears, changes, pct, first, last, flag }], pct, min }` · แก้ = ยกเลิก + แก้ยอด + ล้าง Location (ครั้ง) · flag เมื่อ pct ≥ 10 และ changes ≥ 3 · อ่านอย่างเดียว
- `apiDeviceIncidents()` (v2.6.1) → `{ rows:[{ device, verdict: ok|warn|bad, why[], incidents:[{ type, th, time, what, how, res }], gaps, pending, lastAt }], total, silentMin }` · อ่านอย่างเดียว
- sync (v2.6.1): body เพิ่ม `incidents:[{ id, type, project, staff, start, end, minutes, scans, pending, drainedAt, detail }]` (≤ 20) → ตอบ `incidentsAck:[id]` (รวมที่ซ้ำ/รอบอื่น/ทิ้ง) · เขียน Device_Log ในล็อกเดียวกับ Count_Log
- `apiAudit(kind, q, opt)` (v2.6.0) · kind = `sku` / `loc` / `staff` · opt = `{ pick, edits, offset }` → `{ project, status, at, head, lines, total, all, editCount, offset, page }` · SKU พบหลายตัว → `{ choices:[[Material, ชื่อ, บาร์โค้ด]], choiceTotal }` · ไม่มีรอบ → `{ none }` · รอบปิดแล้ว → `{ closed, url }` · อ่านอย่างเดียว ไม่ล็อก ไม่เขียนชีต · 200 บรรทัดต่อครั้ง เรียงตามเวลายิง
- `apiGetState().log.rounds` = รอบทั้งหมดใน Admin_Log (ช่องเลือกรอบ)
- เครื่อง: `locInfo` รอ 15 วินาทีเมื่อผู้ใช้รอ · 25 วินาทีเมื่อถามเป็นรอบเบื้องหลัง

## ปิดการนับ (v2.5.0)
- `ROUND_STATUS = COUNT_CLOSED`: `sync` ยังรับรายการเข้า Count_Log ตามปกติ (ค้างส่งจากก่อนปิด ไม่กักไว้ใน Quarantine) · เหตุการณ์ SUBMIT / PAUSE / CLOSE รับตามปกติ
- รายการที่รับระหว่างปิด → นับใน Script Properties `AFTER_COUNT_CLOSE` และบันทึก `SYNC_AFTER_COUNT_CLOSE` · รายการที่ `scanTime` ≥ `COUNT_CLOSED_AT` นับเป็น "ยิงหลังเวลาปิด" (เครื่องยังไม่รู้ว่าปิด เช่น ออฟไลน์)
- แอป: รู้สถานะจาก bootstrap / sync / hello (จำใน `boot.project.status` ใช้ตอนออฟไลน์) · ปิดแล้ว → กล่องกลางจอ "ปิดการนับแล้ว" · ไม่รับการยิงสินค้า ป้อนเอง ยกเลิกล่าสุด แก้ / ล้าง / ย้อนยอด และเปิด Location ใหม่ · ยังกลับเข้า Location ที่เครื่องนี้ พัก / กำลังนับ อยู่ได้ เพื่อกด "ปิด Location" / "ส่งงาน" · ค้นหา SKU ได้
- หน้า Admin: `apiCountClose(staff)` · `apiCountReopen(staff, why)` · `apiCloseCheck()` (K1–K7 ดูอย่างเดียว)
- K3 (v2.5.1): heartbeat ต้องมาหลัง `COUNT_CLOSED_AT` (เทียบเวลาเป็นข้อความรูปแบบเดียวกับ `now_()`) — เครื่องได้สถานะปิดในคำตอบครั้งนั้น จึงยิงเพิ่มไม่ได้อีก

## ปิดรอบ (v2.5.2)
- `ROUND_STATUS = CLOSING / CLOSED`: `sync` กักรายการไว้ใน Quarantine (ไม่เข้า Count_Log) · คำตอบมี `round` บอกสถานะ
- แอป: รู้สถานะแล้วขึ้นกล่องกลางจอ "ปิดรอบแล้ว" · ยิงไม่ได้ทุกอย่าง (เหมือนปิดการนับ) · รอเปิดรอบใหม่ แล้ว ⋮ → ตรวจความพร้อมใหม่
- หน้า Admin: `apiOpenRound(projectId, countDate, roundType)` (`REAL` / `PILOT` บังคับ · รหัสที่อยู่ใน Count_History ใช้ซ้ำไม่ได้) · `apiCloseCheckFast()` (K1–K7 ไม่คำนวณผลสรุปใหม่ · การ์ดเรียกเอง) · `apiCloseRound(staff, confirm, test)` (`confirm` ต้องเท่ากับรหัสรอบ หรือ `ล้างข้อมูลทดสอบ <รอบ>` ในโหมดทดสอบ · `CLOSING` = ทำต่อจากที่ค้าง) → `{ state, closed }` · `apiVerifyArchive(projectId)` → `{ ok, rows:[{sheet, rows, ok}], cfgOk, url, at }`
- `apiGetState()` เพิ่ม `round.type / typeTh / testAllowed / archived / archivedType / closeType` และ `history` (Count_History ล่าสุดก่อน)
- ไฟล์สำรอง (`ARCHIVED`): ทุกคำสั่งที่เขียนข้อมูล (withLock_ / logAdmin_) ถูกปฏิเสธ

## unpair (v2.2.2)
คำขอ: `{ staff }` → `{ ok }` · ล้าง Token_Hash/Pair_Code ของเครื่อง ลบ heartbeat และบันทึก `DEVICE_UNPAIRED` ใน Admin_Log
- แอปยอมให้กดได้เมื่อไม่มีรายการและเหตุการณ์ค้างส่งเท่านั้น
- ติดต่อเซิร์ฟเวอร์ไม่ได้ → แอปถามยืนยัน และบอกให้แจ้งหัวหน้าทีมกด "ยกเลิกเครื่อง" ในหน้า Admin
- หลังยกเลิก แอปล้างบทบาท/ผล Location ของรอบนี้และผู้ตรวจสอบ (รายการที่ส่งแล้วยังเก็บในเครื่อง) จับคู่ใหม่ด้วยรหัสใหม่ได้ทันที

## locStatus (รุ่นเก่า)
คำขอ: `{ location }` → `{ ok, location, status, openByOther, devices, counters }` — ใช้โดยแอปก่อน 2.2.0 เท่านั้น

## ข้อผิดพลาดทั่วไป

| error | ความหมาย | แอปทำอะไร |
|---|---|---|
| `BAD_JSON` | คำขอไม่ใช่ JSON | — |
| `UNKNOWN_ACTION` | ไม่รู้จัก action | — |
| `UNKNOWN_DEVICE` | ไม่มีเครื่องนี้ในชีต Devices | ให้จับคู่ใหม่ |
| `DEVICE_DISABLED` | เครื่องถูกปิดใช้งาน | แถบแดง เก็บข้อมูลในเครื่อง ให้ Export |
| `BAD_TOKEN` | token ไม่ถูกต้อง (จับคู่ใหม่ที่เครื่องอื่นแล้ว / ถูกยกเลิก) | เหมือนข้างบน |
| `BUSY` | รอล็อกเกิน 25 วินาที | ลองใหม่อัตโนมัติ |
| `SERVER_ERROR` | ข้อผิดพลาดอื่นของสคริปต์ (`message` มีรายละเอียด) | ลองใหม่อัตโนมัติ |

## หน้า Admin (ไม่ใช่ API สาธารณะ)
ฟังก์ชันใน `Code.gs` ที่ชื่อขึ้นต้นด้วย `api…` (เช่น `apiGetState`, `apiApprove`, `apiLocSubmitFor`, `apiLocTransfer`) เรียกผ่าน
`google.script.run` จากหน้า Admin เท่านั้น ทำงานด้วยสิทธิ์ของผู้เปิดไฟล์ Sheets และไม่เปิดผ่าน Web app

---

## (ข) ฟังก์ชันฝั่งหน้า Admin (`google.script.run`)

หน้า Admin (`gas/Admin.html`) เปิดจากเมนู **ระบบตรวจนับ** ใน Google Sheets ทำงานในสิทธิ์ของบัญชีที่เปิดไฟล์ (ไม่ผ่าน Web app · ไม่ใช้ token) · ฟังก์ชันที่ "เขียน" ใช้ `withLock_` และบันทึก Admin_Log (`adminAct_`: บันทึกก่อนทำ · ทำไม่สำเร็จ = `<ACTION>_FAILED`) · ฟังก์ชัน "อ่าน" ไม่ใช้ล็อก

**รอบ · ไฟล์นำเข้า · Master (แท็บหน้าหลัก · นำเข้าไฟล์ · ตรวจข้อมูลสินค้า)**

| ฟังก์ชัน | ทำอะไร | เขียน |
|---|---|---|
| `apiGetState()` | สถานะทั้งหน้า: รอบ · ไฟล์ · Master · ค่าที่ต้องใช้ (รวม `storeName` `manualUrl` `manualLabel`) | — |
| `apiRoundStatus()` | สถานะรอบอย่างเดียว (เบา) — ถามทุก 30 วินาทีระหว่าง "เตรียมรอบ" | — |
| `apiOpenRound(projectId, countDate, roundType)` | เปิด / แก้รอบ (`REAL` / `PILOT`) · รหัสที่ปิดไปแล้วใช้ซ้ำไม่ได้ | Config · `OPEN_ROUND` |
| `apiSetStoreName(name)` | ชื่อร้าน / สาขาบนรายงานผลต่าง (คงไว้ข้ามรอบ · v2.9.0) | Config · `SET_STORE_NAME` |
| `apiUpload(kind, rows, meta)` | นำเข้า SAP / POS (`meta.d1Confirmed` บังคับสำหรับ SAP) | Snapshot · Barcode_Map · `UPLOAD_*` |
| `apiGetCompare()` · `apiDecide(key, decision)` | เทียบ SAP กับ POS · ตัดสินข้อขัดแย้ง | Map_Decisions · `DECIDE_CONFLICT` |
| `apiApprove(seenHash, ackIds)` · `apiAckWarnings(ids)` | อนุมัติ Master (hash ต้องตรงกับที่เห็น · รับทราบคำเตือนครบ) · รับทราบคำเตือนหลังอนุมัติ | Config · Device_Master · `APPROVE_MASTER` `ACK_WARNING` |
| `apiSetManual({url, label})` | ลิงก์คู่มือ PDF (v2.9.5) รับเฉพาะ `https://drive.google.com/…` / `https://docs.google.com/…` ไม่เกิน 500 ตัวอักษร · ว่าง = ซ่อนปุ่ม | Config · `SET_MANUAL_URL` |
| `apiSetApiUrl(url)` | บันทึกที่อยู่ Web app ที่ใช้งานจริง | Config · `SET_API_URL` |

**เครื่อง · Location · พนักงาน**

| ฟังก์ชัน | ทำอะไร | เขียน |
|---|---|---|
| `apiDevicesState()` | ตารางเครื่อง + Location (สถานะ · ติดต่อล่าสุด · ค้างส่ง · Seq ขาด) | — |
| `apiPairCode(deviceId)` · `apiSeedDevices(count, prefix)` | รหัสจับคู่ 6 หลัก (30 นาที ครั้งเดียว) · สร้างรายชื่อเครื่อง | Devices · `DEVICE_PAIR_CODE` `DEVICE_ADD` |
| `apiSetDeviceActive(deviceId, active, reason, note)` | ยกเลิก / เปิดใช้เครื่อง (เหตุผล เสีย / หาย / เลิกใช้) | Devices · `DEVICE_REVOKE` `DEVICE_ENABLE` |
| `apiImportDeviceFile(text, fileName)` | นำเข้าไฟล์ Export ของเครื่อง (รับเฉพาะรายการที่ยังไม่มี) | Count_Log · Import_Files · `IMPORT_FILE` |
| `apiLocTransfer(loc, toDevice, reason)` · `apiLocResolveFlag(loc, reason)` | โอนการดูแล · ปิดธงต้องตรวจซ้ำ | Loc_Members · Loc_Checks · `LOC_TRANSFER` `LOC_FLAG_RESOLVE` |
| `apiReconcile()` | กระทบยอดทั้งรอบ (ดัชนีเทียบ Count_Log + ยอดตอนปิด) — K4 | Config `LAST_RECONCILE` · `RECONCILE` (`INDEX_FIX` ถ้าแก้) |
| `apiStaffState()` · `apiStaffAdd` · `apiStaffEdit` · `apiStaffActive` | รายชื่อ + จำนวนรายการรอบนี้ · เพิ่ม · แก้ · ปิด/เปิดใช้ | Staff · `STAFF_*` |
| `apiTestKit(nReal, nFake)` | ชุดป้ายทดสอบ (อ่านอย่างเดียว) | — |

**สรุปผล · ปรับยอด · รายงาน (แท็บสรุปผลนับ · ตรวจสอบ)**

| ฟังก์ชัน | ทำอะไร | เขียน |
|---|---|---|
| `apiSummary()` · `apiSkuDetail(key)` | สรุปผลนับ (ดูอย่างเดียว) · ไล่ย้อน SKU ว่านับที่ไหน เครื่องไหน ใคร | — |
| `apiSummarySave()` | สรุปผลและบันทึก — ตัวเลขเหมือนครั้งก่อน (ลายนิ้วมือ `sig` ตรง) ไม่บันทึกซ้ำ ยกเว้นครั้งก่อนบันทึกก่อนปิดการนับ (`resave`) | Variance · Dash_Data · Config `SUMMARY_SAVED` · `SUMMARY_SAVE` |
| `apiAdjust(o)` · `apiAdjustReverse(id, staff, why)` | ปรับยอดด้วยมือ · กลับรายการ (บรรทัดใหม่จำนวนตรงข้าม อ้าง Ref_ID) | Adjustments · `ADJUST` `ADJUST_REVERSE` |
| `apiVarianceReport({all, check})` | ข้อมูลรายงานผลต่าง: คำนวณผลใหม่เทียบลายนิ้วมือกับผลที่บันทึก (ใช้ล็อก) · คืน `totals` (รวม `dev` `adj`) และ `locs {closed, total, open}` · `check:true` (v2.9.2) ไม่บันทึก | — |
| `apiVarianceLog({run, sig, all, totals})` | บันทึกการออกรายงาน หลังผู้ใช้เลือกแบบพิมพ์ (ตรวจแค่ว่ายังเป็นผลครั้งเดิม) | `PRINT_VARIANCE` |
| `apiPrintStatus()` | รายงานที่พิมพ์ล่าสุดเทียบผลสรุปที่บันทึกล่าสุด `{saved, savedAt, printed, printedAt, prints}` — ใช้เตือนในกล่องปิดรอบ (v2.9.4) | — |
| `apiAudit(kind, q, opt)` · `apiStaffEdits()` · `apiDeviceIncidents()` | แท็บตรวจสอบ: ค้นตาม SKU / Location / ผู้ตรวจ · ผู้ตรวจแก้ข้อมูลบ่อย · เหตุการณ์ของเครื่อง | — |
| `apiAdminLog(round, q, offset)` · `apiAckLogWarn()` | แท็บบันทึก Admin: เลือกรอบ · ค้นคำ (ค้นทุกคอลัมน์ ไม่สนตัวพิมพ์) · ทีละ 100 · รับทราบคำเตือนบันทึกหาย | `ADMIN_LOG_WARN_ACK` |

**ปิดการนับ · ปิดรอบ (การ์ดปิดการนับและเงื่อนไขปิดรอบ)**

| ฟังก์ชัน | ทำอะไร | เขียน |
|---|---|---|
| `apiOpenLocations()` | Location ที่ยังไม่ปิด `[[loc, status, owner]]` — เตือนในกล่องปิดการนับ (v2.9.3) | — |
| `apiCountClose(staff)` · `apiCountReopen(staff, why)` | ปิดการนับ · เปิดการนับอีกครั้ง (ต้องมีเหตุผล) | Config · `COUNT_CLOSE` `COUNT_REOPEN` |
| `apiK3Status()` | ตรวจ K3 แบบเบา (Devices + Cache) — หน้าหลักเรียกทุก 15 วินาทีขณะเปิดและเห็นบนจอ | — |
| `apiCloseCheckFast()` · `apiCloseCheck()` | ตรวจเงื่อนไขแบบเร็ว (ไม่คำนวณผลสรุป) · แบบเต็ม K1–K7 (คำนวณผลสรุปใหม่เทียบ K5) · คืน `ver` (v2.9.5: แถว Adjustments + ผลสรุปที่บันทึก) ให้หน้า Admin รู้ว่าผลตรวจล้าสมัย | — |
| `apiCloseRound(staff, confirm, test)` | ปิดรอบ: ตรวจ K1–K7 ซ้ำที่เซิร์ฟเวอร์ → สำรองไฟล์ → ตรวจไฟล์สำรอง → ล้างชีตงาน (ค้างกลางทาง = ทำต่อได้) | Count_History · Drive · `CLOSE_ROUND*` `ARCHIVE_VERIFY*` |
| `apiVerifyArchive(projectId)` | ตรวจไฟล์สำรองย้อนหลัง (checksum เทียบ Count_History) | `ARCHIVE_CHECK` |

