# Smart Village Fund Platform — Backend (Phase 1-7)

**Phase 1:** Multi-Tenant Core, Authentication (JWT), RBAC, Member Registry
**Phase 2:** เงินฝาก / ถอนเงิน / หุ้นหรือเงินสะสม / ใบเสร็จอัตโนมัติ
**Phase 3:** เงินกู้ / ผู้ค้ำประกัน / ผ่อนชำระ (ตารางผ่อนแบบลดต้นลดดอก)
**Phase 4:** สวัสดิการ + Rule Engine (ปรับสิทธิ์/สูตรคำนวณได้จาก Admin โดยไม่ต้องแก้โค้ด)
**Phase 5:** บัญชี (Double-Entry) + รายงาน + Export PDF/Excel/CSV + Auto-Journal + Audit Report
**Phase 6:** Dashboard API + แจ้งเตือน (LINE Messaging API) + QR Code สมาชิก
**Phase 7:** ประชุม/มติ + หนังสือเข้า-ออก + ประกาศ + ปฏิทินกิจกรรม

## โครงสร้าง (Clean Architecture)
```
app/
├── core/            # config, security (JWT/hash), DI dependencies, seed script
├── domain/          # pure business logic: amortization, rule_engine, double_entry, notification_channels, time_utils
├── infrastructure/  # SQLAlchemy models, DB session, portable GUID/JSON types, Repository Pattern
├── application/     # Service layer: savings, loan, welfare, accounting, reporting, export, dashboard, notification, qrcode
├── api/v1/          # FastAPI routers ต่อโมดูล
├── schemas/         # Pydantic request/response models
└── resources/fonts/ # ฟอนต์ไทย (Loma) สำหรับ export PDF
```

## Endpoint สรุป (เพิ่มจาก Phase 6)
| Method | Path | คำอธิบาย |
|---|---|---|
| GET | `/api/v1/dashboard/summary` | KPI รวม: สมาชิก, ยอดฝาก/หุ้น, เงินกู้ค้าง, รายการรออนุมัติ, เงินสด |
| GET | `/api/v1/dashboard/cashflow-trend?months=6` | แนวโน้มเงินสดเข้า-ออกรายเดือน (สำหรับกราฟ) |
| POST | `/api/v1/notifications/send` | ส่งแจ้งเตือนสมาชิก (`channel: in_app \| line`) |
| GET | `/api/v1/notifications/by-member/{id}` | ประวัติการแจ้งเตือนของสมาชิก |
| GET | `/api/v1/members/qr/{token}` | ค้นหาสมาชิกจาก QR Code token (ใช้ตอนสแกน) |
| GET | `/api/v1/members/{id}/qr-code` | รูป QR Code (PNG) สำหรับพิมพ์บัตรสมาชิก |

## ⚠️ หมายเหตุสำคัญ: LINE Notify ถูกยกเลิกแล้ว
**LINE Notify ปิดให้บริการอย่างเป็นทางการตั้งแต่ 31 มีนาคม 2025** ใช้งานไม่ได้อีกต่อไปในทุกกรณี
ระบบนี้จึงสร้างบน **LINE Messaging API** แทน (ช่องทางที่ LINE แนะนำให้ใช้แทน Notify) ซึ่งต้อง:
1. สร้าง LINE Official Account ของกองทุน (ฟรี ผ่าน LINE Developers Console)
2. เอา Channel Access Token มาตั้งค่าใน `tenant.settings_json.notifications.line_channel_access_token`
   ผ่าน `PATCH /api/v1/tenants/me/settings`
3. ให้สมาชิกเพิ่มเพื่อน LINE OA แล้วผูก LINE User ID ไว้ที่ฟิลด์ `member.line_user_id`
   (ต้องทำผ่าน LINE Login หรือ webhook รับข้อความจากสมาชิกเพื่อดึง user ID มาเก็บ — ยังไม่รวมใน
   เฟสนี้ เป็นงานฝั่ง frontend/LINE Login integration ในเฟสถัดไป)

ถ้าไม่ได้ตั้งค่า token หรือสมาชิกยังไม่ได้ผูก LINE ระบบจะบันทึกการแจ้งเตือนเป็นสถานะ `failed`
พร้อมเหตุผลที่ชัดเจน (ไม่ throw exception ทำให้ระบบล่ม) — ตรวจสอบได้ผ่าน
`GET /api/v1/notifications/by-member/{id}`

## เริ่มต้นใช้งาน (Local Dev)

```bash
cp backend/.env.example backend/.env
docker compose up -d db redis
cd backend
pip install -r requirements.txt --break-system-packages

alembic revision --autogenerate -m "initial tables"
alembic upgrade head
python -m app.core.seed   # seed roles/permissions มาตรฐาน

uvicorn app.main:app --reload
```

