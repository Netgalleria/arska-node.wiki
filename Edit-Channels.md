# Edit Channel configuration
## Channel rules and conditions
The channel rules and conditions define whether the channel is up or down. The channels are controlling electric loads - typically indirectly - by switching relays on or off depending on the channel values. Currently, a channel can control load with an internal relay, called GPIO relay or a relay port in the Shelly 3EM energy meter.

For each channel, the system checks periodically - by default once in a minute - whether the channel should be up or down. It checks the rules in order starting from the first rule and continues until it finds a matching rule or there are no more rules for the channel. If a matching rule is found, the **target state** of the rule defines whether the channel should be up or down. If there are no matching rules the channel will be down.

Each rule has one or more conditions related to the current values of the **variables**. Variable values are generated based on price information, date and time, solar forecast, and measured energy and sensor (if attached) values. There are numeric and logical variables. The numeric variables are checked against constant values (e.g., price < 15 ). Logical variables are checked if they are true or not true (e.g., not day). By checking the box "Show variable details" at the top of the page you will get current variable values. 


## Channel attributes
- **Id** - Short label of the channel, e.g., "CARCHARGE"
- **Minimum uptime** - Minimum uptime is the shortest duration to keep the channel up, even if conditions are changed. Giving long minimum uptime can give the channel more uptime (better "priority") than another channel with a shorter minimum uptime, even if they both depend on the same volatile parameter. For example, if 2 channels are up only if there is extra production (net sales), a channel with longer minimum uptime gets more cumulative uptime, because it stays longer up (on the average) when local consumption exceeds local production (net purchase)  
- **Type** - Channel type, currently GPIO (internal relay module), and Shelly (Shelly 3EM relay port) are supported. Channels with **Undefined** type are not shown on the dashboard or processed.
- **Rule mode** 
   * Rule mode **Template**: Select a predefined rule template for the channel and enter template parameters. 
   * Rule mode **Advanced**: Enter rules and conditions freely. You can use an earlier selected template as a skeleton.

### Rule attributes 
- **Target state**: Channel state if all the rule conditions are matching.

### Rule conditions
- Select a variable from the list. If you want to delete an existing condition, select "delete condition".
- Select comparison operator. Numeric variables have operators  =, >, >=, <=, <>. Logical variables have operators "is and "not".
- Enter a constant value for comparison(numeric variable)
- The button "+" adds a new condition.

_A simple condition for example: price  <  15 is true if the current energy price is below 15c/kWh._

