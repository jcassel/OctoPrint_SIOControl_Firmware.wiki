### General
One part of the overall design and thinking that went into this project is to keep it simple where possible. This should enable more people to get use of it. Using the existing default Serial interface on the MCU (the one that is also used to program it) was essential to that idea. In many cases there is a connection there or maybe just a set of well defined posts. 

### SIO Serial Commands
All commands must end with a new line character (\n) If the command is recognized as a valid command the device will respond with an "OK" as an Ack. if it is not recognized, it will return an error in the format of: if command "AA" is sent to the device.A return code of: "ERROR: Unrecognized command[AA]\n" will be sent.

* `EIO` : Pause/End IO Status Auto reporting. This setting is not maintained through restarts of the device.
* `BIO `: Begin AutoReporting IO status (only needed if EIO has been called.)
* `VC `: Returns the version and compatibility messaging. This is used by the Octoprint_SIOPlugin to determine if it is a compatible device.
* `IC `: Returns the number of IO points being monitored.
* `debug `[0/1] : Turns on[1] or off[0] debug information output. Should not be used while connected to Octoprint SIOControl. This setting is not maintained through restarts of the device.
* `CIO [io pattern] `: Used to set the IO types for the configured IO points. [io pattern] is an string of integers as a single value. For example: 1,1,1,1,5,5,5,5,5,5,5,3,3,3 (this sets the first 4 io points to Input(Floating), the next 7 to Input_PullUp and the last 3 as Output) In most cases, there are 4 possible values that can be used for each type.
  - [1]=INPUT
  - [3]=OUTPUT
  - [5]=INPUT_PULLUP
  - [9]=INPUT_PULLDOWN
  - [18]=OUTPUT_OPEN_DRAIN
  - [-2]=OUTPUT_PWM  Use of PWM must be enabled in the firmware. ESP32 firmware v1.1.6+.
  - [-3]=INPUT_DHT  Use of DHT must be enabled in the firmware. ESP32 firmware v1.1.6+.
  - [-4]=INPUT_DS18B20  Use of DHT must be enabled in the firmware. ESP32 firmware v1.1.6+.
    
    Not all devices support all of the types listed. 1,2,5, and 9 are supported in most cases. Some IO points on a device may not support PullUp or 
    PullDown. This setting is not maintained through restarts of the device unless settings are stored using `SIO` command.
