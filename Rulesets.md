## 1 - Use excess sun power only and sell when the price is high
|#|Description|
|-|-|
|1|The ruleset uses excess sun power if the electricity price is not high. If there is no excess sun power channel is down _, but you can switch it on manually like all channels_ <ol><li>Electricity price is above 15c/kWh -> off</li><li></li>Excess solar energy on the period -> on</ol> |

Ruleset code:
```
{
	"rulesetId": 1,
	"rules": [{
			"states": [11021],
			"on": false
		},
		{
			"states": [1005],
			"on": true
		}
	]
}