เปิด API docs ที่ `http://localhost:8000/docs`

## ทดสอบ
```bash
pytest -v                              # รันชุดหลัก (78 tests)
pip install -r requirements-dev.txt --break-system-packages  # เพิ่ม pyzbar สำหรับเทส QR
pytest tests/test_qrcode_service.py -v # เทส QR decode round-trip (ต้องมี libzbar0 ในระบบ)
```
**78 tests ผ่านทั้งหมด** ครอบคลุมทุกเฟส รวมถึง Phase 6:
- **LINE Messaging channel** ทดสอบด้วย fake HTTP client (ไม่ยิงเครือข่ายจริง) — ตรวจ payload,
  header, การจัดการ error response, การจัดการ network exception, และการไม่ยิง HTTP เลยถ้าไม่มี
  token/recipient (fail-fast โดยไม่เปลืองโควต้า API)
- **Dashboard KPI** ตรงกับธุรกรรมจริง (ยอดฝาก, เงินกู้ค้างรวมดอกเบี้ย, เงินสดคงเหลือ, รายการรออนุมัติ)
- **QR Code** สร้างภาพ PNG จริงและถอดรหัสกลับได้ค่า token เดิม (round-trip ผ่าน pyzbar)

## Multi-Tenant Isolation
ใช้ PostgreSQL **Row-Level Security** (ดู `alembic/versions/0002_enable_rls.py`) ครอบคลุมทุกตาราง
รวมถึง `notifications` ในเฟสนี้ด้วย

## Phase 7: ประชุม/มติ, หนังสือเข้า-ออก, ประกาศ, ปฏิทิน

เพิ่มโมดูลธรรมาภิบาลที่เหลือจากแผนเดิม (30 โมดูล):

| Method | Path | คำอธิบาย |
|---|---|---|
| POST | `/api/v1/meetings/` | นัดประชุมใหม่ |
| POST | `/api/v1/meetings/{id}/attendees` | บันทึกผู้เข้าร่วม (องค์ประชุม) |
| POST | `/api/v1/meetings/{id}/agenda` | เพิ่มวาระการประชุม |
| POST | `/api/v1/meetings/resolutions/{id}/vote` | ลงมติ (เสียงข้างมากตัดสิน อัตโนมัติ) |
| POST | `/api/v1/meetings/{id}/complete` \| `/cancel` | ปิด/ยกเลิกประชุม พร้อมบันทึกสรุป |
| POST/GET | `/api/v1/documents/` | ทะเบียนหนังสือเข้า-ออก (เลขที่แยกตามทิศทางอัตโนมัติ) |
| POST/GET | `/api/v1/announcements/` | ประกาศข่าวสาร (ปักหมุด + วันหมดอายุ) |
| POST/GET | `/api/v1/calendar/events` | ปฏิทินกิจกรรม |

**กฎสำคัญ:**
- ลงมติใช้เสียงข้างมากอย่างง่าย (`app/domain/voting.py`, pure function แยกทดสอบได้อิสระ):
  เห็นชอบ > ไม่เห็นชอบ → อนุมัติ, เท่ากันหรือน้อยกว่า → ไม่อนุมัติ (งดออกเสียงไม่นับทั้งสองฝั่ง)
- บันทึกผู้เข้าร่วม/วาระได้เฉพาะประชุมที่ยังไม่ปิด (`status='scheduled'`) — ปิดประชุมแล้วแก้ไม่ได้
  ตามหลัก audit trail เดียวกับทั้งระบบ
- ประกาศที่ปักหมุด (`is_pinned`) ขึ้นแสดงก่อนเสมอ, ประกาศที่หมดอายุ (`expire_at`) จะถูกกรองออก
  จากรายการอัตโนมัติโดยไม่ต้องลบทิ้ง

**ทดสอบ:** เพิ่มอีก 16 tests (รวมเป็น **94 tests ทั้งระบบ**) ครอบคลุมการนับมติ, วงจรประชุมเต็มรูปแบบ,
เลขที่เอกสารแยกทิศทางถูกต้อง, การกรองประกาศตามวันหมดอายุ/ปักหมุด, validation ปฏิทิน (end < start ต้อง reject)

## สิ่งที่ยังไม่รวม (ตามแผน Roadmap ที่เหลือ)
- Flutter Mobile App (ฝั่ง frontend เชื่อมกับ backend ที่มีอยู่ทั้งหมดแล้ว — Phase 1-7 ครบ)
- LINE Login integration (ผูก `member.line_user_id` อัตโนมัติ แทนการกรอกเอง)
- AI Assistant, BI/การวิเคราะห์เชิงลึก (ตามคำแนะนำ: รอให้ข้อมูลนิ่งก่อนค่อยทำ)