* `SIO` : Stores current IO point type settings to local storage. This causes current IO point types to be maintained through restarts of the device. The default IO configuration will be over ridden at startup by the new settings. Depending on how you flash your device, this maybe retained through flashing. 
* `IO [#] [0/1] `: Sets an IO point {#:position in IO pattern] to a logic level [0:low] [1:HIGH]. Example: "IO 9 1" will set the io point 9 to High
* `IOT `: Outputs the current IO Point types pattern as a single string of integers, each character # represents a configured IO point. Format for reply is "IT:#"  where the # is a point type integer value 1,2,5,9,18,-2. There will be a # for each available IO point. 
* `SI `[500-2147483647] : Sets the auto report interval. A range of .5 seconds to ~596.5 hours realistically you would want this setting to be more than 10,000(10 seconds) to ensure generally acceptable feedback on changes made to the IO. To some degree this is not an issue as the device will also report back when it detects a change in IO based on the `SE `setting. It is also expected that most will want a fast update and generally set it to 1000 (1sec). Which is reasonable. 
* `SE `: Enables or disables event triggering of IO Reports. (on by default). When enabled, a change in IO Status(up or down) will cause a report output to be sent to the host. When disabled, reports are only given on interval. This setting is not maintained through restarts of the device.
* `restart` `reboot` `reset` Forces a restart of the device. 
* `GS `: Will force an IO status report.

_Note that if a command starting with an "N" or "M115" is sent the firmware should issue a disconnect command to the host. This is meant to help when your octoprint setup tries to connect to the SIO Device thinking it is the printer._


### Extended Command set for Wifi support

Note that you must uncomment "//#define ENABLE_WIFI_SUPPORT" to enable the wifi support. Additionally, you must upload the webpages in the data folder or its pretty much useless and will likely cause some level of noise in the serial line due to it sending out related debug messages until you set it up properly. 

Wifi is in the firmware for both the ESP8266 and ESP32WMR_relay_X2 versions. This is enabled through a #define. Once enabled initial setup is through Serial. Or by connecting to it in AP mode. For serial setup, these are the related commands. 

* `WF` [command data]: General format for Wifi Related commands. 
* `WF netstat`: returns network information. IP,SubNet, and Gateway 
* `WF set [name] [value]` use to set specific named settings related to Wifi. 
- * `WF set wifimode [value]` sets the mode of the wifi system. Possible values are "STA" or "AP". STA is what is needed when connecting to a wifi router. AP is the default and will force the MCU to create a connection point you can connect directly to. 
- * `WF set ssid [value]` sets the ssid to connect to. This is the name of your wifi routers access point.
- * `WF set password [value]` sets the password needed for connecting to the ssid 
- * `WF set hostname [value]` sets the name of the device on the network
- * `WF set attempts [value]` sets the number(an integer value, 10 is a good setting) of times to attempt to connect to the wifi router. 
- * `WF set attempt delay [value]` sets the time in-between connection attempts (In Milliseconds).
- * `WF set apPassword [value]` sets the password for the user that connects to the device web interface. User name is admin by default. Also the password for the AP connection if set as AP. 

### SIO Serial Responses
* `OK` ACK response for any recognized command. This is sent when I command is recognized as a known command.
* `DG` Prefix for debug messages. Generally ignored by the SIO Control plugin.
* `IO` Prefix for digital IO states. 
* `CP` Prefix for the compatibility string. This much match what the SIO Control PlugIn it expecting or it will log the error and disconnect. Is part of the VC command response.
* `VI` Prefix for SIO firmware name and version report. Is part of the VC command response.
* `IC` Prefix for io pint count 
* `RR` Indicates that the micro contoller is ready to take commands. This is sent at start up and again at an interval 3x the SI report interval.
* `IT` Prefix for IO Type string report. Response to IOT Command.
* `FS` Prefix for Microcontroller flash configuration. Not all firmware supports this response. Is part of the VC command response.
* `XT` This is used for extended response and should be followed by a well known extended response code.

### SIO Sub PlugIn Command/Response [XT]
When developing a subplugin that requires special responses from the microcontroller. You should prefix all responses with "XT ". As a convention the next 3 characters will be reserved for unique sequences related to specific output. If you require the use and designation of a repons sequence, please make a request in the [Discussions space here in Github](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/discussions). Or make note of it in your Firmware Pull Request. 

Note that as of this writing, the below list of Unique sequences are reserved for works in progress.
- DHT
- DS18B20
- PWM
- I2C 

Avoid already acquired response codes to ensure forward response compatibility. 

### Example use case: 
Support for DHT sensors that output temperature and Humidity values.

The output response is: `XT DHT n x ttt.tt hh.hh` 

Where `n` is the sensor number, `x` is the io number(could be multiple characters), `t` are values for temperature and, `h` are values for humidity. 

An output like: `XT DHT 0 4 29.10 42.90`
Is showing a report for a dht sensor configured as the first of 4 posible. [0] using io [4] with a temperature value of [28.10]C and a Humidity value of [42.90]% 

### Example use case:
Support for DS18B20 sensors that output a temperature in Celsius 

The output response is: `XT DS18B20 n x ttt.tt`

Where `n` is the sensor number, `x` is the one wire io number (could be multiple characters), `t` are values for temperature. 

An output like: `XT DS18B20 0 6 28.50` 
This shows a report for a configured DS18B20 oneWire sensor on IO [6], sensor [0] and a temperature value of 28.5 Deg Celsius.   

