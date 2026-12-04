markdown
# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
นายธำรงชัย ฉาไธสง (รหัสนักศึกษา 6714951013)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   bash
   docker-compose up -d
  

## ผลการทดสอบการทำงาน
### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="961" height="1079" alt="Screenshot 2026-12-04 135720" src="https://github.com/user-attachments/assets/97f8c097-5870-4c2d-a532-7941ddc818b3" />

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="955" height="1079" alt="Screenshot 2026-12-04 140101" src="https://github.com/user-attachments/assets/dc8140da-3f02-4a33-bca4-bf85632a764a" />
