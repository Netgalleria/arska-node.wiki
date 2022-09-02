# Using External Relays

**External relay connectivity is a new feature. Please provide feedback, if you have any findings/issues in your environment.**

<img align="left" width="400" alt="image" src="https://user-images.githubusercontent.com/1752838/188109850-5a5f368d-dc06-47f0-a553-d232628acb54.png">
From version 0.92 Arska supports external relays in addition to GPIO relays connected to the ESP32 board. 
To define external relay, set relay type, IP address, and relay id in the channels definition page. Relay configuration does not support password protection, so use relays only in a properly firewall-protected local network.



<br clear="right"/>

## Shelly Gen 1 relays
[Shelly Gen 1 supported devices and API](https://shelly-api-docs.shelly.cloud/gen1/#shelly-family-overview). Relay id is a number of connected relay port, starting from 0.


This feature is tested with Shelly 3 EM (relay functionality), version v1.12-3EM-gcf4f7c2

## Shelly Gen 2 relays

<img align="left" width="100" alt="Photo from https://shop.shelly.cloud/shelly-pro-2-wifi-smart-home-automation" src="https://user-images.githubusercontent.com/1752838/188111245-2b1d313e-599c-40d1-8705-68475ab9a138.png">

[Shelly Gen 2 supported devices and API](https://shelly-api-docs.shelly.cloud/gen2/). Relay id is a number of connected relay port, starting from 0.

This feature is tested with Shelly Pro 2, version: 0.11.0 . 
_(Shelly Gen 2 relays support a minimal set of Gen 1 functionality, so newer Gen 2 devices seem to work also with Gen 1 relay type setting.)_

<br clear="right"/>

## Tasmota relays
Tasmota is an open-source firmware for ESP devices. Relay id is a number of connected relay port, starting from 1.
<img align="left" width="200" alt="Tasmota module configuration" src="https://user-images.githubusercontent.com/1752838/188110113-95aac233-78ea-4c69-b877-d7060d75e56e.png">


Tested with an ESP8266 relay board with [Tasmota 12.1.1](https://bit.ly/tasmota).