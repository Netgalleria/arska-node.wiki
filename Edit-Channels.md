# Edit Channel configuration
## Channel rules and conditions
The channel rules and conditions define whether the channel is up or down. The channels are controlling electric loads - typically indirectly - by switching relays on or off depending on the channel values. Currently, a channel can control load with an internal relay, called GPIO relay or a relay port in the Shelly 3EM energy meter.

For each channel, the system checks periodically - by default once in a minute - whether the channel should be up or down. It checks the rules in order starting from the first rule and continues until it finds a matching rule or there are no more rules for the channel. If a matching rule is found, the **target state** of the rule defines whether the channel should be up or down. If there are no matching rules the channel will be down.

Each rule has one or more conditions related to the current values of the **variables**. Variable values are generated based on price information, date and time, solar forecast, and measured energy and sensor (if attached) values. There are numeric and logical variables. The numeric variables are checked against constant values (e.g., price < 15 ). Logical variables are checked if they are true or not true (e.g., not day). By checking the box "Show variable details" at the top of the page you will get current variable values. 


## Channel attributes
- **Id** - Short label of the channel, e.g., "CARCHARGE"
- **Minimum uptime** - Minimum uptime is the shortest duration to keep the channel up, even if conditions are changed. Giving long minimum uptime can give the channel more uptime (better "priority") than another channel with a shorter minimum uptime, even if they both depend on the same volatile parameter. For example, if 2 channels are up only if there is extra production (net sales), a channel with longer minimum uptime gets more cumulative uptime, because it stays longer up (on average) when local consumption exceeds local production (net purchase)  
- **Type** - Relay type: 
   * **GPIO** , internal GPIO relay module
   * **Shelly Gen 1**, [Shelly Gen 1](https://shelly-api-docs.shelly.cloud/gen1/#shelly-family-overview) external WiFi relays 
   * **Shelly Gen 2**, [Shelly Gen 2](https://shelly-api-docs.shelly.cloud/gen2/) external WiFi relays 
   * **Tasmota**, open source Tasmota external WiFi relays 
   * **GPIO, inversed**, internal GPIO relay module with inversed output. Can be used for example in failsafe setups.
   * **Undefined type** is not shown on the dashboard or processed.
   * Read more about [connecting GPIO relays](https://github.com/Netgalleria/arska-node/wiki/Hardware-configuration-for-LILYGO-TTGO-ESP32-4-channel-relay-board) and [external WiFI-relays](https://github.com/Netgalleria/arska-node/wiki/Using-External-Relays)

- **Rule mode** 
   * Rule mode **Template**: Select a predefined rule template for the channel and enter template parameters. 
   * Rule mode **Advanced**: Enter rules and conditions freely. You can use an earlier selected template as a skeleton.

### Rule attributes 
- **Target state**: Channel state if all the rule conditions are matching.

### Rule conditions
- Select a variable from the list. If you want to delete an existing condition, select "delete condition".
- Select comparison operator/function. Numeric variables have operators  =, >, >=, <=, <>. 
- Logical variables have operators "is and "not". 
- All variables (from version 0.92) have additional functions "defined" and "undefined" show if a variable has a defined value (defined) or not (undefined or null in the variable list).
- Enter a constant value for comparison(numeric variable)
- The button "+" adds a new condition.

_A simple condition for example: price  <  15 is true if the current energy price is below 15c/kWh._

## Variables
| # | Id | Type |Description|
| ----- |---|---|------------- |
|0| price|numeric|current price c/kWh |
|1| price rank 9h|numeric|price rank in 9 hours (now+future), (1-9) 1 lowest price in 9 hours, 9 highest |
|2| price rank 24h|numeric|price rank in 24 hours, (1-24) 1 lowest price, 24 highest |
|5| price avg 9h|numeric|average price in 9 hours sliding window, c/kWh |
|6| price avg 24h|numeric|average price in 24 hours sliding window, c/kWh |
|9| p diff to avg 9h|numeric|price difference to 9 hours average, positive if the current price is higher than avg, c/kWh |
|10| p diff to avg 24h|numeric|price difference to 24 hours average, positive if current price is higher than avg, c/kWh |
|20| pv forecast 24 h|numeric|solar power forecast for next 24 hours, sample setup 2,5kWp panels, [see BCDC](http://www.bcdcenergia.fi/energiasaa/), 0.. ca.25 |
|21| pv value 24 h|numeric|value of future solar power, sum of (forecasted production* price per hour) , next 24 h, sample BCDC setup, cents |
|22| pv price avg 24 h|numeric|average price of future solar power, average price weighted by forecasted production per hour, next 24 h, c/kWh |
|23| future pv higher|numeric|amount future average solar power price is higher than the current price, +- c/kWh |
|100| extra production|logical|true if more export than imports, measured from grid or inverter production|
|101| production (per) W|numeric|average production in the current period, Watts |
|102| selling W|numeric|average power exported to the grid in the current period, Watts|
|103| selling Wh|numeric|energy exported to the grid in the current period, Wh |
|104| selling now|numeric|energy exported to the grid, momentary latest measurement, Watts |
|110| mm, month|numeric|current month, 1-12 |
|111| mmdd|numeric|current month and day, e.g. 501 is first of May |
|112| weekday (1-7)|numeric|weekday, 1-Monday...7-Sunday |
|115| hh, hour|numeric|current hour, 01-23 |
|116| hhmm|numeric|current hour and minute, e.g. 1200 - noon |
|130| day|logical|true if day tariff (Finnish tariff, 0700-2200) effective |
|140| winterday |logical|true if winter day tariff (Finnish) effective|
|201| sensor 1|numeric|sensor 1 temperature, C|
|202| sensor 2|numeric|sensor 2 temperature, C|
|203| sensor 3|numeric|sensor 3 temperature, C|


