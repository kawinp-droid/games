# KG Play Center — hub รวมเกม

หน้าเว็บรวมเกม (static ล้วน ไม่มี build) → https://kawinp-droid.github.io/games/

## เกมที่รวมอยู่
| เกม | ลิงก์ | โฟลเดอร์ repo |
|---|---|---|
| Restuarush | https://kawinp-droid.github.io/restuarush/ | `kawinp-droid/restuarush` |
| อสูรข้ามยุค | https://kawinp-droid.github.io/myth-rpg-idle-play/ | `kawinp-droid/myth-rpg-idle-play` |
| Bolt Sort | https://kawinp-droid.github.io/bolt-sort/ | `kawinp-droid/bolt-sort` |
| หมู่บ้านหมาป่า (ผู้ช่วยผู้ดำเนินเกม Werewolf) | https://kawinp-droid.github.io/werewolf-game/ | `kawinp-droid/werewolf-game` |
| Stardew Companion (แอปช่วยเล่น ไม่ใช่เกม) | https://kawinp-droid.github.io/stardew-companion/ | `kawinp-droid/stardew-companion` |

ทุกเกมยังอยู่ใน repo ของตัวเองและ deploy แยกกัน — hub แค่ลิงก์ไปหา

## หน้าตา (mobile-first)
- พื้นหลังกรมท่าเข้ม + แสงฟ้าอมเขียวซ้ายบน / แสงส้มอุ่นขวาบน
- โลโก้ KG กลางจอ → หัวข้อ `KG PLAY CENTER` (คำว่า CENTER ไล่สีส้ม) → คำโปรย 2 บรรทัด
- การ์ดเกม **คอลัมน์เดียว** กว้างสุด 600px: ภาพปกแนวนอน 3:1 เต็มความกว้างการ์ด → ป้ายแท็ก → ชื่อเกม → คำอธิบาย → ปุ่ม `เล่นเลย →` เต็มความกว้าง (การ์ดทั้งใบเป็นลิงก์)
- จอ ≥700px จัดกึ่งกลางคอลัมน์เดียวเหมือนกัน (ไม่เปลี่ยนเป็น grid)

## โครงสร้าง
```
games/
├─ index.html          หน้า hub (แก้การ์ด/เพิ่มเกมที่นี่)
├─ style.css           ธีม + responsive (การ์ดคอลัมน์เดียวทุกขนาดจอ)
├─ manifest.webmanifest  PWA manifest (ชื่อ KG Play Center / KG Play, standalone, ไอคอน)
├─ sw.js               service worker — network-first, cache fallback (เล่น/เปิด hub ได้ตอนออฟไลน์)
├─ assets/
│  ├─ kg-logo.webp             โลโก้ KG (ตัดพื้นดำเป็นโปร่งใสแล้ว, 720×485)
│  ├─ restuarush.jpg           ภาพปกการ์ด 1280×427 (3:1) — แคปจากเกมจริง (รอบเปิดร้าน)
│  ├─ myth-rpg-idle-play.jpg   ภาพปกการ์ด 1280×427 — แคปจากเกมจริง (ต่อสู้ผีดิบ ยุคโบราณ)
│  ├─ bolt-sort.jpg            ภาพปกการ์ด 1280×427 — ครอปจากภาพพื้นหลังเมนูจริงของเกม (src/assets/art/menu.jpg)
│  ├─ werewolf-game.jpg        ภาพปกการ์ด 1280×427 — ครอปจากภาพหน้าแรกของเกม (ภาพในเกมเจนด้วย FLUX.2 [klein] 4B)
│  ├─ stardew-companion.jpg    ภาพปกการ์ด 1280×427 — ครอปจากฉากฤดูใบไม้ผลิของแอป (assets/bg/spring.jpg)
│  ├─ og-cover.jpg             รูปแชร์ลิงก์ og:image / twitter:image 1200×630
│  ├─ favicon.svg              ไอคอนแท็บเบราว์เซอร์ (น็อตสีทองบนพื้นเข้ม มุมโค้ง)
│  ├─ favicon-32.png
│  ├─ icon.svg                 ต้นฉบับไอคอน PWA (เต็มจัตุรัส ไม่มีมุมโค้ง — ระบบจะ mask เอง)
│  ├─ icon-192.png / icon-512.png   ไอคอน "any" (192×192, 512×512) — โลโก้ KG บนพื้นกรมท่า
│  ├─ icon-maskable.svg / icon-maskable-512.png   ไอคอน "maskable" (โลโก้อยู่ใน safe zone)
│  └─ apple-touch-icon.png     ไอคอน iPhone/iPad 180×180
├─ .nojekyll
└─ .github/workflows/deploy.yml   push เข้า main → deploy GitHub Pages
```

