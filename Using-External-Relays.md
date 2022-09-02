# Using External Relays

**External relay connectivity is a new feature. Please provide feedback, if you have any findings/issues in your environment.**

From version 0.92 Arska supports external relays in addition to GPIO relays connected to the ESP32 board. 
To define external relay, set relay type, IP address and relay id in the channels definition page.

## Shelly Gen 1 relays
1. [Shelly Gen 1 supported devices and API](https://shelly-api-docs.shelly.cloud/gen1/#shelly-family-overview)
2. Relay id is a number of relay port, starting from 0

This feature is tested with Shelly 3 EM (relay functionality), version v1.12-3EM-gcf4f7c2

## Shelly Gen 2 relays
1. [Shelly Gen 2 supported devices and API](https://shelly-api-docs.shelly.cloud/gen2/). 
2. Relay id is a number of relay port, starting from 0

This feature is tested with Shelly Pro 2, version: 0.11.0 . 
_(Shelly Gen 2 relays support minimal set of Gen 1 functionality, so newer Gen 2 devices seem to work with Gen 1 relay type.)_

## Tasmota relays
1. [Shelly Gen 2 supported devices and API](https://shelly-api-docs.shelly.cloud/gen2/)
2. Relay id is a number of relay port, starting from 1

Tested with [Tasmota 12.1.1](https://bit.ly/tasmota)