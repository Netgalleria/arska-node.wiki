# Hardware Configuration
Example 2+1 channel configuration with ESP8266  based 2 channel relay module and temperature sensor. With this configuration you can control for example 12VDC (or 24VDC) controlled AC relays or a water-based underfloor heating system (select between pre-programmed temperature levels). A waterproof temperature sensor can be attached to a hot water pipeline or a water boiler, to sensor water temperature.

## ESP8266 microcontroller 
- ESP8266 (ESP-12F) Relay Module [Aliexpress](https://www.aliexpress.com/item/1005001908708140.html)
- USB to TTL converter for initial setup (this board does not have an USB connector), [e.g.](https://www.aliexpress.com/item/32529737466.html?), 
- female-female Dupont Dupont jumper lines for TTL connector, 4 pcs, [e.g.](https://www.aliexpress.com/item/1005003007413890.html)
- Optional DS3231 real time clock (RTC). Without RTC clock sync from internet or manual clock sync is needed after restart (including power breaks).

Arska Node runs on the ESP8266 microcontroller. The ESP8266 is a low-cost Wi-Fi microchip, with built-in TCP/IP networking software, and microcontroller capability, produced by Espressif Systems.


### Using ESP8266 development boards
You can use any ESP8266 development board with sufficient memory (D1 Mini, NodeMCU, etc) to get acquainted with the software. Development boards have integrated USB ports which makes it is easy to upload firmware and monitor the application during development via the serial console. Development boards do not have integrated relay switches, but it is possible to connect one or more to the GPIO header pins. 🛶


### ESP8266 board with 2 or 4 integrated relays
We are using the 2 channel board in the first Arska Node installation and 4 channel board in [sample installation](https://github.com/Netgalleria/arska-node/wiki/Arska-Node-Hardware-Setup-With-4-channel-relay-and-optional-RTC).
* Input voltage of the boards is 7-30 VDC. If the mains current is controlled with 12VDC or 24 VDC relays, the same power adapter can be used to power the microcontroller and the relays.
* No integrated USB port. For initial firmware upload a UART - TTL converter (and wires) are needed. After first upload you can make subsequent updates with a web browser.

* [2 channel boatd, Aliexpress](https://www.aliexpress.com/item/1005001908708140.html)
* [4 channel boatd, Aliexpress](https://www.aliexpress.com/item/1005003516399175.html)


## Supported optional modules
### Temperature sensor DS18B20
- DS18B20 waterproof temperature sensor, [Aliexpress](https://www.aliexpress.com/item/4000550061662.html)
- ≅ 5kΩ resistor for 1-wire pull-up resistor, between data and voltage connector
- Electric cables (3 wires) for connecting the sensor

### DS3231 real time clock (RTC), optional
ESP8266 microcontroller does not have an integrated real-time clock (RTC) and typically it gets accurate time from internet time servers (NTP) after startup. If your installation should run also without an internet connection, the microcontroller should have a battery-secured RTC module (DS3231).


