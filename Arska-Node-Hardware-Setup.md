# Hardware Configuration
Example 4+1 channel configuration with ESP8266  based 2 channel relay module and temperature sensor. With this configuration you can control for example 12VDC (or 24VDC) controlled AC relays or a water-based underfloor heating system (select between pre-programmed temperature levels). A waterproof temperature sensor can be attached to a hot water pipeline or a water boiler, to sensor water temperature.
![esp8266-12f-wired.png](https://github.com/Netgalleria/arska-node/blob/main/docs/img/esp8266-12f-wired.png)
1. IO pins for console/ initial firmware upload
1. IO pins for connecting the real-time clock
1. IO pins for relays. 4 relays are connected with jumpers.
1  Real Time Clock DS3231 (hot glued to the board)
1. 12 VDC from the power supply 
1. 12 VDC and Ground (GND) terminal blocks 
1. 12 VDC and GND input. The input supports 7 - 30 VDC, so you can use 24 VDC instead of 12 VDC.
1. Sample wiring (channel 1) for 12VDC controlled external relay. COM <-> 12 VDC (terminal block), NO1 <-> External relay +, GND (terminal block) <-> External relay
1. Sample wiring (channel 4)  for potential-free (Normally Connected NC) control of floor heating, heat pumps, etc. Red wire <->COM, white NC4. When the channel is up, the connection is opened. If you want to have opposite logic, connect to NO4 instead of NC4.
    
### RTC installation

### 12V wiring:
- 12V/24V power supply, supplying power to an ESP8266 module and pulling external relays
- Female jack, DC 5.5*2.1mm
- Electric wires for 12V connection (two-color, e.g. red and black)
- female and male connecters for 12V, optional [Aliexpress](https://www.aliexpress.com/item/4000085878441.html)
- Screw terminal blocks, optional [Aliexpress](https://www.aliexpress.com/item/32939185688.html)


Visual Studio code
PlatformIO (tästä oli jossakin tekstiä)

config.json

Jos wifi katoaa - ap mode
Päivitys / OTA browserilla

## Build and Upload 
[Instructions](https://github.com/Netgalleria/arska-node/wiki/Getting-started-with-Arska-Node-Software-Installation)

- 


- 
 
 Tools:
- Soldering iron, soldering tin
- Hot glue gun for RTC
- UART - TTL converter for initial firmware and file system upload, extra wires...
- 12V/24V cables, 
- Wire wrapping tool and wire

