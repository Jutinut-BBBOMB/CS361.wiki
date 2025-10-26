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





