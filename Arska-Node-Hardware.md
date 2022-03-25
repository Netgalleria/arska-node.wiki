# Hardware Configuration
Example 2+1 channel configuration with ESP8266  based 2 channel relay module and temperature sensor. With this configuration you can control for example 12VDC (or 24VDC) controlled AC relays or a water-based underfloor heating system (select between pre-programmed temperature levels). A waterproof temperature sensor can be attached to a hot water pipeline or a water boiler, to sensor water temperature.

## ESP8266 microcontroller 
- ESP8266 (ESP-12F) Relay Module [Aliexpress](https://www.aliexpress.com/item/1005001908708140.html)
- USB to TTL converter for initial setup (this board does not have an USB connector), [e.g.](https://www.aliexpress.com/item/32529737466.html?), 
- female-female Dupont Dupont jumper lines for TTL connector, 4 pcs, [e.g.](https://www.aliexpress.com/item/1005003007413890.html)
- Optional DS3231 real time clock (RTC). Without RTC clock sync from internet or manual clock sync is needed after restart (including power breaks).

Arska Node runs on the ESP8266 microcontroller. The ESP8266 is a low-cost Wi-Fi microchip, with built-in TCP/IP networking software, and microcontroller capability, produced by Espressif Systems.


### ESP8266 D1 Mini
This board we are using in software testing.
* Tiny and affordable board to start testing with.
* Integrated USB port. Only a cable, no converters, is needed for firmware upload.
* No integrated relay switches. Shelly 3EM - if used - has one relay port, so this board can be used in simple installations.

* [Partco](https://www.partco.fi/fi/kehityskortit/esp/23256-wemos-d1mini310.html), [Aliexpress, one example](https://www.aliexpress.com/item/32649549788.html)

### ESP8266 board with 2 integrated relays
This board we are using in the first Arska Node installation.
* Input voltage 7-80 VDC, so, if the mains current is controlled with 12VDC or 24 VDC relays, the same power adapter can be used to power the microcontroller and the relays.
* No integrated USB port. For initial firmware upload a UART - TTL converter (and wires) are needed.

* [Aliexpress](https://www.aliexpress.com/item/1005001908708140.html)

## DS18B20 temperature sensor 
 [Read more](https://github.com/Netgalleria/arska-node/wiki/Adding-DS18B20-temperature-sensor)

### Temperature sensor DS18B20
- DS18B20 waterproof temperature sensor, [Aliexpress](https://www.aliexpress.com/item/4000550061662.html)
- ≅ 5kΩ resistor for 1-wire pull-up resistor, between data and voltage connector
- Electric cables (3 wire) for connecting the sensor

## DS3231 real time clock (RTC), optional
ESP8266 microcontroller does not have an integrated real-time clock (RTC) and typically it gets accurate time from internet time servers (NTP) after startup. If your installation should run also without an internet connection, the microcontroller should have a battery-secured RTC module (DS3231).

### 12V wiring:
- 12V power supply, supplying power to ESP8266 module and pulling external relays
- Electric wires for 12V connection (two color, e.g. red and black recommended)
- female and male connecters for 12V, optional [Aliexpress](https://www.aliexpress.com/item/4000085878441.html)
- Screw terminal blocks, optional [Aliexpress](https://www.aliexpress.com/item/32939185688.html)





- 
 
 Tools:
 - Soldering iron, soldering tin
 - Tin suction gun (optional) for desoldering

