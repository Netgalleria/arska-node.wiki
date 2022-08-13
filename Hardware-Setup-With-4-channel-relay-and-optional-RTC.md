# !!! This document will be updated to the ESP32 version !!!
See [the introduction video](https://youtu.be/MvDFJclwr6A) and its description for the latest ESP32 installation. This article can give you ideas on how to add optional external modules, sensors, and real-time clock.

# Hardware Configuration
Example 4+1  channel  (4 GPIO channels and an optional Shelly 3EM connected relay) configuration runs on ESP8266 based relay board and a real-time clock (optional). With this configuration, you can control for example 12 VDC-controlled AC relays by switching power on and off. Or you can select between pre-programmed temperature levels of a heat pump or a floor heating system by simulating a manual away/home switch. [More about the board at Aliexpress](https://www.aliexpress.com/item/1005003516399175.html)

![esp8266-12f-wired.png](https://github.com/Netgalleria/arska-node/blob/main/docs/img/esp8266-12f-wired.png)
1. IO pins for console/ initial firmware upload
1. IO pins for connecting the real-time clock
1. IO pins for relays. 4 relays are connected with jumpers.
1.  Real Time Clock DS3231 (hot glued to the board)
1. 12 VDC from the power supply, a female jack DC 5.5*2.1mm 
1. 12 VDC and Ground (GND) terminal blocks 
1. 12 VDC and GND input. The input supports 7 - 30 VDC, so you can use 24 VDC instead of 12 VDC.
1. Sample wiring (channel 1) for 12VDC controlled external relay. COM <-> 12 VDC (terminal block), NO1 <-> External relay +, GND (terminal block) <-> External relay
1. Sample wiring (channel 4)  for potential-free (Normally Connected NC) control of floor heating, heat pumps, etc. Red wire <-> COM, white wire <--> NC4. By default, the connection is closed, and when the channel is up, the connection is opened. If you want to have the opposite logic, connect the white wire to NO4 instead of NC4.

## Wiring the board and modules
### Soldering pin header
Solder all pin headers (included). Check that all pins are well connected and there are no shortcuts because of excess tin. You can use a multimeter to check the wiring.

### Connecting relays
Connect relays to default IO pins with the jumper connectors included (yellow in the picture). GPIO numbers must match first 4 numbers in platformio.ini build flags: -DCH_GPIOS='"16,14,12,13,255"' .

| Arska channel | Relay connector |Board IO (GPIO)|
| ------------- |---|------------- |
| 1 |RY1 | IO16 (16)| 
| 2 |RY2 | IO14 (14)| 
| 3 |RY3 | IO12 (12)| 
| 4 |RY4 | IO13 (13)| 

### Real-Time Clock installation (optional)
ESP86266 does not have an in-build real-time clock and it syncs the internal clock from internet time servers (NTP) after a restart. If there is no internet connection at all or you want the system to recover from power failure before your internet connection is up again, installation of optional RTC is recommended (A battery backup of the ESP8266 controller is a secondary option). [DS3231 Mini real-time clock module ](https://www.aliexpress.com/item/1005003495387519.html) is used in the example configuration.

Wire RTC module pins to IO pins, 3.3 V power, and GND of the board. IO numbers should match GPIO numbers in platformio.ini build flags:-DI2CSDA_GPIO=5 -DI2CSCL_GPIO=4

| Board IO (gpio)     | DS3231RTC  |
| ------------- |------------- |
| IO4 (4)| SDA|
| IO5 (5)| SCL|
| 3.3V| +VCC|
| GND| -GND|

You can fix the RTC module and wires to the board with a hot glue gun. If you do not like soldering that much, you should consider [wire wrapping](https://www.youtube.com/watch?v=L-463vchW0o) wires on the boards.


### Connect firmware upload port
This board does not have a USB port, so you need to have a USB to TTL Serial connector with, for example [this on Aliexpress](https://www.aliexpress.com/item/32943414281.html) should work. Connect IO0 of the board to GND when uploading a new firmware version or file system image and keep disconnected normally (when using for serial monitor).

| Board IO (gpio)     | CP2102 UART-TTL/ upload connect  |
| ------------- |------------- |
| GND| CP2102 GND|
| GND| connect to IO0 when uploading|
| IO0 (0)| connect to GND when uploading|
| RXD (13)| CP2102 TX0|
| TXD (12)| CP2102 RX|
| 5V|  CP2102 VCC|



## Components and Tools used in this sample
### Components
* ESP8266 12F board with integrated relays, headers and jumpers included
* 12 VDC (or 24 VDC) power supply, supplying power to an ESP8266 module and pulling external relays
* Female jack DC 5.5*2.1mm for connecting a 12 VDC power supply with a male jack [AliExpress](https://www.aliexpress.com/item/4000353876165.html)
* Optional: DS3231 RTC, wires for connecting RTC to the ping header 

### 12 V wiring:
- 12V/24V power supply, supplying power to an ESP8266 module and pulling external relays
- Electric wires for 12V connection (two-color, e.g. red and black)
- Terminal blocks for +12 VDC and GND

### Enclosure for the microcontroller
You can use for example [an electrical connection box](https://www.biltema.fi/en-fi/construction/electrical-installations/electrical-connection-boxes/) (metal would block wifi signals) for the controller and mount first the microcontroller board with spacer screws to a thin plywood or plastic board, which is fixed with screws to the box.
 
Make holes and prepare strain relief (strain relief connector, clamps, cable tie, knots...) for the wires, so that pulling accidentally a wire does not harm the connections. Make sure that there is ventilation/airflow through the box so that the controller (with wifi) does not run too hot, which could shorten its life expectancy.

### Tools
* Soldering iron and soldering tin for pin headers
* UART - TTL converter for initial firmware and file system upload
* Cutters, crimping tools
* Screwdriver(s)

Optional tools:
* Multimeter for checking wiring and connections
* Hot glue gun for fixing RTC to the board
* Wire wrapping tool and wire

## Build and Upload Software
[Instructions](https://github.com/Netgalleria/arska-node/wiki/Getting-started-with-Arska-Node-Software-Installation)



