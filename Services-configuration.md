
# Energy meter configuration
Read [about energy meter configuration](/Energy-Meter-and-Inverter-configuration-Shelly-3EM,-SMA-Modbus,-Fronius-Solar-API)

# Data Sources configuration
## Entso-E API key for price data
Day-ahead price data is fetched from [transparency.entsoe.eu](https://transparency.entsoe.eu/), a service operated by Entso-E. Entso-E is an association of European association grid operators.

To read data from Entso-E transparency API you need a free API key. To get a key:
1. Register first on the [ENTSO-E transparency platform](https://transparency.entsoe.eu/homepageLogin)
2. Request an API key by sending an email to [transparency@entsoe.eu (press this link)](mailto:transparency@entsoe.eu?subject=Restful%20API%20access&body=Hi,%0AI%20have%20registered%20to%20ENTSO-E%20transparency%20platform%20with%20the%20email%20address:%20MYEMAIL@GMAIL.COM.%0ACould%20you%20send%20meAPI%20key,%20please.%0A.Best%20regards,%0A) with **“Restful API access”** in the subject line. In the email, state your registered email address. You will receive an email when you have been provided with the API key. Enter the new API key to the field "EntsoE API key". If you control multiple devices you can use the same key on all devices.

## Price area
Set your price area from the list of available price areas. Some European are divided into multiple price areas.

## Forecast location
Select the nearest available location for 24 hours solar power forecast. Forecasts are currently available only in Finland.

# InfluxDb Server (optional, under construction)
InfluxDB is an open-source time-series database where Arska can store history data. The easiest way to start with InfluxDB is maybe to register a free service account on [InfluxData](https://www.influxdata.com/) .

- Server URL: Address of the server, e.g. https://europe-west1-1.gcp.cloud2.influxdata.com
- Token: Security token, which has write access to the data bucket, looks like WUCMCyVKSaeyROnOVh4HlY9zxcNNZSzUDSdHmt753BQcdOGs0-Rky4bVNy090TSKOaWcAWVyWn1zbsQqbYitWA==
- Org: Organization can be for example email address you used in registering to InfluxData service.
- Bucket: A bucket is a named location where time-series data is stored. Use a default bucket or create a new one, for example with name Arska. 


