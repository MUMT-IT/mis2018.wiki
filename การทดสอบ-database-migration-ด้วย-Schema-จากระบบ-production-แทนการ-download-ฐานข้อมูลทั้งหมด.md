เนื่องจากฐานข้อมูลในระบบ production อาจมีขนาดใหญ่เกินไปในการ download มาเพื่อการทดสอบระบบหรือการปรับปรุงฐานข้อมูล
เพื่อแก้ไขปัญหานี้ เราสามารถ download เฉพาะ Schema ซึ่งคือโครงสร้างของฐานข้อมูลได้ ซึ่งขนาดไฟล์จะไม่ใหญ่ โดยดำเนินการตามขั้นตอนต่อไปนี้


หากยังไม่มีไฟล์ schema ให้รันคำสั่งต่อไปนี้ โดยเปลี่ยนชื่อ YOUR_APP_NAME ให้เหมาะสม

```bash
pg_dump \
  --schema-only \
  --no-owner \
  --no-privileges \
  $(heroku config:get DATABASE_URL --app YOUR_APP_NAME) \
  > schema.sql
```

1) สร้าง database ใหม่ตั้งชื่อที่เหมาะสม โดยรันคำสั่งต่อไปนี้

```bash
created my_new_db
```

2) โหลด Schema เข้าฐานข้อมูลด้วยคำสั่งต่อไปนี้

```bash
psql -d my_new_db -f schema.sql
```

3) เพิ่ม alembic_version number ด้วยคำสั่งต่อไปนี้ใน PSQL

```sql
INSERT INTO alembic_version (version_num) VALUES ('xxxxxxxxxx');
```

หรือรัน

```bash
flask db stamp xxxxxxxxx
```

โดย xxxxxxxxx หมายถึง alembic version number ล่าสุด หากไม่ทราบให้ใช้คำสั่งต่อไปนี้

```bash
heroku run flask db heads --app mummtmis
```

4) จากนั้นรันคำสั่ง

```bash
flask db upgrade
```

หากต้องการ download seeding data เพื่อทดสอบระบบสามารถทำได้ดังนี้ (หมายเหตุ อาจจำเป็นต้อง download ตารางที่มี references มาประกอบด้วย)

```bash
pg_dump --data-only --column-inserts --no-owner --no-privileges \
-t public.staff_account \
-t public.staff_personal_info \
-t public.roles \
"$(heroku config:get DATABASE_URL --app mumtmis)" > seed_data.sql
```

ตามด้วย

```bash
psql -d my_new_db -f seed_data.sql
```

