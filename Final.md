## Phase 3: Evaluation & Improvement
## สรุป Architecture ฟังก์ชันและขั้นตอนการทํางาน ของระบบ พร้อมไดอะแกรม
**1. System Architecture**

ระบบ TU Lost & Found ถูกออกแบบโดยแบ่งการทำงานออกเป็น 2 ส่วนหลัก คือส่วนของ Line Platform สำหรับ User และ AWS Services สำหรับการประมวลผลหลังบ้าน
* องค์ประกอบหลักของระบบ

1.1 LINE Platform (ส่วน User)
- ผู้ใช้ได้แก่นักศึกษาและบุคลากรเข้าถึงระบบ LINE LIFF ที่พัฒนาด้วย HTML, CSS, JavaScript ที่มีอยู่ 4 หน้าหลักได้แก่ lost.html (หน้าแจ้งของหาย), found.html (หน้าแจ้งพบของ), search.html (หน้าค้นหา) และ Admin Page (หน้าสำหรับเจ้าหน้าที่)

1.2 AWS S3 Bucket (สำหรับการทำ Serverless)
- ใช้ในการ Host file หน้าเว็บทั้งหมด (HTML, CSS, JS) เพื่อให้ LINE LIFF และ Admin สามารถเรียกใช้หน้าเว็บเหล่านี้ได้

1.3 AWS S3 Bucket (สำหรับการเก็บไฟล์รูป)
- ใช้เก็บไฟล์รูปภาพ (jpg, png) ที่ User และ Admin Upload เข้ามา

1.4 AWS Lambda (ส่วนของ Logic)
- ทำหน้าที่เป็น Backend API ทั้งหมดของระบบ ประมวลคำสั่งที่ส่งมาจากหน้า LINE LIFF และ Admin Page ประกอบด้วย 4 function หลัก

1.5 AWS DynamoDB (NoSQL Database)
- Table Name : Items_TU
- ใช้เก็บข้อมูล Metadata ทั้งหมดของการแจ้งของหาย/พบของ
- มีการใช้ GSI1 สำหรับการ Query ข้อมูลตาม status

1.6 AWS IAM & Monitoring
- IAM Role (Library Staff) : กำหนดสิทธิ์ให้ Lambda Function สามารถเข้าถึง DynamoDB และ S3
- CloudWatch ใช้สำหรับ Monitor การทำงานและ Log ของ Lambda Functions

**2. System Functions**
- แบ่งออกเป็น Lambda Function 4 ตัว

**2.1 found_items_function.py**
- Trigger : found.html
Action : upload_image
1. รับไฟล์รูปภาพ (Base64) จาก LIFF
2. อัปโหลดรูปไปยัง S3 Bucket (tu-lostfound-pictures)
3. คืน image_url (ลิงก์ของรูปภาพ) กลับไปให้ LIFF

Action : report_found
1. รับข้อมูลจากฟอร์มทั้งหมด พร้อม image_url 
2. สร้าง Case ID 
3. ตั้งค่า status เริ่มต้นเป็น "รอรับคืน"
4. บันทึกข้อมูลทั้งหมดลงใน DynamoDB (Table Items_TU)

**2.2 report-lost-item-function.py**
- Trigger : lost.html
- Action : 
1. รับข้อมูลจากฟอร์มทั้งหมด รวมถึง รูปภาพ (Base64) มาในครั้งเดียว 
2. ทำการอัปโหลดรูปภาพไปยัง S3 Bucket (tu-lostfound-pictures) ภายใน Lambda เอง 
3. สร้าง Case ID 
4. ตั้งค่า status เริ่มต้นเป็น "แจ้งแล้ว" 
5. บันทึกข้อมูลทั้งหมด (รวม image_url ที่เพิ่งอัปโหลด) ลงใน DynamoDB

**2.3 search-items-function.py**
- Trigger : search.html เรียกใช้จาก search.html
- Action : User Mode
1. ทำการ Scan (ค้นหาทั้งตาราง) ใน DynamoDB 
2. กรองผลลัพธ์ (Filter) ในโค้ด Python ตาม keyword, location, date ที่ผู้ใช้กรอก

Action : Admin Mode เรียกใช้จาก admin.html
1. รับ search_mode='admin'
2. (Query GSI) หากมีการกรอง status (เช่น status='รอรับคืน') ระบบจะใช้ GSI1 เพื่อ Query ข้อมูล
3. (Scan) หากไม่มีการกรอง status ระบบจะ Scan ทั้งตาราง
- Output : คืนค่าเป็น JSON List ของรายการทั้งหมดที่พบ

**2.4 Admin_Update.py**
- Trigger : admin.html
Action : change_status
1. รับ item_id และ new_status
2. UpdateItem ใน DynamoDB เพื่ออัปเดต status

Action : update
1. รับ item_id และข้อมูลที่ต้องการแก้ไข 
2. UpdateItem ใน DynamoDB เพื่อแก้ไขข้อมูล

