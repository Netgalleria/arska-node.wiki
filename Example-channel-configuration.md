
Power consumption, solar production, and grid purchases on a rather sunny day in late March in Southern Finland. 
Violet - grid import (+) and export (-), Red - solar production, Yellow - power consumption (production+export). Two water heaters (ca. 3 kW/each) are controlled by Arska Node.
![Power consumption, solar production and grid purchases on a rather sunny day in late March is Southern Finland](https://github.com/Netgalleria/arska-node/blob/main/docs/img/Arska-Day-Graph-Example-1.png?raw=true)

Notes:
* It was pretty sunny except about 8-9 it was cloudy, with some varying cloudiness in the afternoon. Most of the own consumption was used by two water heaters controlled by Arska Node, but there is also some consumption started by humans.
* Spot price was over 15c/kWh on 8:00-9:00 and 10:00-11:00. During these times boilers are not heated, so sales is maximized. 
* One water heater (channel 1) is heated only during the afternoon (solar time afternoon starts about 12:20). That heater was not yet hot, so consumption rises about 12:00.
* Consumption is down about 14:00-15:00. Probably because both heaters are hot and switched off by a thermostat in the heaters.
  

### Channel 1
Channel 1 is connected to a pre-heater boiler (syöttövaraaja). Type GPIO ON/OFF means that channel is on if one or more states listed in the states field (comma separated, no-spaces) is enabled. GPIO channels are wired to the microcontroller. 
1. Condition row with state 11021 indicates that if the spot price is higher than 15¢/kWh, the channel is down. So, primarily we try to sell excess electricity if the price is high.
1. Condition row with state 1007 indicates if there is excess (solar) power production in the afternoon (solar time), the channel is up. 

Minimum uptime of 120 seconds means that the channel stays up at least 120 seconds even if conditions are changed (in this case even if the is more consumption than production).

### Channel 2 
Channel 2 is connected to a super-heater boiler (tulistusvaraaja). Type GPIO ON/OFF means that the channel is on if one or more states listed in the states field (comma separated, no-spaces) is enabled and the temperature measured by the sensor is below target. Target levels are checked in order and first matching is used. 
Condition rows:
1. State 11021 (as channel 1), target 0 °C means that channel will be down.
1. If there is "excess" production, we keep the target temperature high. In practice, the boiler thermostat will switch off the heating before it reaches 90°C.
1. Target is 50°C if it is night tariff in transfer (state 131) or spot price is below 2c/kWh (state 11010).

![Example channel configuration](https://github.com/Netgalleria/arska-node/blob/main/docs/img/ArskaNode-channelconfig.png?raw=true)


[Read more about configuration](https://github.com/Netgalleria/arska-node/wiki/Configuring-Arska-Node)