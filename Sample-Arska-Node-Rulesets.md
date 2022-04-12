# Importing sample rulesets to channel rules 
You can copy the ruleset code (copy button on right top corner) and paste it to the channel configuration of Arska Node. After your confirmation that will replace existing channel rules. You can tune rules manually and then save the configuration. [List of all states supported by current Arska Server ](https://github.com/Netgalleria/arska-node/wiki/State-numbering--example-schema)

Note that you can also force a channel up for a specified duration on the dashboard.
 
![Copy and paste ruleset code](https://github.com/Netgalleria/arska-node/blob/main/docs/img/ruleset-copypaste.png?raw=true)
_How to copy and paste ruleset code to channel configuration._



## 1 - Use excess solar power only and sell when the price is high
|#|Description|
|-|-|
|1|The ruleset uses excess solar power if the electricity price is not high. If there is no excess solar power the channel is down. <ol><li>Electricity price is high -> off</li><li></li>Excess solar energy on the period -> on</ol> _States used in the ruleset: **11021** - electricity price is above 15 c/kWh, **1005** - excess measured from a grid energy meter, **1010** - excess measured from a inverter (production-baseload)_|

Ruleset code:
```
{
	"rulesetId": 1,
	"rules": [{
			"states": [11021],
			"on": false
		},
		{
			"states": [1005, 1010],
			"on": true
		}
	]
}
```

## 2 - Sell when the price is high, use excess solar and charge if the price is low
|#|Description|
|-|-|
|2|The ruleset uses excess solar power if the electricity price is not high. If there is no excess solar power channel is down daytime. If the coming day will be dark, the channel will be up for the cheapest 4 hours at the night. <ol><li>Electricity price is high -> off</li><li>Excess solar energy on the period -> on</li><li>Dark day is coming and the price is low on the night time -> up</li></ol> The ruleset has also target values, which can be utilized if a temperature sensor mounted to a heater is connected to Arska Node. _States used in the ruleset: **11021** - electricity price is above 15 c/kWh, **1005** - excess measured from a grid energy meter, **1010** - excess measured from a inverter (production-baseload), **12104** - 4 cheapest hours of the night, a dark day coming_|

Ruleset code:
```
{
	"rulesetId": 1,
	"rules": [{
			"states": [11021],
			"on": false,
			"target": -1
		},
		{
			"states": [1005, 1010],
			"on": true,
			"target": 90
		},
		{
			"states": [12104],
			"on": true,
			"target": 60

		}
	]
}
```

