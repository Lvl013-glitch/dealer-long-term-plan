# แผนธุรกิจร้าน 20 ปี

แอปวางแผนธุรกิจดีลเลอร์ระยะ 3, 5, 10 และ 20 ปี แยกรายสาขา (HWC 6S และ HWS 3S)

- Version 10
- ใช้งาน: https://lvl013-glitch.github.io/dealer-long-term-plan/
- ตัวเลขที่ดีลเลอร์กรอกเก็บอยู่ในเครื่องของแต่ละคน ไม่ถูกส่งขึ้น GitHub
- `network.json` ชื่อ อำเภอ และพิกัดสาขา HWC และ HWS, `thailand.json` ขอบเขตจังหวัด (Natural Earth)
- แผนที่ใช้ Leaflet และ OpenStreetMap

## เปิดใช้ Google Maps

ใส่ API Key ใน `config.json` ช่อง `googleMapsKey` (เปิด Maps JavaScript API และ Places API (New) และจำกัด Key ให้ใช้ได้เฉพาะ `https://lvl013-glitch.github.io/*`) ถ้าเว้นว่าง แอปจะใช้ OpenStreetMap
- Version 11: ไม่มีสาขาตัวอย่าง เลือกช่วงเดือน สัดส่วนหน้าร้าน/ขายส่ง และแบ่งยอดรายสาขาพร้อมยอดคงเหลือ
- Version 12: เข้าสู่ระบบด้วย User ID และ PIN ของ V14.6 ยอดขายเก็บใน Firestore data/plansales ไม่อยู่ใน repo นี้
- Version 13: หน้าตา Dark Hologram (ไอคอน Lucide ISC, ฟอนต์ Chakra Petch และ Share Tech Mono OFL)
- Version 14: ไอคอนนีออนฟ้าทอง ภาพรถรายรุ่น และไอคอนแอปสำหรับติดตั้ง
- Version 15: เลือกร้านแล้วยอดขายเข้าแผนทันที และดึงยอดให้ร้านที่อยู่ในแผนแล้ว
- Version 16: Admin ดึงยอดขายจากชุดข้อมูล V14.6 ใน Firebase ได้โดยไม่ต้องใส่ไฟล์
- Version 17: หน้าเข้าสู่ระบบตอนเปิดเว็บ
- Version 18: แบ่งยอดให้สาขาไม่ขึ้นป้าย จำนวนครั้งอบรม ค่าโฆษณา และรถขนส่ง 2 แบบ
- Version 19: แก้ล็อกอินค้างบน iPad อ่านข้อมูลบัญชีด้วยคำขอปกติ มีเวลาจำกัด และแจ้งสาเหตุเมื่อเข้าไม่ได้
- Version 20: แก้เลขเวอร์ชันท้ายหน้าผลแผนให้ตรงกับรุ่นจริง
