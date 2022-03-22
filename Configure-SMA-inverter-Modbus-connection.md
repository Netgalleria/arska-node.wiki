To read production data from SMA inverter and Arska Node should be connected (WLAN recommended or Wifi). Arska Node reads production data with Modbus TCP from Ethernet or Wifi of the inverter:
## On the SMA inverter enable Modbus TCP
External Communication / Modbus:
* Unit Id (default 3)
* TCP Server Activated
* Port (default 502)

## Arska Node configuration
* Energy Meter: SMA Modbus TCP
* Host: IP-address of the inverter (wifi/WLAN), just numbers and dots
* Port: 502 (should match inverter settings)
* Unit Id: 3 (should match inverter settings)
* Base load (W): Estimated base consumption. For example, if baseload is 1000W and production is 3000W, "extra production" available is 2000W

Tested with STP8.0-3AV-40 (Sunny Tripower 8.0).
