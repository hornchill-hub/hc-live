HC Live — Beta test8
====================
อัปเดตหลักใน Beta test8:
1. แก้บัคแถบชื่อแทรคด้านซ้าย (.track-header) หายวูบระหว่างเลื่อนเวฟซ้ายขวาบน Android Chrome: ถอด transform: translateZ(0), backface-visibility, will-change: transform และ contain: paint ที่ชนกับ position: sticky
2. ปรับพื้นหลังแถวแทรคและหัวแทรคเป็นสีทึบสนิท (#131824 / #161c2a) และจัดลำดับ z-index ใหม่ (.corner-box 50 -> .top-sticky-row 40 -> .track-header 25)
3. คงฟีเจอร์ทั้งหมดจาก Beta test7 (รองรับโฟลเดอร์ย่อย For HC Live, โหลดพร้อมกัน 3 แทรค, Smart Instant Cache ⚡ ในเครื่อง, Auto-Fit หลังปิดหน้าต่างโหลดเพลง, ขนาดแทรคกะทัดรัดถาวร 50px)
4. อัปเดต Service Worker cache เป็น hc-live-pwa-beta-test8

วิธีอัปโหลดขึ้น GitHub Pages:
- เปิด https://github.com/hornchill-hub/hc-live/upload/main
- ลากทั้ง 5 ไฟล์ (index.html, sw.js, manifest.json, icon.svg, README.txt) วางแทนที่แล้วกด Commit changes
