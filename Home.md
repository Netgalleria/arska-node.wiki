# Arska Wiki

[Muutama sananen suomeksi 🇫🇮 A few words in Finnish](https://github.com/Netgalleria/arska-node/wiki/%F0%9F%87%AB%F0%9F%87%AEArska-Node-ja-Arska-Server-yleiskuvaus)
## The Concept
Arska Node saves on your energy bill by demand-side flexibility, i.e. maximizing usage of self-produced (solar) energy and shifting energy purchase to the cheapest hours.

Arska Node is a microcontroller (ESP8266) based application for reading energy meters, sensors, and controlling switches based on price, energy forecast, and grid (consumption and production) information. Arska Node gets market and energy forecast data from Arska Server which preprocess data from EntsoE and BCDC. 

![Data flow diagram](https://github.com/Netgalleria/arska-node/blob/main/docs/img/Arska%20Node%20and%20Server%20all-in-one%20diagram.png?raw=true)

# Arska Node 

## Hardware
1. [Introduction to Arska Node Hardware - ESP8266 and additional modules](https://github.com/Netgalleria/arska-node/wiki/Introduction-to-Arska-Node-Hardware)
1. [Sample hardware configuration, 4 channel ESP8266-12EF relay board with optional RTC](https://github.com/Netgalleria/arska-node/wiki/Arska-Node-Hardware-Setup-With-4-channel-relay-and-optional-RTC)

## Installing and updating Arska Node software to ESP8266 microcontroller
For initial installation, you need to have a cable connection to your ESP8266 microcontroller. You can install software directly from the installation web page (simplest) or build it from source code with PlatformIO development environment. After initial installation you can update software over WiFi without a cable connection.
### Install and update Arska Node software from the install web page 
If you have a cable connection to your ESP8266 microcontroller and are happy with prebuild software you can install and update Arska Node software from [the installation web page](https://iot.netgalleria.fi/arska-install/). This option is under development. Please report problems in the discussion. Published 2022-04-14.

### Build Arska Node from source code
[How to build and upload Arska Node to ESP8266 microcontroller](https://github.com/Netgalleria/arska-node/wiki/Getting-started-with-Arska-Node-Software-Installation)

### Update Arska Node via OTA web interface (WiFi)
You can update Arska Node over Wifi (no cable needed). [Read more](https://github.com/Netgalleria/arska-node/wiki/Update-Arska-Node-via-OTA-web-interface-(WiFi))

## Configuring Arska Node

1. [Connecting to WiFi created by Arska Node to fix WiFi settings](https://github.com/Netgalleria/arska-node/wiki/Connecting-to-WiFi-created-by-Arska-Node-to-fix-WiFi-settings)
1. [Arska Node Settings - Admin UI](https://github.com/Netgalleria/arska-node/wiki/Setting-Arska-Node-(Software))
1. [Sample Arska Node channel configuration](https://github.com/Netgalleria/arska-node/wiki/Example-channel-configuration)
1. [Importing rulesets to channel rules](/Netgalleria/arska-node/wiki/Sample-Arska-Node-Rulesets) 
1. [Energy meter configuration](https://github.com/Netgalleria/arska-node/wiki/Energy-Meter-and-Inverter-configuration---Shelly-3EM,-SMA-Modbus,-Fronius-Solar-API)
1. [Manually switching channels up](https://github.com/Netgalleria/arska-node/wiki/Manually-switching-channels-up)

# Arska Server - optional
Arska Server provides processed market and energy forecast information. Arska Node can use a local Arska Server instance or a public instance in the cloud. If there is no Arska Server available, Arska Node uses only local info (energy meters, temperature sensor, and time) in optimization. Find Arska Server software repository at [GitHub](https://github.com/Netgalleria/arska-server).

1. [States used by Arska Node and Arska Server](https://github.com/Netgalleria/arska-node/wiki/State-numbering--example-schema)
1. [Telegraf configuration for Arska Server](https://github.com/Netgalleria/arska-node/wiki/Installing-and-configuring-Telegraf-for-Arska-Server-and-analysis)


