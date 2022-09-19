
See [the introduction video](https://youtu.be/MvDFJclwr6A) and its description for the latest ESP32 installation. 

# Hardware Configuration
Example 4+2  channel  (4 GPIO channels and 2 optional smart Shelly 3EM connected relay) configuration runs on an ESP32 based relay board . With this configuration, you can control for example 24 VDC-controlled AC relays by switching power on and off. Or you can select between pre-programmed temperature levels of a heat pump or a floor heating system by simulating a manual away/home switch. 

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

### Connecting to relays


## Components and Tools used in this sample
### Components
* [LILYGO TTGO T-Relay ESP32 4-channel relay board](https://www.aliexpress.com/item/1005003165143666.html) with integrated relays
* 24 VDC power supply, supplying power to an ESP32 module and pulling external relays
* Female jack DC 5.5*2.1mm for connecting a 24 VDC power supply with a male jack [AliExpress](https://www.aliexpress.com/item/4000353876165.html)

### 24 V wiring:
- 24V power supply, supplying power to the ESP32 module and pulling external relays
- Electric wires for 24VDC connection (two-color, e.g. red and black)
- Terminal blocks for +12 VDC and GND

### Enclosure for the microcontroller
You can use for example [an electrical connection box](https://www.biltema.fi/en-fi/construction/electrical-installations/electrical-connection-boxes/) (metal would block wifi signals) for the controller and mount first the microcontroller board with spacer screws to a thin plywood or plastic board, which is fixed with screws to the box.
 
Make holes and prepare strain relief (strain relief connector, clamps, cable tie, knots...) for the wires, so that pulling accidentally a wire does not harm the connections. Make sure that there is ventilation/airflow through the box so that the controller (with wifi) does not run too hot, which could shorten its life expectancy.

### Tools
* Soldering iron and soldering tin for pin headers
* UART - TTL converter for initial firmware and file system upload
* Cutters, crimping tools
* Screwdriver(s)
* Drill

Optional tools:
* Multimeter for checking wiring and connections

## Build and Upload Software
[Instructions](https://github.com/Netgalleria/arska-node/wiki/Getting-started-with-Arska-Node-Software-Installation)



