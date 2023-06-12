สมมติว่าเราต้องการ checkout branch ชื่อ performance จาก upstream repository ให้ดำเนินการดังนี้

เริ่มจากการ fetch จาก upstream

`$ git fetch upstream`

จากนั้น checkout

`$ git checkout --track upstream/performance`