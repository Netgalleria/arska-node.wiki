|varible name|description| example of "enabledIf" variable|
|---|--| --|
|hhmm|Time:hours and minutes. Current netting period is 1 hour, so minutes has no effect|solar forecast is low and first 6 hours of a day: `solar24h<5 and hhmm >= '0000' and hhmm <'0700'`|
|mmdd|Date: month and day||
|solar6h, solar12h,solar18h,solar24h|Cumulated solar forecast value, next 6, 12, 18 and 24 hours||
|energyPriceSpot|Current energy price, c/kWh|Energy price is below 2 cents/kWh:`energyPriceSpot<2`|
|spotPriceRank6h,spotPriceRank12h, spotPriceRank18h, spotPriceRank24h|cheapest 1 h in 24 h|cheapest 2 hours of following 6 hours:`spotPriceRank24h<=2`|



