This version is built around a board that is based on the ESP12F(esp8266). It has is also currently the only version of the firmware that supports Wifi setup. 


UART cable connection to this board is fairly simple because there is a header that makes it accessible. The pinout order is marked on the top of the board which is useful and convenient. The header row is the single row of headers at the top side right of the ESP8266 and near the edge of the board.

You can make the connection as shown here.
![ESP32WMR Relay x4 UART Connection with +5v](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/blob/940d376b24366043f831d2ae9e45861d379f3301/Media/ESP12FWMR_Relay_x2_UART_Connection1.png)

**You should not use an external power source with the UART power(+5v)connected.** This board can be powered by DC power (7-80V) on listed terminals.
The general recommendation when using an external power source, is to just leave the UART red(5v+) line disconnected. When you power the board this way, there is also a +5V out terminal. Using an external source to power this board is a good option if you have a very low powered PC or SBC as the master for the board or if you also need to power sensors. It is however also very possible to run the board and power the relays(Switching) over the USB/Serial UART connection. It is not recommended to use the 5v terminal to power other sensors unless you are using an external power source and you have left the UART +5v disconnected.  

I have had good success using the UART Power to run both dry contact inputs and to drive onboard relays.

### Board IO assignments 
if you don't make any changes to the config, this you have 2 on board relays, 2 built in LEDs. One LED(red) is on the ESP Chip. It is also the one that is piped up to the lid in the encloser design and is both IO0 for setup and native IO0  the other is IO3(blue) and this one is just on the main board. This IO (native IO16) point is also available via the header (p3). 

* IO0 = Native IO 3; Built in LED (Red on the Esp8266 carrier) 
* IO1 = Native IO 5; Relay 1 (Associated to D1 LED on the board near the DC Voltage Input Terminals)
* IO2 = Native IO 4; Relay 2 (Associated to D4 LED on the board near the DC Voltage Input Terminals)
* IO3 = Native IO 16; Blue LED (D 7 also located near the DC Voltage input Terminals) 
* IO4 = Native IO 14; By default configured as an Input is available on header (p3)
* IO5 = Native IO 12; By default configured as an Input is available on header (p3) 
* IO6 = Native IO 13; By default configured as an Input is available on header (p3) 

Native IO0 is available in 2 places on header P4, (this io point should be used with caution as if it is brought low on power up, it will put the chip into programming mode. This IO point is not part of the configurable IO set. 

Native IO 2 and 15 are available on header p4 but are not part of the configurable IO set in the Firmware samples.This could be used if more IO is needed. 

ADC0 is also not configured but is available on the P3 header 
