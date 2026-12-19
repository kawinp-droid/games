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
├─ assets/
│  ├─ restuarush.jpg           ภาพปก 430×932 (แคปจากหน้าเกม)
│  ├─ myth-rpg-idle-play.jpg
│  ├─ bolt-sort.jpg
│  └─ favicon.svg
├─ .nojekyll
└─ .github/workflows/deploy.yml   push เข้า main → deploy GitHub Pages
```

## วิธีเพิ่มเกมใหม่
1. แคปหน้าจอเกม (มือถือ 430×932) → บันทึกเป็น `assets/<slug>.jpg`
2. ก๊อปบล็อก `<a class="card ...">` ใน `index.html` แล้วแก้ชื่อ/คำอธิบาย/ลิงก์/รูป
3. เพิ่มสี accent ใน `style.css` (`.card.<class> { --accent: #xxxxxx; }`)
4. commit + push เข้า `main` → เว็บอัปเดตอัตโนมัติ (~1 นาที)

## หมายเหตุ
- ไม่มี dependency / ไม่มี external request (ฟอนต์ใช้ system font, รูปอยู่ใน repo)
- ภาพปกเกมสร้างใหม่ได้ด้วย Playwright (ดูวิธีใน `mobile-game-plan/bolt-sort/README.md`)
