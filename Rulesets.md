## 1 - Use excess sun power only and sell when the price is high
|#|Description|
|-|-|
|1|The ruleset uses excess sun power if the electricity price is not high. If there is no excess sun power channel is down _, but you can switch it on manually like all channels._ <ol><li>Electricity price is high -> off</li><li></li>Excess solar energy on the period -> on</ol> _States used in the ruleset: **11021** - electricity price is above 15 c/kWh, **1005** - excess measured from a grid energy meter, **1010** - excess measured from a inverter (production-baseload)_|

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
