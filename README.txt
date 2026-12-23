HC Live — Beta test2 (No-Login Game-Lobby Song Select + Track-Loading Fixes)

สิ่งที่อัปเดตใน Beta test2:
1. ตัดหน้า "Ready to Arrange" ออกทั้งหมด เปิดแอปมาเจอหน้าเลือกเพลงแบบล็อบบี้เกม (DRAGON & THE SUN) ทันที
2. กดเลือกเพลงแล้วโหลดเข้าหน้ามิกซ์ได้เลย ไม่ต้องล็อกอินอีเมล (ใช้ Google Drive API Key แบบอ่านอย่างเดียว)
3. เพิ่มปุ่ม "🎵 หน้าเลือกเพลง" ในหน้า Projects เพื่อสลับกลับมาเลือกเพลงใหม่ได้ตลอดเวลา
4. แก้บัคโหลดแทร็กไม่ครบและโหลดมาวางทับกัน:
   - แยก try/catch + retry อัตโนมัติ 1 ครั้งต่อไฟล์ และรองรับ pagination + ตัดไฟล์ ID ซ้ำ
   - เพิ่ม activeLoadEpoch ป้องกันงานโหลดเก่าซ้อนทับเพลงใหม่
   - เปลี่ยน ID แทร็กเป็นลำดับไม่ซ้ำ (nextTrackSeq) และรวบ sort/render/fitToFullSong ทำครั้งเดียวหลังโหลดครบ
   - แยก try/catch สำหรับ IndexedDB quota เพื่อให้แทร็กใน RAM ยังเล่นได้ครบ

วิธีอัปโหลดขึ้น GitHub Pages:
1. แตกไฟล์ .zip นี้ แล้วนำไฟล์ทั้งหมด (index.html, sw.js, manifest.json, icon.svg, README.txt) อัปโหลดทับขึ้น branch main ของ repo hornchill-hub/hc-live
2. รอ GitHub Pages อัปเดตประมาณ 1-2 นาที แล้วรีเฟรชหน้าเว็บเช็กป้ายมุมขวาล่างว่าเป็น "Beta test2"
