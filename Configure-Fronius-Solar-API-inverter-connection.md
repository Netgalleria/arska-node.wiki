
To read production data from Fronius Solar API inverter and Arska Node should be connected (WLAN/Wifi). Arska Node reads production data with a http/json queries

## Arska Node configuration
* Energy Meter: Fronius Solar API
* Host: IP-address of the inverter (wifi/WLAN), just numbers and dots
* Port: 80 (should match inverter settings)
* Base load (W): Estimated base consumption. For example, if baseload is 1000W and production is 3000W, "extra production" available is 2000W


Tested with FRONIUS Eco 27.0-3-S .
