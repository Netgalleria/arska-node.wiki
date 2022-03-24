
![Power consumption, solar production and grid purchases on a sunny day in late March is Southern Finland]


(![imge](https://github.com/Netgalleria/arska-node/blob/main/docs/img/Arska-Day-Graph-Example-1.png?raw=true))


![Example channel configuration](https://github.com/Netgalleria/arska-node/blob/main/docs/img/ArskaNode-channelconfig.png?raw=true)

### Channel 1
Channel 1 is connected to a pre-heater boiler (syöttövaraaja). Type GPIO ON/OFF means that channel is on if one or more states listed in the states field (comma separated, no-spaces) is enabled. GPIO channels are wired to the microcontroller. 
1. Condition row with state 11021 indicates that if the spot price is higher than 15c/kWh, the channel is down. So, primarily we try to sell excess electricity if the price is high.
1. Condition row with state 1005 indicates if there is excess (solar) power production, the channel is up. 

Minimum uptime of 120 seconds means that the channel stays up at least 120 seconds even if conditions are changed (in this case even if the is more consumption than production).

### Channel 2 
Channel 2 is connected to a super-heater boiler (tulistusvaraaja). Type GPIO ON/OFF means that the channel is on if one or more states listed in the states field (comma separated, no-spaces) is enabled and the temperature measured by the sensor is below target. Target levels are checked in order and first matching is used. 
Condition rows:
1. State 11021 (as channel 1), target 0 C means that channel will be down.
1. If there is "excess" production, we keep the target temperature high. In practice, the boiler thermostat will switch off heating before it reaches 90C.
1. Target is 50C if it is night tariff in transfer (state 131) or spot price is below 2c/kWh (state 11010).

[Read more about configuration](https://github.com/Netgalleria/arska-node/wiki/Configuring-Arska-Node)