# Arska Wiki
## THIS WIKI MATERIAL IS CURRENTLY UNDER UPDATE PROCESS!

## The Concept
Arska saves on your energy bill by demand-side flexibility, i.e. maximizing usage of self-produced (solar) energy and shifting energy purchases to the cheapest hours.

Arska is a microcontroller (primarily ESP32) based application for reading energy meters, sensors, and controlling switches based on price, energy forecast, and grid (consumption and production) information. Arska gets market and energy forecast data from EntsoE and BCDC Energia. 

![Arska Data flow diagram](https://github.com/Netgalleria/arska-node/blob/79d89b4199ff8ba2a68ee57a98ffe23350096ca5/docs/img/Arska%20Node%20ESP32%20diagram.drawio.png)
# Arska 

## Hardware
1. [Introduction to Arska Hardware - ESP32 and additional modules](https://github.com/Netgalleria/arska-node/wiki/Introduction-to-Arska-Hardware)
1. [Sample hardware configuration, 4 channel relay board- COMING SOON]()

## Installing and updating Arska Node software to ESP8266 microcontroller
For initial installation, you need to have a cable connection to your ESP32 relay board. You can install software directly from the installation web page (simplest) or build it from source code with PlatformIO development environment. After initial installation, you can update software over WiFi without a cable connection.
### Install and update Arska software from the install web page 
If you have a cable connection to your ESP32 microcontroller and are happy with prebuild software you can install and update Arska software from [the installation web page](https://iot.netgalleria.fi/arska-install/). This option is under development. Please report problems in the discussion. Published 2022-04-14.

### Build Arska from source code

[How to build and upload Arska to ESP32 microcontroller](https://github.com/Netgalleria/arska-node/wiki/Getting-started-with-Arska-Software-Installation)

### Update Arska via OTA web interface (WiFi)
You can update Arska over Wifi (no cable needed).  - WILL BE UPDATED

## Configuring Arska

1. [Connecting to WiFi created by Arska to fix WiFi settings](https://github.com/Netgalleria/arska-node/wiki/Connecting-to-WiFi-created-by-Arska-Node-to-fix-WiFi-settings)
1. [Arska Settings - Admin UI  - WILL BE UPDATED]
1. [Sample Arska channel configuration - WILL BE UPDATED]
1. [Energy meter configuration](https://github.com/Netgalleria/Arska/arska-node/Energy-Meter-and-Inverter-configuration-Shelly-3EM,-SMA-Modbus,-Fronius-Solar-API)
1. [Manually switching channels up](https://github.com/Netgalleria/arska-node/wiki/Manually-switching-channels-up)



