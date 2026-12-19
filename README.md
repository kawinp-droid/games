# KG Play Center — hub รวมเกม

หน้าเว็บรวมเกม (static ล้วน ไม่มี build) → https://kawinp-droid.github.io/games/

## เกมที่รวมอยู่
| เกม | ลิงก์ | โฟลเดอร์ repo |
|---|---|---|
| Restuarush | https://kawinp-droid.github.io/restuarush/ | `kawinp-droid/restuarush` |
| อสูรข้ามยุค | https://kawinp-droid.github.io/myth-rpg-idle-play/ | `kawinp-droid/myth-rpg-idle-play` |
| Bolt Sort | https://kawinp-droid.github.io/bolt-sort/ | `kawinp-droid/bolt-sort` |

ทุกเกมยังอยู่ใน repo ของตัวเองและ deploy แยกกัน — hub แค่ลิงก์ไปหา

## โครงสร้าง
```
games/
├─ index.html          หน้า hub (แก้การ์ด/เพิ่มเกมที่นี่)
├─ style.css           ธีม + responsive (เดสก์ท็อปเป็นการ์ด 4:5, มือถือเป็นการ์ดแนวนอน)
├─ manifest.webmanifest  PWA manifest (ชื่อ KG Play Center / KG Play, standalone, ไอคอน)
├─ sw.js               service worker — network-first, cache fallback (เล่น/เปิด hub ได้ตอนออฟไลน์)
├─ assets/
│  ├─ restuarush.jpg           ภาพปก 430×932 (แคปจากหน้าเกม)
│  ├─ myth-rpg-idle-play.jpg
│  ├─ bolt-sort.jpg
│  ├─ favicon.svg              ไอคอนแท็บเบราว์เซอร์ (น็อตสีทองบนพื้นเข้ม มุมโค้ง)
│  ├─ favicon-32.png
│  ├─ icon.svg                 ต้นฉบับไอคอน PWA (เต็มจัตุรัส ไม่มีมุมโค้ง — ระบบจะ mask เอง)
│  ├─ icon-192.png / icon-512.png   ไอคอน "any" (192×192, 512×512)
│  ├─ icon-maskable.svg / icon-maskable-512.png   ไอคอน "maskable" (น็อตอยู่ใน safe zone 80%)
│  └─ apple-touch-icon.png     ไอคอน iPhone/iPad 180×180
├─ .nojekyll
└─ .github/workflows/deploy.yml   push เข้า main → deploy GitHub Pages
```

## PWA — ปักหมุดหน้าจอ / ติดตั้งเป็นแอป
- **Android (Chrome):** เมนู ⋮ → "เพิ่มลงในหน้าจอหลัก" / "ติดตั้งแอป" → ได้ไอคอน KG Play Center เปิดแบบ standalone
- **iPhone/iPad (Safari):** แชร์ → "เพิ่มไปยังหน้าจอโฮม" → ใช้ `apple-touch-icon.png` (180×180) เปิดแบบเต็มจอ
- **เดสก์ท็อป (Chrome/Edge):** ไอคอนติดตั้งใน address bar → เปิดเป็นหน้าต่างแอปแยก
- Service worker (`sw.js`) แคชหน้า hub + ปกเกมไว้ เปิดซ้ำตอนออฟไลน์ได้ (network-first: ออนไลน์เมื่อไหร่ได้ไฟล์ใหม่อยู่เสมอ) — ถ้าเพิ่มไฟล์ถาวรใหม่แล้วอยากให้มีตอนออฟไลน์ ให้เพิ่มใน `PRECACHE` และ bump `CACHE` ใน `sw.js`
- ไอคอน PNG สร้างจาก SVG ต้นฉบับด้วย sharp: `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` (180) ← `icon.svg` · `icon-maskable-512.png` ← `icon-maskable.svg` · `favicon-32.png` ← `favicon.svg` (แก้ SVG แล้วต้อง render PNG ใหม่ด้วย)
- เปลี่ยนธีมสีแถบสถานะ: `theme_color` / `background_color` ใน `manifest.webmanifest` + `<meta name="theme-color">` = `#0b0f17`

## วิธีเพิ่มเกมใหม่
1. แคปหน้าจอเกม (มือถือ 430×932) → บันทึกเป็น `assets/<slug>.jpg`
2. ก๊อปบล็อก `<a class="card ...">` ใน `index.html` แล้วแก้ชื่อ/คำอธิบาย/ลิงก์/รูป
3. เพิ่มสี accent ใน `style.css` (`.card.<class> { --accent: #xxxxxx; }`)
4. commit + push เข้า `main` → เว็บอัปเดตอัตโนมัติ (~1 นาที)

## หมายเหตุ
- ไม่มี dependency / ไม่มี external request (ฟอนต์ใช้ system font, รูปอยู่ใน repo)
- ภาพปกเกมสร้างใหม่ได้ด้วย Playwright (ดูวิธีใน `mobile-game-plan/bolt-sort/README.md`)
