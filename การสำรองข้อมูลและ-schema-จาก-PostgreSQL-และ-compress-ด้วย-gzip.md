## สำรองข้อมูลด้วย pg_dump และ compress ด้วย gzip

`$ pg_dump -d mumtmis_db | gzip -9 mumtmis_db.pgsql.gz`

## นำข้อมูลเข้าฐานข้อมูลด้วย psql

`$ gunzip -c mumtmis_db.pgsql.gz | psql -d mumtmis_db`

หมายเหตุ gunzip -c uncompress ข้อมูลไปยัง standard output โดยยังรักษาไฟล์เดิมไว้