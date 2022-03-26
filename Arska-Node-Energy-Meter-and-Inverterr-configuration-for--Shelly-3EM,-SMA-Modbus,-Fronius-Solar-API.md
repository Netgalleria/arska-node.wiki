## Imported and exported energy metrics from Shelly 3EM
Arska Node reads consumed and sold energy information from the meter (HTTP query) and calculates net consumption for the current period.  To read grid data from Shelly 3EM energy meter it should be connected to the local wifi. Read Shelly documentation and use professionals to make installations to the main current. Check that Shelly gets a fixed IP address. Use Shelly configuration or get a fixed IP address from your wifi router. 

### Shelly 3EM configuration

* Set NTP time server, e.g. time.google.com
* Set password (RESTRICT LOGIN)
*

### Arska Node configuration
* Energy Meter: ´Shelly 3EM´
* Host: ´admin:password@192.168.1.2´ (use password and IP address of Shelly installed), if you do not use password (not recommended) enter only IP address of Shelly
* Port: 80

## SMA Inverter with Modbus TCP interface
To read production data from a SMA inverter and Arska Node should be connected (WLAN recommended or Wifi). Arska Node reads production data with Modbus TCP from Ethernet or Wifi of the inverter:
### On the SMA inverter enable Modbus TCP
External Communication / Modbus:
* Unit Id (default 3)
* TCP Server Activated
* Port (default 502)

## Arska Node configuration
* Energy Meter: SMA Modbus TCP
* Host: IP-address of the inverter (wifi/WLAN), just numbers and dots
* Port: 502 (should match inverter settings)
* Unit Id: 3 (should match inverter settings)
* Baseload (W): Estimated base consumption. For example, if baseload is 1000W and production is 3000W, "extra production" available is 2000W

Tested with STP8.0-3AV-40 (Sunny Tripower 8.0).



Solar power production values energy (cumulated) and current power can be read from a Fronius inverter (Solar API).  To read production data from Fronius Solar API inverter and Arska Node should be connected (WLAN/Wifi). Arska Node reads production data with an HTTP/JSON queries

###Arska Node configuration
* Energy Meter: Fronius Solar API
* Host: IP-address of the inverter (wifi/WLAN), just numbers and dots
* Port: 80 (should match inverter settings)
* Baseload (W): Estimated base consumption. For example, if baseload is 1000 W and production is 3000 W, "excess production" available is 2000 W


Tested with FRONIUS Eco 27.0-3-S .