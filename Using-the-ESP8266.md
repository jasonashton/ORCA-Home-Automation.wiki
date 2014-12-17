To work with the ESP8266-01, here are the steps I had to take
1. Build a 3.3v voltage regulating circuit with an LM317. I'm using a 12v, 1250mA power supply into this
2. Properly heatsink the LM317, because otherwise it WILL OVERHEAT. I am currently using two alligator clips and a 12v fan for testing
3. Open putty at 9600 Serial. Enter command and then ctrl-j