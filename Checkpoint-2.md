## Phase 2 : Initial Design & Architecture and Development 
ระยะเวลา Process : ( 12 ตุลาคม - 26 ตุลาคม )

* ออกแบบระบบบน AWS
* เตรียมการเชื่อมต่อกับ LINE Bot
* เชื่อมต่อ Line OA กับ Line Liff
* พัฒนาหน้าเว็บสำหรับ LINE LIFF และหน้าแอดมิน
***
## Updated
1. Stakeholder : นักศึกษาและแอดมิน
2. Initial Architecture Diagram
***
## 
![alt](https://github.com/Jutinut-BBBOMB/CS361/blob/main/Process/Screenshot%202025-11-16%20180317.png?raw=true)
## Progress Report
### S – Situation (สถานการณ์):
* แอปพลิเคชัน LINE OA สำหรับแจ้งของหาย/พบของ ต้องการ Interface ที่ใช้งานง่ายกว่าการพิมพ์แชทโต้ตอบ เพื่อให้ผู้ใช้สามารถกรอกข้อมูลและส่งรูปภาพได้อย่างสะดวก
* กำหนดทิศทางการออกแบบ Design และ UX ให้ตรงกัน
* ฐานข้อมูลที่รองรับการเขียนข้อมูล แจ้งของหาย/พบ และการอ่านข้อมูลที่ซับซ้อนหลายรูปแบบ เช่น แอดมินดูภาพรวม
* Architecture Diagram ยังไม่มีส่วนของ Lambda function ในการเสิร์ชข้อมูลจากตาราง DynamoDB และ ส่วนของ S3 ที่ใช้ Deploy Website
### T – Task (เป้าหมาย):
* พัฒนาหน้าเว็บแอปพลิเคชัน LIFF ที่มีฟอร์มสำหรับ "แจ้งของหาย", "แจ้งเรื่องพบของ", "ค้นหาของ" และ "หน้าสำหรับแอดมิน" และ Deploy ระบบ Front-end นี้ให้พร้อมใช้งาน  
* ออกแบบหน้าจอ Interface UI ทั้งหมดของระบบ (หน้าแจ้งของหาย, พบของ, ค้นหา, แอดมิน) ให้ใช้งานง่ายและสอดคล้องกับฟังก์ชันการทำงาน 
* แก้ไขโครงสร้างตาราง DynamoDB ให้ตรงกับ Access Patterns
* Architecture Diagram (ปรับปรุงตาม Requirement ของระบบ Lost & Found และมีส่วนของ Admin)
### A – Action (การลงมือทำ):
- เชื่อมต่อ LINE LIFF เข้ากับ LINE OA , พัฒนาหน้าเว็บ 4 หน้าด้วย HTML, CSS, และ JavaScript ตามดีไซน์ที่วางไว้ ,  Deploy Static Website on S3 (Cost Optimization , Reliability)
- Prototype ที่สามารถคลิกโต้ตอบได้ (Operational Excellence)
- AWS Lambda Function (Performance Efficiency , Cost Optimization)
1. report-lost-item-function : รับข้อมูลจากฟอร์ม "แจ้งของหาย" ของ LIFF ทำการบันทึกข้อมูล Metadata ลงใน DynamoDB และอัปโหลดไฟล์รูปภาพที่แนบมาไปจัดเก็บใน S3 Bucket
2. found_items_function : รับข้อมูลจากฟอร์ม "แจ้งเรื่องพบของ" ของ LIFF ทำการบันทึกข้อมูล Metadata ลงใน DynamoDB และอัปโหลดไฟล์รูปภาพที่แนบมาไปจัดเก็บใน S3 Bucket
3. search-items-function : ทำหน้าที่รับคำค้นจากผู้ใช้ เพื่อค้นหาข้อมูลใน DynamoDB และส่งผลลัพธ์กลับไป
- เพิ่มเติมและปรับแก้ไข Database Table
- แก้ไข AWS Architecture (Performance Efficiency , Cost Optimization)
### R – Result (ผลลัพธ์):
## **Lamda function**
### found_items
สร้าง Lamda สำหรับหน้าแจ้งเรื่องพบของ
* รอรับข้อมูลที่คนกรอกในฟอร์ม (เจออะไร, ที่ไหน, รายละเอียด)
* สร้าง "เลขที่เคส" 6 หลัก สำหรับติดตามของ
* ตั้งสถานะเริ่มต้นว่า "รอรับคืน"
* บันทึกเรื่องทั้งหมด (รายละเอียดของ, สถานที่, รูป, คนแจ้ง) ลงฐานข้อมูล
* ส่ง "เลขที่เคส" 6 หลัก กลับไปที่แอป เพื่อบอกว่า "รับเรื่องแล้ว"
<img width="906" height="418" alt="image" src="https://github.com/user-attachments/assets/57eddf50-34d0-4e69-89a5-6aa4953ca5b0" />

### report_lost_item
สร้าง Lamda สำหรับหน้าแบบฟอร์มแจ้งของหาย
* รอรับข้อมูลที่คนกรอกในฟอร์ม (ของคืออะไร, หายที่ไหน, รายละเอียด)
* ตั้งสถานะเริ่มต้นว่า "แจ้งหายแล้ว"
* สร้าง "เลขที่เคส" 6 หลัก สำหรับติดตามเรื่อง
* บันทึกเรื่องทั้งหมด (รายละเอียดของ, สถานที่, รูป, คนแจ้ง) ลงฐานข้อมูล
* ส่ง "เลขที่เคส" 6 หลัก กลับไปที่แอป เพื่อบอกว่า "รับเรื่องแล้ว"
<img width="982" height="431" alt="image" src="https://github.com/user-attachments/assets/57fe044e-483a-4e37-abc3-df5a5a99432c" />

### search_items
สร้าง Lamda สำหรับหน้า ค้นหาของหาย กับหน้า ระบบจัดการ - รายการสิ่งของที่เก็บได้
* ดึงข้อมูลจากตาราง Dynamo มาแสดงในหน้าเว็บ
* สามารถกรอกข้อมูลตามที่ผู้ใช้ต้องการ
* สามารถค้นหาของจากแค่ keyword เดียวหรือแค่วันที่ก็ได้
<img width="634" height="488" alt="image" src="https://github.com/user-attachments/assets/59e43c2a-8556-41c8-b220-f2f5f2e63daf" />

## **Data Base**
<img width="546" height="520" alt="Screenshot 2568-10-26 at 20 55 11" src="https://github.com/user-attachments/assets/c623bcc0-b4ac-476f-8874-61cd9f85cd95" />

## **Front End**
### **Found Item Form**
* หน้าแจ้งพบของ ผู้ใช้สามารถแจ้งเรื่องพบของได้ที่หน้านี้
<img width="463" height="875" alt="image" src="https://github.com/user-attachments/assets/3c72389f-2e5f-44b2-b618-3329b248bf13" />

### **Lost Item Form**
* หน้าแจ้งของหาย ผู้ใช้สามารถแจ้งเรื่องของหายได้ที่หน้านี้
<img width="455" height="868" alt="image" src="https://github.com/user-attachments/assets/ad267819-d401-45df-bde7-d9fcf6fb2b7b" />

### **Admin Panel**
* หน้า Admin สามารถจัดการรายการของที่แจ้งมาได้ที่หน้านี้
<img width="1231" height="762" alt="image" src="https://github.com/user-attachments/assets/a3ccb4e6-0ffb-46ee-9c85-7ec7608ac0c1" />
<img width="424" height="814" alt="image" src="https://github.com/user-attachments/assets/d0e62768-5c2c-4fc8-bec0-e7d3630e0e8a" />

### **Search Panel**
* หน้า Search สามารถค้นหาของและสามารถกดไปยังหน้าแจ้งของหายได้
<img width="981" height="908" alt="image" src="https://github.com/user-attachments/assets/e07debc2-6fa8-4add-9abb-bcc7b1f3e816" />
<img width="372" height="793" alt="image" src="https://github.com/user-attachments/assets/56f96224-6155-483e-8849-7a9113c5e13a" />
<img width="395" height="836" alt="image" src="https://github.com/user-attachments/assets/9d9ba767-3294-4766-9d60-2a43ce6e496c" />

### **LINE LIFF Integration**
* LINE Offial Account และ LINE LIFF สามารถใช้ได้
<img width="800" height="950" alt="image" src="https://github.com/user-attachments/assets/83359dbb-425e-4dc4-97e9-7c8574a40d13" />
<img width="1170" height="2352" alt="image" src="https://github.com/user-attachments/assets/39853ea1-5f93-4022-a9b6-b9d98c1ef3f1" />
<img width="847" height="826" alt="image" src="https://github.com/user-attachments/assets/134a6418-fed6-4f61-a3a5-782ba61fca9e" />

#  Architecture
<img width="1453" height="768" alt="Screenshot 2025-10-26 235933" src="https://github.com/user-attachments/assets/d73cc03b-b9b2-4e9f-b768-4f7bbd0a64ca" />




