# Hardware Configuration
Example 2+1 channel configuration with ESP8266  based 2 channel relay module and temperature sensor. With this configuration you can control for example 12VDC (or 24VDC) controlled AC relays or a water-based underfloor heating system (select between pre-programmed temperature levels). A waterproof temperature sensor can be attached to a hot water pipeline or a water boiler, to sensor water temperature.

## Required modules/parts:
### ESP8266 microcontroller 
- ESP8266 (ESP-12F) Relay Module [Aliexpress](https://www.aliexpress.com/item/1005001908708140.html)
- USB to TTL converter for initial setup (this board does not have an USB connector), [e.g.](https://www.aliexpress.com/item/32529737466.html?), 
- female-female Dupont Dupont jumper lines for TTL connector, 4 pcs, [e.g.](https://www.aliexpress.com/item/1005003007413890.html)
- Optional DS3231 real time clock (RTC). Without RTC clock sync from internet or manual clock sync is needed after restart (including power breaks).
## DS18B20 temperature sensor 
Currently, one sensor is supported per one Arska Node device. The sensor is optional but needed if you want to have multiple target temperature levels depending on conditions. For example, a water heater temperature target could be 90 °C, when there is extra solar power, 60 °C when cheap electricity is available and 45 °C otherwise. The sensor must be in contact with the boiler, hot water pipeline, or another object you are measuring. [Read more](https://github.com/Netgalleria/arska-node/wiki/Adding-DS18B20-temperature-sensor)

### Temperature sensor DS18B20
- DS18B20 waterproof temperature sensor, [Aliexpress](https://www.aliexpress.com/item/4000550061662.html)
- ≅ 5kΩ resistor for 1-wire pull-up resistor, between data and voltage connector
- Electric cables (3 wire) for connecting the sensor

### 12V wiring:
- 12V power supply, supplying power to ESP8266 module and pulling external relays
- Electric wires for 12V connection (two color, e.g. red and black recommended)
- female and male connecters for 12V, optional [Aliexpress](https://www.aliexpress.com/item/4000085878441.html)
- Screw terminal blocks, optional [Aliexpress](https://www.aliexpress.com/item/32939185688.html)





- 
 
 Tools:
 - Soldering iron, soldering tin
 - Tin suction gun (optional) for desoldering

