## HAN P1 Serial adapter 
A direct connection to a new smart HAN P1 enabled energy meter via the adapter enables almost real-time monitoring of your electricity consumption.  [Read more about HAN P1 Serial Adapter](Energy-Meter-configuration#energy-metrics-with-a-han-p1-serial-adapter)


![20231212_095106olimex-han400](https://github.com/Netgalleria/arska-node/assets/1752838/a179e25a-c8c7-4704-9630-e471b02bd8f3)

_Devices in the picture: [Olimex ESP32 IOT Development Boards](https://robomaa.fi/ol-esp32-evb-ea), [HAN P1 Serial (UEXT) Adapter](https://robomaa.fi/han-p1-to-serial-uext-adapter)  , [Box for the ESP32 board](https://robomaa.fi/ol-esp32-evb-ea-box)_

## Load management based on measured energy consumption
Consumption information can also be used to make so-called load management, i.e. Arska automatically switches off the devices it controls if the load of one or more phases exceeds the defined limit. In this way, it is possible to avoid blowing the main fuse or to reduce the power fees charged by the grid company. HAN P1 Serial is recommended energy meter type for load management. Read about the [principles of Load Management](Load-Management). 

<img width="477" alt="image" src="https://github.com/Netgalleria/arska-node/assets/1752838/1408a44f-1bee-4fa7-8c52-739e7da1aad2">


## More advanced channel rules user interface
A new operator **select** for following variables: "(7) 8 h block id", "(110) month", "(112) weekday", and "(115) hour". With the operator your can select one or more values in a condition.


<img width="377" alt="image" src="https://github.com/Netgalleria/arska-node/assets/1752838/26153848-8528-4e90-9659-89ba577c5c67">

If none of rule conditions match, channel is set to default state. In version 1.1 or later you can specify default state (up or down). In earlier versions default state was always down.

<img width="599" alt="image" src="https://github.com/Netgalleria/arska-node/assets/1752838/ff073ce4-03d8-4a1a-8daf-90c8f4816cb5">

## Standalone mode with no WiFi connection
Arska version 1.1 supports standalone mode without connection to your local WiFi network if the MCU is connected to a HAN P1 enabled energy meter with a serial adapter. Because the standalone mode there is no internet connection, so rule variables based on price and forecast data are not supported. But rule variables based on data from the energy meter, i.e. current consumption and time/date are available. 

**Arska version 1.1 is currently in beta status (12.12.2023)**