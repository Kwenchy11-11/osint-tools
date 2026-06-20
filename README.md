# OSINT Tools Quick Start

ชุดนี้มีไว้สำหรับตรวจข้อมูลสาธารณะและเก็บหลักฐานเท่านั้น หลีกเลี่ยงการดึงข้อมูลส่วนตัว การใช้บัญชีคนอื่น หรือการข้ามระบบป้องกันของแพลตฟอร์ม

## โฟลเดอร์สำคัญ

- `repos/` โค้ดจาก GitHub ที่ดึงมาเก็บไว้
- `archivebox-data/` คลังหลักฐานของ ArchiveBox
- `changedetection-data/` ข้อมูลของ changedetection.io
- `cases/` พื้นที่เก็บไฟล์รายเคส เช่น CSV, screenshot, notes

## เก็บหลักฐานหน้าเว็บหรือโพสต์

```bash
cd /Users/kwanchanokroumsuk/osint-tools/archivebox-data
archivebox add 'https://example.com/page-or-post'
archivebox server
```

เปิดดูคลังหลักฐานที่ `http://127.0.0.1:8000`

## เช็ก username ข้ามเว็บ

```bash
sherlock username --print-found --csv
maigret username
```

เก็บผลลัพธ์ไว้ใน `cases/` ถ้าเป็นเคสจริง

## ดึงโพสต์สาธารณะจาก Facebook

ใช้เฉพาะ public page/post เท่านั้น

```bash
facebook-scraper --filename /Users/kwanchanokroumsuk/osint-tools/cases/page_posts.csv --pages 3 --format csv page_username
```

## เฝ้าดูหน้าเว็บเปลี่ยนแปลง

```bash
changedetection.io -d /Users/kwanchanokroumsuk/osint-tools/changedetection-data -p 5005
```

เปิดที่ `http://127.0.0.1:5005`

## Repo ที่ติดตั้ง/ดึงมา

- ArchiveBox: เก็บ snapshot หลักฐาน
- Sherlock: ค้นหา username ข้ามเว็บ
- Maigret: ค้นหา username และทำรายงาน
- facebook-scraper: ดึงข้อมูลจาก public Facebook page/post
- changedetection.io: เฝ้าดูการเปลี่ยนแปลงของหน้าเว็บ
- Ad-Library-API-Script-Repository: ตัวอย่างดึงข้อมูล Meta/Facebook Ads Library API
- OSINT-Framework: คลังรวมแหล่ง OSINT
