# JUIX v10.1 — Deploy บน GitHub + Render

แพ็กเกจนี้ใช้โครงสร้างเว็บจาก ZIP ต้นฉบับ และเปลี่ยนข้อความแบรนด์ที่แสดงบนหน้าเว็บเป็น **JUIX** โดยคงชื่อไฟล์/โมดูลภายในที่ระบบต้องใช้อ้างอิงไว้เหมือนเดิม เพื่อไม่ให้ path และการโหลด worker/WASM/Lua modules เสีย

## ไฟล์ที่จำเป็น
- `index.html` — หน้าเว็บหลัก
- `assets/` — JavaScript, CSS, Web Worker และ WebAssembly
- `src/` — โมดูล Lua ที่ runner โหลดผ่านเว็บ
- `module-manifest.json` — manifest ของโมดูล
- `render.yaml` — ค่าเริ่มต้นสำหรับ Render Static Site

## Deploy จากมือถือ
1. แตก ZIP นี้
2. สร้าง GitHub repository ใหม่
3. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดภายใน ZIP ไปไว้ที่ root ของ repository
4. ที่ Render เลือก **New + → Static Site**
5. เชื่อม GitHub และเลือก repository
6. ตั้ง Build Command ให้เว้นว่าง และ Publish Directory เป็น `.`
7. กด Deploy

## หมายเหตุ
- ห้ามอัปโหลดเฉพาะ `index.html`; ต้องอัปโหลด `assets/` และ `src/` ทั้งหมดด้วย
- ชื่อไฟล์ worker และชื่อโมดูลภายในยังคงเดิมโดยตั้งใจ เพราะเป็น path ที่โค้ดต้นฉบับเรียกใช้
- เปลี่ยนเฉพาะข้อความแบรนด์ที่มองเห็นได้ในหน้าเว็บและชื่อไฟล์ผลลัพธ์ที่ดาวน์โหลด ไม่ได้เปลี่ยน logic ของ compiler
- ต้นฉบับระบุว่ายังไม่ได้ทดสอบการทำงาน Obfuscation แบบ end-to-end จึงควรทดสอบบน Render ก่อนใช้งานจริง
- ตรวจสอบสิทธิ์ในการเผยแพร่ต้นฉบับก่อนเปิดเว็บสาธารณะ
