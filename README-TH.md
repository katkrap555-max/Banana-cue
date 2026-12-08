# Banana Cue (ห่อแอป iPhone)

1. สมัคร github.com (ฟรี) > New repository ชื่ออะไรก็ได้ (เลือก Private ก็ได้)
2. กด "uploading an existing file" แล้วลากไฟล์ในโฟลเดอร์นี้ทั้งหมดขึ้นไป
   **สำคัญ: ต้องมีโฟลเดอร์ .github/workflows/ios.yml ติดไปด้วย** (ถ้าลากไม่ติด ให้สร้างไฟล์ใหม่ชื่อ .github/workflows/ios.yml แล้ววางเนื้อหาเอง)
3. ไปแท็บ Actions > Build iOS IPA > Run workflow รอราว 10 นาที
4. เข้าไปที่รอบที่เสร็จ (เครื่องหมายถูกเขียว) เลื่อนลงล่าง Artifacts > BananaCue-ipa โหลดมาแตก zip จะได้ BananaCue.ipa
5. ติดตั้ง iTunes (จากเว็บ Apple) และ Sideloadly บน Windows
6. iPhone: ตั้งค่า > ความเป็นส่วนตัวและความปลอดภัย > Developer Mode เปิด
7. เสียบสาย เปิด Sideloadly ลาก BananaCue.ipa ใส่ ใส่ Apple ID กด Start
8. iPhone: ตั้งค่า > ทั่วไป > VPN และการจัดการอุปกรณ์ > เชื่อถือ Apple ID ของคุณ
9. แอปหมดอายุทุก 7 วัน ต้องเซ็นใหม่ด้วย Sideloadly (หรือใช้ AltStore)

หมายเหตุ: แอปนี้โหลดหน้าเว็บจาก https://banana-cue-app.netlify.app ต้องมีเน็ตตอนเปิด
