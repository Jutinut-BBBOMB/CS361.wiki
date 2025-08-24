# Project Name :
TU Lost & Found
# Member : 
* นายจุติณัฏฐ์ รัตนะมงคลกุล 6609650228 Github : Jutinut-BBBOMB
* นายสุทธิพจน์ ประทุมทอง 6609650699 Github : SuttipotPrathoumthong
* นายสุรบดี ผาสุข 6609650707 Github : surabodee-pha
* นายรพินทร์ นะราช 6609650624 Github : rapinn
* นายภูริต เฟื่องฟู 6609650038 Github : PHURITfuengfu
* นางสาวกชมนต์ บริบูรณ์ 6609650145 Github : Nutkodchamon
* นางสาวพรธีรา เสาวรส 6609650517 Github : Filmps-1208 
# Problem Statement : 
* อธิบายปัญหาหรือความต้องการ (จากธุรกิจ / ชุมชน / องค์กร / โครงการ) : 
ในหอสมุดธรรมศาสตร์ ศูนย์รังสิต มีผู้ใช้งานจำนวนมากทั้งนักศึกษา อาจารย์ และบุคลากร ทำให้มีปัญหาเกี่ยวกับ การทำของหาย เช่น บัตรนักศึกษา กระเป๋า อุปกรณ์อิเล็กทรอนิกส์ หรือของใช้ส่วนตัวอยู่บ่อยครั้ง ทำให้การแจ้งของหาย/เจอของหายยังไม่มีช่องทางที่รวดเร็วและมีประสิทธิภาพ , ติดตามได้ยาก , ไม่มีฐานข้อมูลส่วนกลางที่ผู้ใช้ทุกคนสามารถเข้าถึงได้ , เจ้าหน้าที่ใช้เวลามากในการรับเรื่อง , ผู้ใช้ (นักศึกษา/บุคลากร) ไม่สะดวกในการค้นหาว่ามีใครเจอของที่ตนเองทำหายหรือไม่
* ผู้ใช้และผู้มีส่วนเกี่ยวข้อง (Stakeholders) : นักศึกษา , อาจารย์ , บุคลากรในมหาวิทยาลัย , เจ้าหน้าที่หอสมุด
# Objectives :
* คนใช้ทั่วไป (นักศึกษา / อาจารย์ / บุคลากรในมหาวิทยาลัย) 
1. แจ้งของหาย
2. แจ้งเมื่อพบสิ่งของ
3. ค้นหาของหาย/ของที่พบ
4. ติดตามสถานะ
* เจ้าหน้าที่หอสมุด
1. รับแจ้งและตรวจสอบข้อมูล
2. จัดการฐานข้อมูล
3. แจ้งเตือนผู้ใช้
# Initial Architecture Diagram : 
![alt](https://github.com/Jutinut-BBBOMB/CS361/blob/main/Initial%20Architecture%20Diagram(Image)/Screenshot%202025-05-26%20023229.png?raw=true)
# Assumption & Constraints : 

## Assumption

* ผู้ใช้ คุ้นเคยกับ LINE มากกว่าการติดตั้งแอปใหม่ เช่น LINE OA เป็นช่องทางหลัก

* ด้านข้อมูล ข้อมูลที่ส่งเข้าระบบ เช่น รายละเอียดคนหาย/เบาะแส มีความหลากหลายอ่านยากและอาจไม่ครบถ้วน → ระบบต้องรองรับการ validate ขั้นต้น

* ข้อมูลมีความละเอียดอ่อน เช่น ชื่อ, เบอร์โทร, รูปภาพ → ต้องเก็บในที่ปลอดภัย เช่น DynamoDB + S3 พร้อมเข้ารหัส

* ระบบเริ่มต้นด้วย AWS Free Tier เพื่อลดค่าใช้จ่าย และสเกลขึ้นได้หากมีผู้ใช้มากขึ้น

* ใช้ Serverless (Lambda, DynamoDB, S3) เพื่อไม่ต้องดูแลเซิร์ฟเวอร์ ลดค่าใช้จ่ายและความซับซ้อนในการดูแล

## Constraints

* Security: S3 มีความเสี่ยงด้านความปลอดภัย หาก bucket เปิดกว้างเกินไป ต้องปิด public access และใช้ pre-signed URL

* Latency: Lambda มีโอกาสเกิด cold start → ตอบสนองผู้ใช้ช้าในบางครั้ง

* Budget: ใช้ AWS Free Tier เป็นหลัก → มีข้อจำกัดด้าน resource (เช่น DynamoDB read/write capacity, Lambda execution time)

* Timeframe: เวลาพัฒนาเพียงหนึ่งเทอม → ทำให้ต้องเลือกเฉพาะฟีเจอร์ที่จำเป็นจริง ๆ ก่อน
# Well-Architected Analysis:
# Development/Improvement Plan : 
### Phase 1: Requirement & Planning
* เก็บ Requirement จากผู้ใช้และเจ้าหน้าที่
* กำหนด Use Case (แจ้งของหาย, เจอของ, ค้นหา, ติดตามสถานะ)
* ตั้ง Success Criteria (ความเร็ว, ความปลอดภัย, ความสะดวก)
### Phase 2: Initial Design & Architecture
* ออกแบบระบบบน AWS
* วาด Architecture Diagram
* เตรียมการเชื่อมต่อกับ LINE Bot
### Phase 3: Evaluation & Improvement
* ตรวจสอบตาม Well-Architected Framework (Security, Reliability, Performance, Cost, Sustainability)
* Review & Feedback จากผู้ใช้จริง
* ปรับปรุงระบบตามข้อเสนอแนะ

# Success Criteria : ฟอร์มให้คะแนน