## PWA — ปักหมุดหน้าจอ / ติดตั้งเป็นแอป
- **Android (Chrome):** เมนู ⋮ → "เพิ่มลงในหน้าจอหลัก" / "ติดตั้งแอป" → ได้ไอคอน KG Play Center เปิดแบบ standalone
- **iPhone/iPad (Safari):** แชร์ → "เพิ่มไปยังหน้าจอโฮม" → ใช้ `apple-touch-icon.png` (180×180) เปิดแบบเต็มจอ
- **เดสก์ท็อป (Chrome/Edge):** ไอคอนติดตั้งใน address bar → เปิดเป็นหน้าต่างแอปแยก
- Service worker (`sw.js`) แคชหน้า hub + โลโก้ + ปกเกมไว้ เปิดซ้ำตอนออฟไลน์ได้ (network-first: ออนไลน์เมื่อไหร่ได้ไฟล์ใหม่อยู่เสมอ) — ถ้าเพิ่มไฟล์ถาวรใหม่แล้วอยากให้มีตอนออฟไลน์ ให้เพิ่มใน `PRECACHE` และ bump `CACHE` ใน `sw.js` (ล่าสุด `kg-play-center-v5`)
- ไอคอน PNG (192/512/maskable/apple/favicon) สร้างจากโลโก้ KG + พื้นกรมท่าด้วย sharp (ภาพต้นฉบับเป็น JPEG พื้นดำ ตัดพื้นเป็นโปร่งใสด้วยสูตร alpha ตามความสว่าง) — ไฟล์ SVG `icon.svg` / `icon-maskable.svg` ยังเป็นไอคอนน็อตเวอร์ชันเดิม ไว้เป็นต้นฉบับสำรอง
- เปลี่ยนธีมสีแถบสถานะ: `theme_color` / `background_color` ใน `manifest.webmanifest` + `<meta name="theme-color">` = `#0b0f17`
- `og:image` / `twitter:image` ชี้ไป `https://kawinp-droid.github.io/games/assets/og-cover.jpg` (absolute URL เพราะ scraper ต้องดึงจากภายนอกได้)

## วิธีเพิ่มเกมใหม่
1. เตรียมภาพปกแนวนอนกว้าง 1280×427 (3:1) จากภาพในเกมจริง — แคปเกมด้วย Playwright แล้วครอป หรือใช้ BG/ภาพศิลป์ของเกม → บันทึกเป็น `assets/<slug>.jpg` (JPEG q82 ~30–100KB)
2. ก๊อปบล็อก `<a class="card ...">` ใน `index.html` แล้วแก้ชื่อ/แท็ก/คำอธิบาย/ลิงก์/รูป/alt
3. เพิ่มชื่อไฟล์รูปใน `PRECACHE` ของ `sw.js` และ bump เลข `CACHE` (v5 → v6)
4. commit + push เข้า `main` → เว็บอัปเดตอัตโนมัติ (~1 นาที)

## หมายเหตุ
- ไม่มี dependency / ไม่มี external request (ฟอนต์ใช้ system font, รูปอยู่ใน repo)
- ภาพปกการ์ด 3 รูปเป็น**ภาพจากเกมจริง** ไม่ใช่ภาพ AI: Restuarush กับ อสูรข้ามยุค แคปจากหน้าเล่นจริง (Playwright, มือถือ/แนวนอน) แล้วครอปเป็น 3:1; Bolt Sort ครอปโซนน็อตจากภาพพื้นหลังเมนูจริงของเกม (`bolt-sort/src/assets/art/menu.jpg`)
- ภาพปกชุดก่อนหน้า (key art แนวนอนที่เจนด้วย FLUX.2 [klein] 4B) ถูกแทนที่แล้ว — ดูประวัติ git ถ้าอยากได้คืน
- ภาพปกเกม Bolt Sort เวอร์ชันแรกสุดเคยแคปจากหน้าเกม (ดูวิธีใน `mobile-game-plan/bolt-sort/README.md`)
