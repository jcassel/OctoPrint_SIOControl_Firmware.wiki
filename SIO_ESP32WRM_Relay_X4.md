### [SIO_ESP32WRM_Relay_X4](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/tree/main/SIO_ESP32WRM_Relay_X4)
This version is built around the ESP32 WROOM 32E chip. It currently only supports Serial configuration but will get an update to allow for Wifi configuration soon. The only real difference between this one and the X2 is the number of relays and the number of IO setup for general use. 

UART cable connection to this board is fairly simple because there is a header that makes it accessible. The pinout order is marked on the bottom of the board which is useful until you have your board in a case where it's not easy or convenient to look at the bottom of the board. The header row is the single one at the center line of the ESP32. 

You can make the connection as shown here.![ESP32WMR Relay x4 UART Connection with +5v](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/blob/4d9b8e7a6e7671c0d66397c286b4de1783884dc2/Media/ESP32WMR_Relay_x4_UART_Connection1.png)

**You should not use an external power source with the UART power(+5v)connected.** There are 2 ways to apply external power to this board. AC line power(90-220) and DC power (7-30V). This is a good option if you have a very low powered PC or SBC as the master for the board. It is however also very possible to run the board and power the relays(Switching) over the USB/Serial UART connection. 

You should not use the UART Cable power to supply power to any sensors or devices. It could damage your PC or SBC. I have had good success using the UART Power to run both dry contact inputs and to drive onboard relays.

The general recommendation when using an external power source, is to just leave the red(5v+) line disconnected. 




