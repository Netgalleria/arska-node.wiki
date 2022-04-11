You can copy the ruleset code (copy button on right top corner) and paste it to the channel configuration of Arska Node. After your confirmation that will replace existing channel rules. You can tune rules manually and then save the configuration.

Note that you can also force a channel up for a specified duration on the dashboard.
 
[List of all states supported by current Arska Server ](https://github.com/Netgalleria/arska-node/wiki/State-numbering--example-schema)

## 1 - Use excess solar power only and sell when the price is high
|#|Description|
|-|-|
|1|The ruleset uses excess solar power if the electricity price is not high. If there is no excess solar power channel is down _, but you can switch it on manually like all channels._ <ol><li>Electricity price is high -> off</li><li></li>Excess solar energy on the period -> on</ol> _States used in the ruleset: **11021** - electricity price is above 15 c/kWh, **1005** - excess measured from a grid energy meter, **1010** - excess measured from a inverter (production-baseload)_|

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
|2|The ruleset uses excess solar power if the electricity price is not high. If there is no excess solar power channel is down _, but you can switch it on manually like all channels._ <ol><li>Electricity price is high -> off</li><li>Excess solar energy on the period -> on</li><li>Dark day is coming and the price is low on the night time -> up</li></ol> _States used in the ruleset: **11021** - electricity price is above 15 c/kWh, **1005** - excess measured from a grid energy meter, **1010** - excess measured from a inverter (production-baseload), **12104** - 4 cheapest hours of the night, dark day coming_|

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
		},
		{
			"states": [12104],
			"on": true
		}
	]
}
```