Action : delete
1. รับ item_id ที่ต้องการลบ 
2. ค้นหา image_url ของรายการนั้น 
3. เรียก S3 เพื่อ DeleteObject (ลบไฟล์รูปภาพ) ออกจาก Bucket 
4. DeleteItem ใน DynamoDB เพื่อลบรายการข้อมูลนั้นออกจากฐานข้อมูล

**3. Workflows**

* Workflow 1 : ผู้ใช้แจ้งพบของ
1. User เข้าหน้า LINE LIFF (found.html) และเลือกรูปภาพ
2. JS เรียกใช้ found_items_function
3. Lambda function (found_items_function.py) อัปโหลดรูปไปยัง S3 และคืน image_url
4. JS ได้รับ image_url กลับมาเก็บไว้
5. User กรอกข้อมูลใน form จนครบ และกดยืนยัน
6. JS เรียก found_items_function (Action : report_found) พร้อมส่งข้อมูล form + image_url
7. Lambda function (found_items_function.py) บันทึกข้อมูลลงใน DynamoDB (ตั้งสถานะ "รอรับคืน") 
8. คืน Case ID ให้ผู้ใช้

* Workflow 2 : ผู้ใช้แจ้งของหาย
1. User เข้าหน้า LINE LIFF (lost.html)
2. User กรอกข้อมูลใน form และเลือกรูปภาพ
3. JS เรียก report-lost-item-function พร้อมส่งข้อมูลทั้งหมด
4. Lambda function (report-lost-item-function.py) ทำการ Upload รูปไปยัง S3 
5. บันทึกข้อมูลลงใน DynamoDB (ตั้งสถานะ "แจ้งแล้ว") 
6. คืน Case ID ให้ผู้ใช้

* Workflow 3 : Admin จัดการข้อมูล
1. Admin เปิด admin.html (จาก S3 Bucket)
2. JS เรียกใช้ search-items-function.py
3. Lambda function (search-items-function.py) Query หรือ Scan ข้อมูลจาก DynamoDB และส่งรายการทั้งหมดกลับมา
4. หน้า admin.html แสดงผลข้อมูลในตาราง
5. Admin กดปุ่มลบบนรายการ
6. Admin กดปุ่ม "ลบ" (Delete) บนรายการใดรายการหนึ่ง
7. JS เรียก Admin_Update.py (Action : delete พร้อม item_id)
8. Lambda (Admin_Update.py) ค้นหา image_url ของรายการนั้นใน DynamoDB 
9. สั่งลบไฟล์รูปภาพใน S3 (ถ้ามี) 
10. สั่งลบรายการใน DynamoDB
9. หน้า admin.html โหลดข้อมูลซ้ำ
## บทวิเคราะห์ตาม Well Architected Framework ซึ่งมีความชัดเจน เจาะจง มีหลักฐานรองรับในการวิเคราะห์
**TU Lost&Found System Architecture**
<img width="1447" height="850" alt="Screenshot 2025-11-16 194238" src="https://github.com/user-attachments/assets/354bb52d-dc16-4286-bb71-d5e8def63e7c" />

**1. Operational Excellence**

* ข้อดี : ระบบดูแลง่ายและยืดหยุ่น เพราะมีการแยกฟังก์ชัน Lambda ออกจากกันชัดเจนตามหน้าที่ทำให้การแก้ไขจุดหนึ่งไม่กระทบจุดอื่น

* จุดปรับปรุง : ระบบยังขาดการแจ้งเตือนเมื่อเกิดข้อผิดพลาด เมื่อเกิดข้อผิดพลาดแล้วเจ้าหน้าที่จะทราบก็ต่อเมื่อเข้ามาดู Log เอง

**2. Security**

* ข้อดี : มีการจำกัดสิทธิ์การเข้าถึงข้อมูลของระบบผ่านการใช้ IAM Role ไม่เปิดสิทธิ์กว้างเกินไป

* จุดปรับปรุง : หน้า Admin ไม่มีระบบ Login ถ้ามีคนรู้ลิงก์สามารถเข้าไปลบหรือแก้ไขข้อมูลได้ทันที

**3. Reliability**

* ข้อดี : ระบบรองรับคนใช้งานจำนวนมากได้พร้อมกันโดยไม่ล่มจากการใช้ Auto-scaling

* จุดปรับปรุง : การทำงานบางอย่างแยกเป็น 2 ขั้นตอน เช่น อัปโหลดรูปก่อน แล้วค่อยบันทึกข้อมูล ถ้าขั้นแรกผ่านแต่ขั้นที่สองล้มเหลวอาจทำให้เกิดปัญหาขึ้นได้

**4. Performance Efficiency**

* ข้อดี : การค้นหาของ Admin เร็วมาก เพราะออกแบบฐานข้อมูลโดยใช้ GSI Query ทำให้ดึงข้อมูลเฉพาะที่ต้องการได้ทันที

