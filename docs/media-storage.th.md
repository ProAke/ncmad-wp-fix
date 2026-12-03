# แยกรูป WordPress ออกจาก Git และ workspace

ใช้ Google Drive เป็นที่เก็บสื่อสำหรับ staging และสำรอง ส่วนเว็บจริงให้เสิร์ฟรูปจาก `wp-content/uploads` บนโฮสต์เดิม หรือจาก CDN/object storage ที่ตั้งค่าสำหรับเว็บโดยเฉพาะ ไม่ใช้ลิงก์แชร์ Drive เป็น URL รูปในหน้าเว็บ และไม่ต้องเปิด Drive เป็นสาธารณะ

## เตรียมคลังรูปใน Drive

- โฟลเดอร์ **NCMAD - Staging Media** ใน My Drive มี `uploads/2015/10/` พร้อมตัวอย่าง JPEG 4 ไฟล์ที่คัดลอกภายใน Drive จากสำเนาเก่า เป็นชุดทดลอง ไม่ใช่สื่อทั้งหมดของเว็บปัจจุบัน
- สำหรับชุดจริง ให้ผู้ดูแลโฮสต์ส่งออกเฉพาะสื่อที่อนุมัติจาก `wp-content/uploads` ของสำเนาล่าสุดมายัง `NCMAD - Staging Media/uploads/` คงชื่อและโครงสร้างเดิม เช่น `2020/03/banner.jpg` รวมไฟล์ย่อที่ WordPress อ้างถึง (`srcset`) เพื่อให้ URL เดิมใช้ได้ ตรวจว่าไม่มี PHP, HTML, ไฟล์ตั้งค่า, dump, หรือไฟล์แนบจากฟอร์มที่ไม่ควรเผยแพร่ อย่าใช้สำเนาเก่าทับสื่อปัจจุบัน
- ตรวจจำนวนไฟล์และตัวอย่าง checksum กับต้นทางก่อนใช้ ใน Git เก็บเพียงโค้ด, คู่มือ และรายการ path ที่ไม่เปิดเผยข้อมูลส่วนตัว ไม่ใส่รูปจริง รหัสผ่าน หรือลิงก์ดาวน์โหลดแบบมี token

## ดึงเมื่อจะใช้งานใน staging

ทางเลือกง่ายที่สุดคือเลือกดาวน์โหลดเฉพาะไฟล์ที่ต้องใช้จาก Drive ไปยังโฟลเดอร์ชั่วคราว **นอก repo** โดยรักษาโครงสร้าง `uploads/YYYY/MM/` หรือใช้ตัวอย่างด้านล่างบน Linux/macOS/WSL หากติดตั้ง [rclone](https://rclone.org/drive/) แล้ว ตั้ง remote ชื่อ `ncmad-drive` ให้เข้าถึง My Drive ด้วยบัญชีที่ได้รับอนุญาต (สิทธิ์อ่านอย่างเดียวก็พอ) ตั้งค่านอก repo ด้วย `rclone config` ไม่ส่ง token มาในแชต

รันจาก repo หลังตั้ง `.env` และเปิด `db wordpress` ตามคู่มือกู้คืน หากกำลังเตรียมเว็บใหม่อย่าเพิ่งเปิด gateway:

```sh
(
  set -eu
  scratch=$(mktemp -d)
  trap 'rm -rf -- "$scratch"' EXIT
  remote='ncmad-drive:NCMAD - Staging Media/uploads'
  manifest='staging/media-sample.txt'

  rclone copy "$remote" "$scratch/uploads" --files-from-raw "$manifest" --drive-skip-shortcuts
  # ตรวจว่ามีไฟล์ครบและ checksum ตรง ก่อนคัดเข้าคอนเทนเนอร์
  rclone check "$remote" "$scratch/uploads" --files-from-raw "$manifest" --drive-skip-shortcuts
  while IFS= read -r path; do
    test -s "$scratch/uploads/$path" || { printf 'Missing: %s\n' "$path" >&2; exit 1; }
  done < "$manifest"

  docker compose exec -T wordpress mkdir -p /var/www/html/wp-content/uploads
  docker compose cp "$scratch/uploads/." wordpress:/var/www/html/wp-content/uploads/
  docker compose exec -T wordpress chown -R www-data:www-data /var/www/html/wp-content/uploads
)
```

ใช้รายการที่ตรวจแล้วแทน `staging/media-sample.txt` เมื่อใช้สื่อจริง (หนึ่ง path ต่อบรรทัด เขียนเทียบกับ `uploads/` ไม่ใช่ URL) กู้ภาพลง **staging เท่านั้น** หากมีรูปชื่อเดียวกันอยู่แล้ว ให้ใช้ staging ใหม่หรือสำรอง volume ก่อน เพราะ `docker compose cp` สามารถเขียนทับไฟล์ได้ โฟลเดอร์ชั่วคราวจะถูกลบเมื่อจบคำสั่ง แต่รูปยังอยู่ใน Docker volume ของเว็บจำลองเพื่อให้เปิดหน้าได้แม้ไม่เชื่อมต่อ Drive

## นำงานขึ้นโฮสต์เดิม

- ถ้าแก้โค้ดหรือการตั้งค่าอย่างเดียว ให้ deploy เฉพาะชุดที่ทดสอบแล้ว รูปเดิมบนโฮสต์อยู่ที่เดิม ไม่ต้องอัปโหลดกลับหรือเปลี่ยน URL
- ถ้ามีรูปใหม่หรือรูปที่ตั้งใจแก้ ให้สำรอง `uploads` บนโฮสต์ก่อน แล้วส่งเฉพาะไฟล์ที่อนุมัติผ่าน SFTP/SSH หรือเครื่องมือโฮสต์ ใช้ WordPress Media Library สำหรับรูปใหม่ที่ต้องสร้างรายการสื่อใน WordPress ตรวจ URL, ขนาดย่อ, และการแสดงผลหลัง deploy ไม่ยก `uploads` หรือฐานข้อมูล staging ทับ production ทั้งชุด
