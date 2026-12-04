# Solar Tracker — ระบบติดตามงานโซลาร์เซลล์

เว็บแอปแบบ Static ที่นำขึ้น GitHub Pages ได้ ใช้ Firebase Authentication (Google Login) และ Firebase Realtime Database เป็นฐานข้อมูลกลาง โดยบุคคลทั่วไปดู Flowchart ได้ ส่วนการแก้ไขจำกัดเฉพาะเจ้าของลูกค้าแต่ละราย ถูกบังคับด้วย Security Rules ฝั่งเซิร์ฟเวอร์

## ไฟล์ในโครงการ
- `index.html`, `styles.css`, `app.js` — เว็บไซต์
- `assets/mascot.png` — ภาพมาสคอตแยกพื้นหลัง
- `assets/logo.svg` — โลโก้เว็บไซต์
- `workflow-template.json` — ต้นฉบับ 9 ขั้นตอนและงานย่อย
- `firebase/database.rules.json` — กฎสิทธิ์ Realtime Database
- `.github/workflows/deploy.yml` — Deploy GitHub Pages อัตโนมัติ

## สำคัญมาก: ความปลอดภัยของ Google OAuth
1. OAuth Client Secret ที่เคยส่งในแชต/ไฟล์แนบถือว่าเปิดเผยแล้ว ให้ไป Google Cloud Console > APIs & Services > Credentials แล้วลบ/rotate secret เดิมทันที
2. ห้ามนำ `client_secret`, service-account JSON หรือ private key ใด ๆ ใส่ใน GitHub, HTML, JavaScript หรือ repository
3. เว็บแอปนี้ใช้ Firebase Authentication กับ Google Provider ไม่ต้องใช้ Client Secret ใน browser
4. Google Client ID เป็นค่าที่เปิดเผยได้ แต่ต้องตั้ง Authorized JavaScript origins / Firebase authorized domains ให้ถูกต้อง

## สิทธิ์การใช้งาน
- **ผู้ที่ Login Google แล้วสร้างลูกค้า** = เจ้าของลูกค้ารายนั้น (เก็บ `ownerUid` ไว้ในข้อมูล) แก้ไขข้อมูล ขั้นตอน งานย่อย และสถานะได้เฉพาะลูกค้าของตัวเอง
- **ผู้ Login คนอื่น และผู้ไม่ได้ Login** ดูได้อย่างเดียว: ค้นหาชื่อลูกค้า, ดู Flowchart และงานย่อย, ดูสถานะและเปอร์เซ็นต์ความคืบหน้า
- สิทธิ์ถูกบังคับที่ฝั่งเซิร์ฟเวอร์ด้วย `firebase/database.rules.json` (ไม่ใช่แค่ซ่อนปุ่มในหน้าเว็บ)

## ขั้นตอนติดตั้งฟรี

### A. ตั้งค่า Firebase (โปรเจกต์ `solar-rooftop-follow-up`)
1. Authentication > Sign-in method > Google > Enable
2. Authentication > Settings > Authorized domains เพิ่ม `YOUR-GITHUB-USERNAME.github.io`
3. Project settings > General > Your apps > เพิ่ม Web app แล้วคัดลอก `apiKey` และ `appId`
4. Realtime Database ถูกสร้างแล้วที่ `https://solar-rooftop-follow-up-default-rtdb.asia-southeast1.firebasedatabase.app/`

### B. ตั้งค่าเว็บไซต์
`firebaseConfig` ใน `app.js` ใส่ค่าของโปรเจกต์นี้ไว้ครบแล้ว ไม่ต้องแก้

### C. ติดตั้ง Rules
1. Realtime Database > แท็บ Rules
2. วางเนื้อหาจาก `firebase/database.rules.json` แล้วกด Publish
3. อย่าใช้ `".write": true` หรือเปิดสิทธิ์เขียนให้ทุกคน

### D. อัปโหลดขึ้น GitHub Pages
1. สร้าง GitHub repository แล้วอัปโหลดไฟล์ทั้งหมด (ไม่ต้องอัปโหลดไฟล์ ZIP)
2. Settings > Pages > Build and deployment เลือก **GitHub Actions**
3. push ไป branch `main` แล้ว workflow จะ deploy ให้อัตโนมัติ

## วิธีใช้งาน
- ทุกคนเปิดเว็บ ค้นหาชื่อลูกค้า และดู Flowchart ได้โดยไม่ Login
- กด “เข้าสู่ระบบ Google” แล้วกด “＋ เพิ่มลูกค้า” เพื่อสร้างลูกค้าของตัวเอง
- ลูกค้าที่ตัวเองเป็นเจ้าของจะมีคำว่า “ของฉัน” และมีปุ่มแก้ไข เพิ่ม/แทรก/ลบขั้นตอน เพิ่มงานย่อย ติ๊กสถานะ
- ความคืบหน้าคำนวณจากจำนวนงานย่อยที่ทำเสร็จ

## ข้อจำกัดและความเป็นส่วนตัว
- ข้อมูลใน `customers` อ่านได้สาธารณะ จึงห้ามใส่เบอร์โทร ที่อยู่ละเอียด เลขบัตรประชาชน บิลค่าไฟ หรือเอกสารส่วนตัว
- ระบบเก็บชื่อที่แสดงบัญชี Google ของเจ้าของ (`ownerName`) ไว้แสดงในหน้าลูกค้า ไม่เก็บอีเมลในข้อมูลสาธารณะ
- ประวัติการแก้ไข (`audit`) อ่านได้เฉพาะเจ้าของลูกค้ารายนั้น
- โควตา Firebase Spark และ GitHub Pages อาจเปลี่ยนได้ ควรตรวจหน้า pricing ก่อนใช้งานจริง

## หมายเหตุเรื่องสถานะโครงการ
ขั้นตอน 9 ขั้นตอนเป็น workflow ต้นแบบสำหรับติดตามภายใน ควรตรวจสอบประกาศ หลักเกณฑ์ แบบฟอร์ม และขั้นตอนล่าสุดของ PEA/MEA/กกพ./หน่วยงานท้องถิ่นก่อนนำไปใช้เป็นคู่มือปฏิบัติงานอย่างเป็นทางการ

## License / branding
โลโก้และภาพมาสคอตในชุดนี้จัดทำเพื่อเป็นต้นแบบภาพประกอบ ไม่ได้หมายความว่าเป็นเว็บไซต์ทางการหรือได้รับอนุญาตให้ใช้เครื่องหมายการค้า/ตราสัญลักษณ์ของการไฟฟ้าส่วนภูมิภาค ควรได้รับอนุมัติจากหน่วยงานก่อนเผยแพร่ในนามหน่วยงาน
