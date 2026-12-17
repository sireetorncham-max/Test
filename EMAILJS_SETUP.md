# ระบบส่งอีเมลคำขอใบเสนอราคา ADCADEMY

เว็บไซต์ใช้ FormSubmit AJAX เพื่อส่งคำขอใบเสนอราคาโดยตรงจากหน้าเว็บ โดยไม่เปิดแอป Mail/Gmail

- ปลายทาง: `sireetorn.cham@gmail.com`
- Endpoint: `https://formsubmit.co/ajax/sireetorn.cham@gmail.com`
- ไม่ต้องสร้าง Service ID, Template ID หรือ Public Key
- FormSubmit จะส่งอีเมลขอเปิดใช้งานครั้งแรกไปยังกล่องปลายทาง เจ้าของกล่องต้องเปิดอีเมลและกด Activate ก่อนที่คำขอจะถูกส่งต่อเข้ากล่องตามปกติ
- ตรวจอีเมลยืนยันใน Inbox และ Spam/Junk
- ระบบคง reCAPTCHA / ระบบคัดกรอง spam ของ FormSubmit ไว้ตามค่าเริ่มต้น และส่ง Reply-To เป็นอีเมลผู้ประสานงานของบริษัท
- การแจ้งชำระของบุคคลทั่วไปยังคงเปิดแอปอีเมล เนื่องจากผู้สมัครต้องแนบไฟล์สลิปด้วยตนเอง

## ข้อควรทราบด้านข้อมูล
คำขอมีข้อมูลบริษัท เลขผู้เสียภาษี ที่อยู่ และข้อมูลผู้ประสานงาน ซึ่งจะถูกส่งผ่านผู้ให้บริการ FormSubmit เพื่อส่งอีเมล ควรให้ผู้ดูแลข้อมูลส่วนบุคคลของ ADCADEMY ตรวจสอบการใช้บริการและปรับ Privacy Notice ก่อนเปิดใช้งานจริง

เอกสารอ้างอิง: https://formsubmit.co/documentation และ https://formsubmit.co/ajax-documentation
