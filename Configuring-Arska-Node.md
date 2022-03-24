## Channel settings
### Channel Id
Short description, e.g. "CARCHARGE". 

### Minimum uptime
Minimum time (in seconds) the channel stays up even if conditions change before that time. Channels with the longest uptime get "better priority" because they are dropped last.

### Channel type
* ** GPIO ON/OFF ** -  Internal relay in the ESP8266 control unit. Channel UP/DOWN status depends only on state definitions (not the temperature sensor)
* ** GPIO target ** -  Internal relay in the ESP8266 control unit. Channel UP/DOWN status depends on state definitions and temperature sensor value. If the target value is reached the channel will be down even if target states are enabled.
* ** Shelly ON/OFF ** - External (from the ESP8266 control unit) relay in Shelly 3EM. Channel UP/DOWN status depends only on state definitions (not the temperature sensor)
* ** Shelly target. ** - External (from the ESP8266 control unit) relay in Shelly 3EM. Channel UP/DOWN status depends on state definitions and temperature sensor value.




#2 states 
on:

#3 states 
on:

Energy meter

Shelly 3EM
host:
admin:figaro2016@feelthenature.fi:56936
Arska Server
host:
arska.netgalleria.fi:8080
max cache age:
7200
API key:
353f55d5-ca07-4d50-a790-2f2079c6e
lat:
60.27
lon:
24.92
forecast location:
Espoo
State list
WiFi
Wifi SSID
Feel The Nature HQ
Wifi password
••••••••••
Admin access
Access uid
admin
Access password
•••••
Action (use with caution):
 none  Sync with workstation time  Firmware update mode  Restart  Reset to factory defaults

Program version: Mar 24 2022 12:54:20