* จุดปรับปรุง : การค้นหาของผู้ใช้ทั่วไปยังไม่มีประสิทธิภาพ เพราะระบบใช้วิธี Scan ยิ่งข้อมูลเยอะจะยิ่งช้า

**5. Cost Optimization**

* ข้อดี : จ่ายเงินตามการใช้งานจริง (Serverless Pay-as-you-go) ช่วยลดต้นทุนในช่วงเวลาที่คนใช้น้อย

* จุดปรับปรุง : วิธีการค้นหาของผู้ใช้ทั่วไป (Scan) ใช้ทรัพยากรเยอะ ทำให้เสียค่าใช้จ่ายสูงกว่าที่ควรจะเป็น

**6. Sustainability**

* ข้อดี : ใช้ทรัพยากรคุ้มค่า ไม่มีการเปิดคอมพิวเตอร์ทิ้งไว้

* จุดปรับปรุง : ควรมีระบบลบข้อมูลเก่าหรือรูปภาพที่หมดอายุทิ้งอัตโนมัติ
## ผลการทดสอบการนําไปใช้งานจริง (หากมีจะได้รับพิจารณา *Extra credit*)
<!---รูปภาพแบบสอบถาม---->
* หมายเหตุ: เนื่องจากช่วงที่ผ่านมาพี่แอดมินไม่สะดวกที่จะให้ลองทดสอบระบบ จึงขออนุญาตเเพิ่มผลการทดสอบการนำไปใช้จริงไว้ทีหลัง
## ภาพแสดงผลรวมในการทํางานจาก Github Repo Project
<!---รูปภาพผลรวมในการทํางานจาก Github Repo Project---->
## Lessons Learned: อะไรที่ได้เรียนรู้ทางเทคนิคและการทํางานเป็นทีมของแต่ละคน
<!---Bomb Lessons Learned----> 
***
<!---Mai Lessons Learned---->
***
<!---Aten Lessons Learned---->
***
<!---Aim Lessons Learned---->
***
<!---Film Lessons Learned---->
***
<!---Nut Lessons Learned---->
**UI **
	* การประยุกต์ใช้ฟังก์ชันและเทคนิคการออกแบบใหม่ๆ: ได้มีการฝึกฝนและทดลองใช้ฟังก์ชันและเครื่องมือใหม่ๆ ในโปรแกรมออกแบบ รวมถึงการประยุกต์ใช้เทคนิคการออกแบบเพื่อเพิ่มประสิทธิภาพและความทันสมัยของ UI
	* การออกแบบที่เน้นการใช้งานจริงและผู้ใช้งานเป็นศูนย์กลาง:
	* ได้ออกแบบโดยคำนึงถึงความสำคัญของการสร้างสรรค์งานออกแบบที่ สวยงาม น่าดึงดูด ขณะเดียวกันก็ต้อง ใช้งานง่าย เพื่อกระตุ้นให้ผู้ใช้งานอยากเข้ามาใช้งาน
	 * ได้เรียนรู้การออกแบบฟังก์ชันที่คำนึงถึงความต้องการเฉพาะเจาะจงของกลุ่มเป้าหมายที่แตกต่างกัน ทั้งผู้ใช้งานทั่วไป และผู้ดูแลระบบ ทำให้ตอบโจทย์การใช้งานจริง
ด้านประสิทธิภาพและการทำงานเป็นทีม 
	*  สมาชิกในทีมทุกคนสามารถ ทำงานร่วมกันได้อย่างเป็นระบบ มีการแบ่งภาระงานและความรับผิดชอบที่ชัดเจนและเป็นสัดส่วน 
 	* สมาชิกทุกคนแสดงให้เห็นถึง ความรับผิดชอบต่อหน้าที่ของตัวเองได้ดี และสามารถส่งมอบงานในส่วนที่ได้รับมอบหมายได้อย่างมีคุณภาพและตรงตามกำหนด
	* ทีมมีการ ช่วยเหลือและสนับสนุนกันอย่างดี เมื่อมีข้อติดขัดหรือปัญหา
 	* ทุกคนกระตือรือร้นในการ แสดงความคิดเห็นและมุมมองของตัวเอง ในทุกขั้นตอนของงาน 

***
<!---HereRapin Lessons Learned---->
***
## Impact & Next Steps: ระบบนี้สามารถต่อยอดอย่างไร
การเพิ่ม Security ฝั่งแอดมิน เนื่องจาก Project นี้เราโฟกัสแค่การแจ้งของหาย/เจอของหายยังไม่มีช่องทางที่รวดเร็วและมีประสิทธิภาพ , ติดตามได้ยาก , ไม่มีฐานข้อมูลส่วนกลางที่ผู้ใช้ทุกคนสามารถเข้าถึงได้ , เจ้าหน้าที่ใช้เวลามากในการรับเรื่อง ทำให้เราไม่ได้เพิ่มหน้า Login ฝั่ง admin
***
