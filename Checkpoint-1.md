#  Phase 1 : Requirement & Planning 
ระยะเวลา Process : ( 17 กันยายน - 28 กันยายน )
* เก็บ Requirement จากผู้ใช้และเจ้าหน้าที่
* กำหนด Use Case (แจ้งของหาย, เจอของ, ค้นหา, ติดตามสถานะ)
* ตั้ง Success Criteria (ความเร็ว, ความปลอดภัย, ความสะดวก)
* กำหนด Service ที่จะใช้ให้สอดคล้องกับ Requirements
***
## Updated
1. Problem Statement : ปัจจุบันยังไม่มีระบบที่ช่วยจัดการระบายของที่เก็บไว้แล้วเจ้าของยังไม่มาเอาคืนเป็นเวลานานอย่างเป็นระบบ 
2. Objective : ตัดการแจ้งเตือนสำหรับผู้ดูแลระบบออก
3. Initial Architecture Diagram
<!---------ใส่รูป------> 
4. Assumption 
* ผู้ใช้ คุ้นเคยกับ LINE มากกว่าการติดตั้งแอปใหม่ เช่น LINE OA เป็นช่องทางหลัก

* ด้านข้อมูล ข้อมูลที่ส่งเข้าระบบ เช่น รายละเอียดของหาย มีความหลากหลายและอาจไม่ครบถ้วน → ระบบต้องรองรับการ validate ขั้นต้น

* ข้อมูลมีความละเอียดอ่อน เช่น รูปภาพบัตรประชาชน , เลขบัตรประชาชน → ต้องเก็บในที่ปลอดภัย เช่น DynamoDB + S3 พร้อมเข้ารหัส

* ระบบเริ่มต้นด้วย AWS Free Tier เพื่อลดค่าใช้จ่าย และสเกลขึ้นได้หากมีผู้ใช้มากขึ้น

* ใช้ Serverless (Lambda, DynamoDB, S3) เพื่อไม่ต้องดูแลเซิร์ฟเวอร์ ลดค่าใช้จ่ายและความซับซ้อนในการดูแล

5. Success Criteria : ความสะดวก , ความแม่นยำ , ความเร็ว
* ทำ Usability Test 10-15 คน ต้องได้อย่างน้อย 80% ของผู้ใช้บอกว่า “ใช้งานง่าย” และสามารถแจ้ง/ค้นหาของหายได้เสร็จภายใน 2 นาที
* ทดสอบค้นหาของหาย โดยมีข้อมูลจริงในระบบค้นหาเจอผลลัพธ์ที่ถูกต้องอย่างน้อย 90%
* วัดเวลาตั้งแต่ผู้ใช้ส่งข้อมูล → ระบบส่งผลลัพธ์กลับเวลาตอบกลับเฉลี่ย ≤ 2 วินาที


***
![alt](https://github.com/Jutinut-BBBOMB/CS361/blob/main/Process/Screenshot%202025-11-16%20180253.png?raw=true)
***
## Progress Report
### S – Situation (สถานการณ์):
Pain Point :
* ระบบแจ้งและค้นหาของหายเข้าถึงยาก
* การประชาสัมพันธ์ยังไม่ทั่วถึง
* ระบบการจัดการระบายของไม่มีความเป็นระบบ
### T – Task (เป้าหมาย):
* ลดระยะเวลา Process การแจ้งเรื่อง 
* การเก็บข้อมูลเพิ่มเติม 
* ออกแบบ Prototype 
* Architecture Diagram (ปรับปรุงตาม Requirement ของระบบ Lost & Found) 
* ออกแบบ Database เบื้องต้น 
### A – Action (การลงมือทำ):
- ออกแบบ Figma (Operational Excellence)
- ออกแบบ AWS Architecture (Reliability , Performance Efficiency)
- กำหนด Field Name ใน Database (Performance Efficiency , Cost Optimization)
- สอบถาม Requirement เพิ่มเติมจากเจ้าหน้าที่หอสมุดป๋วย (Operational Excellence)
- สร้าง Account Line OA (Reliability , Performance Efficiency)
### R – Result (ผลลัพธ์):
# รูปภาพ Figma 
### หน้าหลักของแชท
<img width="393" alt="iPhone 16 - หน้าหลักของแชท" src="https://github.com/user-attachments/assets/f0773377-23af-47b5-9b80-78998d7ce717" />

### หน้ารายงานแจ้งของหาย
| | |
|---|---|
|<img width="393" alt="iPhone 16 - หน้ารายงานแจ้งของหาย 1" src="https://github.com/user-attachments/assets/5597d9ab-9bae-49e5-8876-a97e629e11b9" />|<img width="393" alt="iPhone 16 - หน้ารายงานแจ้งของหาย 2" src="https://github.com/user-attachments/assets/ab4810b6-2d97-4726-a755-f582dc09f1eb" />|

### หน้ารายงานพบของหาย
| | |
|---|---|
|<img width="393" alt="iPhone 16 - หน้ารายงานพบของหาย 1" src="https://github.com/user-attachments/assets/40510f1c-a34a-42f7-b574-d7fbda1fcd44" />|<img width="393" alt="iPhone 16 - หน้ารายงานพบของหาย 2" src="https://github.com/user-attachments/assets/4779ec22-c7d3-4786-bcea-e528ae77d444" />|


#  Architecture
![alt](https://github.com/Jutinut-BBBOMB/CS361/blob/main/Initial%20Architecture%20Diagram(Image)/TU%20Lost&Found%20System%20Architecture.png?raw=true)
#  Account Line OA
<img width="1170" height="2289" alt="image" src="https://github.com/user-attachments/assets/434b8e26-f176-4ff5-8170-6328bc3d354c" />


#  Field Name
<img width="1920" height="580" alt="relational schema" src="https://github.com/user-attachments/assets/49f13689-2a3b-416f-80be-1fd9dcb67871" />

# Document Requirement
<img width="1508" height="1119" alt="requirement" src="https://github.com/user-attachments/assets/73b961cf-b6aa-46ef-889a-10414a276bf5" />
