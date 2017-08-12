sudo apt-get install php5-curl

sudo apt-get install libcurl4-openssl-dev - cURL สำหรับ C

sudo apt-get install libconfig-dev - - ใช้สำหรับการอ่านค่า configuration file สำหรับ C

sudo apt-get install libtool autoconf automake - สำหรับการ compile json-c 

apt-get install supervisor (read --> https://www.digitalocean.com/community/tutorials/how-to-install-and-manage-supervisor-on-ubuntu-and-debian-vps) ใช้สำหรับการควบคุมให้ script ทำงาน 

install json-c : 

$ git clone https://github.com/json-c/json-c.git

$ cd json-c

$ sh autogen.sh

$ ./configure

$ make

$ sudo make install

$ make check

WiringPi - เพื่อควบคุมการทำงานของ GPIO 

Read --> http://wiringpi.com/download-and-install/ และ http://wiringpi.com/the-gpio-utility/

คำสั่ง gpio readall มีประโยชน์ในการดูตำแหน่งขา และหมายเลขต่าง ๆ ของ pin (GPIO, BCM, wPi) กรณีใช้กับ automation phat (มี relay ตัวเดียว) ขาของ Relay คือหมายเลข 16 กรณีที่เขียนในโปรแกรม, ถ้าสั่งด้วยคำสั่ง gpio คือขาที่ 27 !!!  ตำแหน่งของ pinout ดูได้จากที่นี่ https://pinout.xyz/pinout/automation_phat# 

RTC module : 
ใช้ PiRTC, chip PCF8523 https://pinout.xyz/pinout/pirtc# อ่านวิธีการติดตั้งที่นี่ https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-up-and-test-i2c ในไฟล์ /boot/config.txt ให้เพิ่ม บรรทัดเข้าไป ด้วยคำสั่ง dtoverlay=i2c-rtc,pcf8523 ที่เหลือทำตามคำแนะนำใน web adafruit  

Supervisor is a client/server system that allows its users to monitor and control a number of processes on UNIX-like operating systems. http://supervisord.org/ ใช้สำหรับ ควบคุม shell script ให้ทำงาน วนรอบ เนื่องจากถ้าสั่งการวนรอบใน shell script จะมีปัญหาเรื่อง zombie process ดังนั้นจึงให้ shell script exit 0 แล้วให้ supervisor เรียกทำงานใหม่ โดยหน่วงเวลาก่อน exit 0 นอกจากนี้เรายังสามารถ ควบคุมสั่งหยุด สั่งทำงาน ผ่าน supervisor ได้อีกด้วย 

more information : 

Using the cURL library on the Raspberry Pi

https://bitcontrol.ch/en/2016/02/04/iot-remote-power-switch-part-10/

https://github.com/json-c/json-c