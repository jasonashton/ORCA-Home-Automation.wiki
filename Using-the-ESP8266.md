To work with the ESP8266-01, here are the steps I had to take:  
1. Build a 3.3v voltage regulating circuit with an LM317. I'm using a 12v, 1250mA power supply into this  
2. Properly heatsink the LM317, because otherwise it WILL OVERHEAT. I am currently using two alligator clips and a 12v fan for testing  
3. Open putty at 9600 Serial. Enter command and then ctrl-j. Another option is to use the arduino serial monitor, make sure to put on Both NL & CR (new line and carriage return)  
4. We're going to put lua on this board to make it easier. Download the [firmware](https://github.com/nodemcu/nodemcu-firmware) and the [flasher](https://github.com/themadinventor/esptool).  
5. Connect the ESP, and ground GPIO0 to enter flash mode. Then, enter run this command: `python esptool.py --port /dev/ttyUSB0 write_flash 0x000000 location-of/nodemcu_512k_xxx.bin` Note: you have to change the port and the location of the .bin file to what's on your system  
6. To work with lua, you enter commands line by line. Here are some [examples](https://github.com/nodemcu/nodemcu-firmware/blob/master/README.md), and the [API](https://github.com/nodemcu/nodemcu-firmware/wiki/nodemcu_api_en)  
7. You can use luatool to upload code. Here is an example `python luatool-master/luatool/luatool.py --port /dev/ttyUSB0 --src telnet.lua --dest telnet.lua`  
8. Use screen to connect to serial `screen /dev/ttyUSB0 9600` then to quit `ctrl-a` then `\`  
Some notes:  
* HIGH is 3.3v, LOW is .25v  
* main.py [-r ROOM] [-d DEV] [-s STATUS]
