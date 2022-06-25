# Arska Hardware Configuration

Arska runs on the ESP32 microcontroller (limited functionality with ESP8266 projected). The ESP32 is a low-cost Wi-Fi microchip, with built-in TCP/IP networking software, and microcontroller capability, produced by Espressif Systems.

### Using ESP32 development boards
You can use any ESP32 development board with sufficient memory to get acquainted with the software. Development boards have integrated USB ports which makes it easy to upload firmware and monitor the application during development via the serial console. Development boards do not have integrated relay switches, but it is possible to connect one or more relays to the GPIO header pins. 

### ESP32 boards with integrated relays
* Input voltage of the boards is typically 7-24 VDC or more. If the mains current is controlled with 12VDC or 24 VDC relays, the same power adapter can be used to power the microcontroller and the relays.
* Typically no integrated USB port - LilyGo has its own serial board connector. For initial firmware upload a UART - TTL converter (and wires) are needed. After the first upload, you can make subsequent updates with a web browser as Over The Air (OTA) Update.

Tested boards
* [LilyGo ESP32 Wrover-B 4 channel relay board, Aliexpress](https://www.aliexpress.com/item/1005003165061321.html) . The board can be connected with a separate USB serial downloader dongle. (the USB dongle is not compatible with the newest macOS versions, Linux works, Windows should work also). No soldering is required for basic installation.


## Supported optional modules
### Temperature sensor DS18B20
- DS18B20 waterproof temperature sensor, [Aliexpress](https://www.aliexpress.com/item/4000550061662.html)
- Connect ≅ 5kΩ resistor for 1-wire pull-up resistor, between data and voltage connector
- Electric cables (3 wires) for connecting the sensor

### DS3231 real time clock (RTC), optional
ESP8266 microcontroller does not have an integrated real-time clock (RTC) and normally it gets accurate time from internet time servers (NTP) after startup. If your installation should run also without an internet connection, the microcontroller should have a battery-secured RTC module (DS3231) installed.


