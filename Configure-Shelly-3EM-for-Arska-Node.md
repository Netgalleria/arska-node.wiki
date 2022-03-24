Arska Node reads consumed and sold energy information from the meter (HTTP query) and calculates net consumption for the current period.  To read grid data from Shelly 3EM energy meter it should be connected to the local wifi. Read Shelly documentation and use professionals to make installations to the main current. Check that Shelly gets a fixed IP address. Use Shelly configuration or get a fixed IP address from your wifi router. 

## Shelly 3EM configuration

* Set NTP time server, e.g. time.google.com
* Set password (RESTRICT LOGIN)
*

## Arska Node configuration
* Energy Meter: ´Shelly 3EM´
* Host: ´admin:password@192.168.1.2´ (use password and IP address of Shelly installed), if you do not use password (not recommended) enter only IP address of Shelly
* Port: 80