# ตั้งค่าระบบส่งอีเมล ADCADEMY ด้วย EmailJS

เว็บไซต์จะส่งคำขอใบเสนอราคาจากหน้าเว็บโดยตรงเมื่อกดปุ่ม "ส่งอีเมลอัตโนมัติ" ไม่เปิดแอป Mail/Gmail

## 1) เชื่อมบัญชีผู้ส่ง
1. สมัคร/เข้าสู่ระบบที่ https://www.emailjs.com/
2. ไปที่ Email Services แล้วเพิ่มบริการอีเมล โดยเชื่อมบัญชี Gmail ที่ได้รับอนุญาตให้ใช้ส่งอีเมล
3. คัดลอก Service ID

## 2) สร้าง Template
1. ไปที่ Email Templates แล้วสร้าง Template ใหม่
2. กำหนด **To Email** เป็น `sireetorn.cham@gmail.com` แบบคงที่
3. กำหนด Subject เป็น `{{subject}}`
4. กำหนด Reply-To เป็น `{{reply_to}}`
5. วางเนื้อหา Template เป็น:

```text
{{message}}
```

6. บันทึกและคัดลอก Template ID

Template params เพิ่มเติมที่ระบบส่งไปให้ (นำไปจัดรูปแบบอีเมลได้):
- `company_name`
- `tax_id`
- `branch`
- `contact_name`
- `position`
- `contact_email`
- `contact_phone`
- `company_address`
- `po_status`
- `withholding_tax`
- `accounting_email`
- `quotation_needed_by`
- `additional_requirements`
- `course_summary`
- `message`

## 3) ใส่ค่าตั้งค่าในเว็บ
เปิดไฟล์ `email-config.js` แล้วใส่:
- `serviceId`: Service ID จากข้อ 1
- `templateId`: Template ID จากข้อ 2
- `publicKey`: Public Key จากหน้า Account ของ EmailJS

ห้ามใส่ Gmail password หรือ EmailJS Private Key ในไฟล์หน้าเว็บ

## 4) ป้องกันการใช้งานผิดวัตถุประสงค์
- ตั้ง Domain Allowlist ใน EmailJS หากแพ็กเกจรองรับ โดยใช้ origin: `https://sireetorncham-max.github.io`
- เปิด reCAPTCHA v2 ใน Template และกำหนดค่าใน EmailJS ก่อนเปิดใช้จริง หากต้องการการป้องกันบอตเพิ่มเติม
- โค้ดนี้จำกัดการกดส่งซ้ำด้วยการปิดปุ่มระหว่างส่ง และตั้ง SDK throttle 10 วินาที

## หมายเหตุ
เมื่อยังไม่มี Service ID, Template ID และ Public Key ระบบจะแจ้งว่ายังไม่ได้ตั้งค่า และจะไม่แสดงว่าส่งสำเร็จหรือเปิดแอปอีเมลแทน
