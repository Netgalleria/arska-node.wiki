
Solar power production values energy (cumulated) and current power can be read from a Fronius inverter (Solar API).  To read production data from Fronius Solar API inverter and Arska Node should be connected (WLAN/Wifi). Arska Node reads production data with a HTTP/JSON queries

## Arska Node configuration
* Energy Meter: Fronius Solar API
* Host: IP-address of the inverter (wifi/WLAN), just numbers and dots
* Port: 80 (should match inverter settings)
* Baseload (W): Estimated base consumption. For example, if baseload is 1000 W and production is 3000 W, "excess production" available is 2000 W


Tested with FRONIUS Eco 27.0-3-S .
