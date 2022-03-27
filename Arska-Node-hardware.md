Arska Node runs on the ESP8266 microcontroller. The ESP8266 is a low-cost WiFi microchip, with built-in TCP/IP networking software, and microcontroller capability, produced by Espressif Systems.  .Optional components supported by Arska Node are the DS18B20 temperature sensor and DS3231 real-time clock  (RTC).

For initial

Arska Node support [selected energy meters and inverters](https://github.com/Netgalleria/arska-node/wiki/Energy-Meter-and-Inverter-configuration---Shelly-3EM,-SMA-Modbus,-Fronius-Solar-API).


## ESP8266
There are many ESP8266 board variables available. You can start to test the software with a basic ESP8266 development board, for example, ESP8266 NodeMCU or ESP8266 D1 Mini. Development boards typically have integrated USB ports so you need just a USB cable to upload firmware to your board. These boards do not have integrated relays, but it is possible to connect external relay modules to the GPIO pins of the board. Supported Shelly 3EM energy meter has one relay port, so if you need only one channel and use a Shelly 3EM meter, you do not need additional relay modules on the ESP8266 board. 


For a production environment with several channels, an ESP8266 board with integrated relays is recommended. Our first Arska Node is running on a 2-channel board [Aliexpress](https://www.aliexpress.com/item/1005001908708140.html) and example configuration runs on a similar 4-channel board. Because these relay boards do not a USB port, you need to use a USB to TTL Serial cable connector when uploading the first version of firmware or file system images to the board. Later updates can be done with a web browser connection. Mentioned boards with integrated relays accept 7-30 VDC power input and you can use the same power source (12 VDC or 24 VDC) for controlling connected mains current relays, [12 VDC relay at Mittarit.com](https://www.mittarit.com/sivut/tuote/valirele-ff-12v-ac-dc/)

### ESP8266 board with 2 integrated relays
This board we are using in the first Arska Node installation.
* Input voltage 7-80 VDC, so, if the mains current is controlled with 12VDC or 24 VDC relays, the same power adapter can be used to power the microcontroller and the relays.
* No integrated USB port. For initial firmware upload a UART - TTL converter (and wires) are needed.

* [Aliexpress](https://www.aliexpress.com/item/1005001908708140.html)

## Optional components

### DS18B20 temperature sensor

Currently, one DS18B20 temperature sensor is supported per one Arska Node device. The sensor is optional but needed if you want to have multiple target temperature levels depending on conditions. For example, a water heater temperature target could be 90°C, when there is extra solar power, 60 °C when cheap electricity is available and 45°C otherwise. The sensor must be in contact with the boiler, hot water pipeline, or another object you are measuring.

* ONEWIRE_DATA_GPIO (13) - yellow
* ESP ONEWIRE_VOLTAGE_GPIO (14) - red
* ESP GND - black.

4.7k ohm pull-up resistor is connected between data and voltage gpios.


Sensors should be bound to the warmest part of the pipeline (outside) so that it gets as hot as possible (may silicon paste and insulation outside could help). Anyway, keep in mind that sensor values will be lower than real water temperature. See mounting example https://www.openheating.org/doc/faschingbauer/thermometers.html

Getting DS18B20:
* [Aliexpress, many sellers](https://www.aliexpress.com/item/32827810300.html)
* [Partco](https://www.partco.fi/fi/search?search_query=DS18B20)


