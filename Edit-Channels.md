# Edit Channel configuration
The channel rules and conditions define whether the channel is up or down in values of the relays controlling electric loads - typically indirectly. Currently, a channel can control load with an internal relay, called GPIO relay or a relay port in the Shelly 3EM energy meter.

For each channel, the system checks periodically - by default once in a minute - whether the channel should be up or down. It checks the rules in order starting from the first rule and continues until it finds a matching rule or there are no more rules for the channels. If a matching rule is found, the **target state** of the rule defines whether the channel should be up or down. If there are no matching rules the channel will be down.

Each rule has one or more conditions related to the current values of the variables. Variable values are generated based on price information, date and time, solar forecast, and measured energy and sensor (if attached) values. By checking the box "Show details" at the top of the page you will get current variable values. _For example, simple condition: price < 15 is true if the current energy price is below 15c/kWh._




