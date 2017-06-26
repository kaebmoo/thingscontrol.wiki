Welcome to the thingscontrol wiki!

# thingscontrol
**Things Control** - control anything as you want. 
ควบคุมสิ่งที่คุณต้องการ 
 
จากตัวอย่าง netpie.io rest api https://github.com/netpieio/microgear-restapi
 
ใน source code นี้จะประกอบไปด้วย code ที่เขียนขึ้นด้วย C, PHP โดยการใช้ rest api PUT GET topic จากบริการของ netpie โดยจะมีการใช้ library ดังต่อไปนี้ได้แก่ cURL (https://github.com/curl/curl) สำหรับการเรียกใช้ rest api ในภาษา C, json-c (https://github.com/json-c/json-c) สำหรับการแกะค่าที่ได้จาก netpie ซึ่ง netpie จะส่งค่ากลับมาเป็น json array, libconfig (http://www.hyperrealm.com/libconfig/)  สำหรับอ่านค่าจาก file ซึ่งค่าเหล่านี้ได้แก่ ค่าที่ได้จากการสมัครใช้ netpie ได้แก่ application id, key, secret และค่าอื่นที่เรากำหนดขึ้นใช้งาน, wiringPi (http://wiringpi.com/) สำหรับการควบคุม GPIO ของ raspberry pi โดย code ทั้งหมดนี้ ทดสอบการใช้งานบน  raspberry pi 3.
 
**ตัวแปรที่ใช้งานจะมีอยู่ดังนี้**
 
* Profile - สำหรับการตั้งค่าให้อุปกรณ์ทำงาน ในที่นี้จะเป็น profile ที่กำหนดสำหรับการควบคุมการปิดเปิดน้ำ โดยสามารถกำหนดวันทำงานแต่ละวันได้ เช่น จันทร์, อังคาร และกำหนดเวลาเปิดได้ สามเวลา รวมถึงระยะเวลาที่จะให้เปิด (กำหนดได้ค่าเดียว) รูปแบบของ profile เป็นดังนี้ 0123456TTTHHMMHHMMHHMM01 
ค่า 0123456 คือ วันในสัปดาห์ เริ่มจาก อาทิตย์ … ถึง เสาร์ ถ้าค่าเป็น F หมายถึงไม่ให้ทำงานในวันนั้น ค่า 0 คือวันอาทิตย์ ค่า 6 คือวันเสาร์ 
TTT คือการกำหนดให้ ว่าจะให้เปิดทำงาน ตามเวลาที่กำหนดหรือไม่ กำหนดได้ สามครั้งใน 1 วัน เรียงลำดับกันไป ค่า T หมายถึง Enable หรือให้ทำงาน ค่า F หมายถึง Disable หรือไม่ทำงาน
01 หมายถึงระยะเวลาที่จะให้ทำงาน หน่วยเป็น นาที 

* Profile8 - สำหรับการตั้งค่าเวลาได้ 8 เวลา FF2345FT090901 โดย 7 ตัวแรกเป็นวันอาทิตย์-เสาร์ ตัวที่แปดคือ T,F,0,1 T=Timer, F=Disable, 0=Off, 1=On / 0909 คือ ชั่วโมง นาที ที่ให้ทำงาน / 01 สองตัวสุดท้ายเป็น เวลาของ Timer

* Status - สถานะการทำงานของอุปกรณ์

* Control - ควบคุมการทำงานของอุปกรณ์ โดยตรง สั่งให้ทำงาน กำหนดค่าเป็น “ON” หรือ “1”    สั่งให้หยุดทำงาน กำหนดค่าเป็น “OFF” “0”
 
 
**[thingscontrol]**

thingscontrol.conf - ไฟล์เก็บค่าที่จำเป็นต่อการใช้งานของโปรแกรม (uri, app id, topic, key, secret . . .)

profile.conf, profile8.conf - เก็บค่าการตั้งสถานะ เพื่อเปรียบเทียบว่าแตกต่างจากค่าที่ได้รับมาจาก netpie หรือไม่ ถ้าแตกต่างให้ทำการสร้าง crontab ใหม่ และเก็บค่าใหม่ลงใน profile(8).conf

read.netpie.profile.php - อ่านค่า profile จาก netpie และสร้าง cron job เพื่อสั่งให้อุปกรณ์ทำงานตามเวลาที่กำหนด บน raspberry pi

read.netpie.profile8.php - อ่านค่า profile8 จาก netpie และสร้าง cron job เพื่อสั่งให้อุปกรณ์ทำงานตามเวลาที่กำหนด บน raspberry pi
 
thingsontimer.c - เปิดให้อุปกรณ์ทำงาน ตามระยะเวลาที่กำหนด เมื่อครบเวลาก็จะสั่งให้อุปกรณ์หยุดทำงาน โดยถ้ากำหนดตัวเลข น้อยกว่า 60 จะหมายถึงหน่วยเป็นนาที นอกเหนือจากเงื่อนไขนี้จะกำหนดค่าเป็นหน่วย มิลลิวินาที และจะทำการปรับปรุงค่า status หรือสถานะด้วย 

thingsonoff.c - เปิด/ปิด อุปกรณ์ ด้วยการอ่านค่า control จาก netpie จากนั้นทำการเปิดถ้าค่า control = “ON” หรือ “1” ทำการเปิดอุปกรณ์ถ้าค่าที่ได้เป็นค่าอื่น  

thingson.c - เปิด อุปกรณ์

thingsoff.c - ปิด อุปกรณ์

status-update.c - ฟังก์ชั่น ในการกำหนดค่าสถานะของตัวแปร status

httpful.phar - rest api for PHP
 
getprofile.sh - script ที่ถูกเรียกจาก supervisor เพื่อเรียกให้อ่านค่า profile จาก netpie ทำงานวนรอบตลอดทุก 5 วินาที  

 
**[example]**

getnetpie.c - ตัวอย่างการอ่านค่าตัวแปรจาก netpie ที่เขียนด้วย C

http-put.c - ตัวอย่างการส่งค่าตัวแปรไป netpie ที่เขียนด้วย C

read_config.php - ตัวอย่างการเขียนอ่านค่า configuration จากไฟล์ ที่เขียนด้วย PHP

read.netpie.data.php - การอ่านค่าจาก netpie ที่เขียนด้วย PHP
