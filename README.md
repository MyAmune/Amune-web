# Amuné Web Ordering — MVP
ภาษาเริ่มต้น: ไทย (สลับ EN/中文 ได้) — Next.js 14 + Tailwind

## Run
npm install
npm run dev
# http://localhost:3000 → redirect ไป /th

## โฟลเดอร์หลัก
- /app/[locale] — เส้นทางหลายภาษา
- /messages/*.json — ข้อความ UI
- /data/catalog.json — เมนู/ตัวเลือก
- /data/bom.json — สูตร (BOM)
- /data/inventory.json — สต๊อกตั้งต้น
- /app/api/order — ตรวจสต๊อกรับออเดอร์ (demo)
