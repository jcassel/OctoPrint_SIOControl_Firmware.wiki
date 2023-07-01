### SIO_ESP32WRM_Relay_X2

This version is built around the ESP32 WROOM 32E chip. It currently only supports Serial configuration but will get an update to allow for Wifi configuration soon. This firmware is what it used in the kits that are available on Tindie and Etsy. If you are trying to recreate that kit yourself, this is the firmware you should start with. 

UART cable connection to this board is fairly simple because there is a header that makes it accessible. The pinout order is marked on the bottom of the board which is useful until you have your board in a case where it's not easy or convenient to look at the bottom of the board. The header row is the single one at the center line of the ESP32. 

You can make the connection as shown here.![ESP32WMR Relay x4 UART Connection with +5v](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/blob/4d9b8e7a6e7671c0d66397c286b4de1783884dc2/Media/ESP32WMR_Relay_x4_UART_Connection1.png)

**You should not use an external power source with the UART power(+5v)connected.** This board can be powered by DC power (5-60V) on listed terminals.
The general recommendation when using an external power source, is to just leave the UART red(5v+) line disconnected. When you power the board this way, there is also a +5V out terminal. Using an external source to power this board is a good option if you have a very low powered PC or SBC as the master for the board or if you also need to power sensors. It is however also very possible to run the board and power the relays(Switching) over the USB/Serial UART connection. It is not recommended to use the 5v terminal to power other sensors unless you are using an external power source and you have left the UART +5v disconnected.  

I have had good success using the UART Power to run both dry contact inputs and to drive onboard relays.


