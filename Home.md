Welcome to the thingscontrol wiki!

# thingscontrol
**Things Control** - control anything as you want. 
ควบคุมสิ่งที่คุณต้องการ 
 
เป็นการใช้ netpie.io rest api https://github.com/netpieio/microgear-restapi
 
ใน source code นี้จะประกอบไปด้วย code ที่เขียนขึ้นด้วย C, PHP โดยการใช้ rest api PUT GET topic จากบริการของ netpie โดยจะมีการใช้ library ดังต่อไปนี้ได้แก่ 
cURL (https://github.com/curl/curl) สำหรับการเรียกใช้ rest api ในภาษา C, 

json-c (https://github.com/json-c/json-c) สำหรับการแกะค่าที่ได้จาก netpie ซึ่ง netpie จะส่งค่ากลับมาเป็น json array, 

libconfig (http://www.hyperrealm.com/libconfig/)  สำหรับอ่านค่าจาก file ซึ่งค่าเหล่านี้ได้แก่ ค่าที่ได้จากการสมัครใช้ netpie ได้แก่ application id, key, secret และค่าอื่นที่เรากำหนดขึ้นใช้งาน, 

wiringPi (http://wiringpi.com/) สำหรับการควบคุม GPIO ของ raspberry pi โดย code ทั้งหมดนี้ ทดสอบการใช้งานบน  raspberry pi 3 raspberry pi zero และ automation phat.
 
**ตัวแปรที่ใช้งานจะมีอยู่ดังนี้**
 
* Profile - สำหรับการตั้งค่าให้อุปกรณ์ทำงาน ในที่นี้จะเป็น profile ที่กำหนดสำหรับการควบคุมการปิดเปิดน้ำ โดยสามารถกำหนดวันทำงานแต่ละวันได้ เช่น จันทร์, อังคาร และกำหนดเวลาเปิดได้ สามเวลา รวมถึงระยะเวลาที่จะให้เปิด (กำหนดได้ค่าเดียว) รูปแบบของ profile เป็นดังนี้ 0123456TTTHHMMHHMMHHMM01 
ค่า 0123456 คือ วันในสัปดาห์ เริ่มจาก อาทิตย์ … ถึง เสาร์ ถ้าค่าเป็น F หมายถึงไม่ให้ทำงานในวันนั้น ค่า 0 คือวันอาทิตย์ ค่า 6 คือวันเสาร์ 
TTT คือการกำหนดให้ ว่าจะให้เปิดทำงาน ตามเวลาที่กำหนดหรือไม่ กำหนดได้ สามครั้งใน 1 วัน เรียงลำดับกันไป ค่า T หมายถึง Enable หรือให้ทำงาน ค่า F หมายถึง Disable หรือไม่ทำงาน
01 หมายถึงระยะเวลาที่จะให้ทำงาน หน่วยเป็น นาที 

* Profile8 - สำหรับการตั้งค่าเวลาได้ 8 รูปแบบอิสระโดยมีตัวแปรดังนี้ FF2345FT09090101103070 โดย 7 ตัวแรกเป็นวันอาทิตย์-เสาร์ ตัวที่ 8 มีค่าได้เป็น T,F,0,1 T=Timer, F=Disable, 0=Off, 1=On /ถัดมา 0909 คือ ชั่วโมง นาที ที่ให้ทำงาน / 01 สองตัวต่อมาเป็น เวลาของ Timer เป็นนาทีและชั่วโมง ถัดมาเป็นการสั่งให้ทำงานซ้ำ (1) หรือว่าทำครั้งเดียว (0) ถ้าทำครั้งเดียวจะใช้ค่าต่อมาคือ วันและเดือน (0307) หมายถึง วันที่ 3 เดือนกรกฎาคม เป็นตัวกำหนดทำงาน ต่อจากวันที่จะเป็นหมายเลขของ relay (0-3) ซึ่งจะถูกกำหนดใน thingscontrol.h โดยค่าเหล่านี้จะถูกนำไปสร้างเป็น cron job เพื่อทำงานตามที่กำหนด

* การตั้งค่า profile นั้นจะทำผ่าน mobile app (android) ที่สร้างจาก app inventor จากนั้น app (ThingsControl) จะส่งค่าต่าง ๆ ไปเก็บที่ netpie และเก็บลงในฐานข้อมูลของ app ใน mobile สามารถที่จะกำหนด key, secret, โดยใช้ id (topic) กำหนดเพื่อให้การทำงานสามารถแยกกันระหว่างอุปกรณ์ได้ 

* Status - สถานะการทำงานของอุปกรณ์ นอกจากเป็นตัวบอกสถานะแล้วยังสามารถใช้กำหนดให้เปิดหรือปิดอุปกรณ์ได้ ขึ้นอยู่กับการเรียกใช้โปรแกรม 

* Control - ควบคุมการทำงานของอุปกรณ์ โดยตรง สั่งให้ทำงาน กำหนดค่าเป็น “ON” หรือ “1”    สั่งให้หยุดทำงาน กำหนดค่าเป็น “OFF” “0”


**ตัวอย่าง crontab ที่ถูกสร้างจาก profile**

52 06 * * 0,1,2,3,4,5,6 /home/pi/thingscontrol/bin/thingsontimer 01 0 >> /var/log/thingsontimer.log 2>&1

00 12 * * 0,1,2,3,4,5,6 /home/pi/thingscontrol/bin/thingsontimer 01 0 >> /var/log/thingsontimer.log 2>&1

57 08 * * 0,1,2,3,4,5,6 /home/pi/thingscontrol/bin/thingsontimer 01 0 >> /var/log/thingsontimer.log 2>&1

 
 
**[thingscontrol]**

thingscontrol.conf - ไฟล์เก็บค่าที่จำเป็นต่อการใช้งานของโปรแกรม (uri, app id, topic, key, secret . . .)

profile.conf, profile8.conf - เก็บค่าการตั้งสถานะ เพื่อเปรียบเทียบว่าแตกต่างจากค่าที่ได้รับมาจาก netpie หรือไม่ ถ้าแตกต่างให้ทำการสร้าง crontab ใหม่ และเก็บค่าใหม่ลงใน profile(8).conf

read.netpie.profile.php - อ่านค่า profile จาก netpie และสร้าง cron job เพื่อสั่งให้อุปกรณ์ทำงานตามเวลาที่กำหนด บน raspberry pi ตั้งได้รูปแบบเดียว กำหนดเวลาได้ 3 ช่วง

read.netpie.profile8.php - อ่านค่า profile8 จาก netpie และสร้าง cron job เพื่อสั่งให้อุปกรณ์ทำงานตามเวลาที่กำหนด บน raspberry pi ตั้งได้ 8 รูปแบบ กำหนดเวลาได้ ช่วงเดียว สามารถเลือกเป็น disable, timer, off, on และกำหนดทำซ้ำหรือทำครั้งเดียวในวันที่กำหนดได้
 
thingsontimer.c - เปิดให้อุปกรณ์ทำงาน ตามระยะเวลาที่กำหนด เมื่อครบเวลาก็จะสั่งให้อุปกรณ์หยุดทำงาน โดยถ้ากำหนดตัวเลข น้อยกว่า 60 จะหมายถึงหน่วยเป็นนาที นอกเหนือจากเงื่อนไขนี้จะกำหนดค่าเป็นหน่วย มิลลิวินาที และจะทำการปรับปรุงค่า status หรือสถานะด้วย 

thingsonoff.c - เปิด/ปิด อุปกรณ์ ด้วยการอ่านค่า control จาก netpie จากนั้นทำการเปิดถ้าค่า control = “ON” หรือ “1” ทำการเปิดอุปกรณ์ถ้าค่าที่ได้เป็นค่าอื่น  

thingson.c - เปิด อุปกรณ์

thingsoff.c - ปิด อุปกรณ์

status-update.c - ฟังก์ชั่น ในการกำหนดค่าสถานะของตัวแปร status

httpful.phar - rest api for PHP
 
getprofile.sh - script ที่ถูกเรียกจาก supervisor เพื่อเรียกให้อ่านค่า profile จาก netpie ทำงานวนรอบตลอดทุก 5 วินาที  

onoff_relay.sh - script ที่อ่านค่าสถานะ (status) ถ้า status = "ON" จะทำการสั่งให้ relay ทำงาน (switch on) ถ้าสถานะเป็น "OFF" จะสั่งให้ relay หยุดทำงาน (switch off)
 
**[example]**

getnetpie.c - ตัวอย่างการอ่านค่าตัวแปรจาก netpie ที่เขียนด้วย C

http-put.c - ตัวอย่างการส่งค่าตัวแปรไป netpie ที่เขียนด้วย C

read_config.php - ตัวอย่างการเขียนอ่านค่า configuration จากไฟล์ ที่เขียนด้วย PHP

read.netpie.data.php - การอ่านค่าจาก netpie ที่เขียนด้วย PHP
