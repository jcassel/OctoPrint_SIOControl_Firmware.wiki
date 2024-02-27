### [SIO_ESP12F_Relay_X2](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/tree/main/SIO_ESP12F_Relay_X2)
This version is built around a board that is based on the ESP12F(esp8266). It has is also currently the only version of the firmware that supports Wifi setup. 

### [SIO_ESP32WRM_Relay_X2](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/tree/main/SIO_ESP32WRM_Relay_X2)
This version is built around the ESP32 WROOM 32E chip. It currently only supports Serial configuration but will get an update to allow for Wifi configuration soon. This firmware is what it used in the kits that are available on Tindie and Etsy. If you are trying to recreate that kit yourself, this is the firmware you should start with. 

### [SIO_ESP32WRM_Relay_X4](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/tree/main/SIO_ESP32WRM_Relay_X4)
This version is built around the ESP32 WROOM 32E chip. It currently only supports Serial configuration but will get an update to allow for Wifi configuration soon. The only real difference between this one and the X2 is the number of relays and the number of IO setup for general use. 

### Libraries and versions used
* Using library 	ArduinoJson at version 6.19.0 
* Using library 	SPIFFS at version 1.0 
* Using library 	FS at version 1.0 
* Using library 	Bounce2 at version 2.56 
* Using library 	WiFi at version 1.0 
* Using library 	WebServer at version 1.0 
* Using library 	NTPClient at version 3.2.0 
* Using library 	Time at version 1.6.1 
* Using library         [ESP32_FastPWM 1.1.0](https://github.com/khoih-prog/ESP32_FastPWM?tab=readme-ov-file)


## Prerequisites for compiling the ESP32 versions.

1. [`Arduino IDE 1.8.19+` for Arduino](https://github.com/arduino/Arduino). [![GitHub release](https://img.shields.io/github/release/arduino/Arduino.svg)](https://github.com/arduino/Arduino/releases/latest)
2. [`ESP32 Core 2.0.6+`](https://github.com/espressif/arduino-esp32) for ESP32-based boards. [![Latest release](https://img.shields.io/github/release/espressif/arduino-esp32.svg)](https://github.com/espressif/arduino-esp32/releases/latest/).


