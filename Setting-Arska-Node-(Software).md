## Channel settings
### Channel Id
Short description, e.g. "CARCHARGE". 

### Minimum uptime
Minimum time (in seconds) the channel stays up even if conditions change before that time. Channels with the longest uptime get "better priority" because they are dropped last - valid especially if the channels use "excess" solar power.
### Channel type
* **GPIO ON/OFF** -  Internal relay in the ESP8266 control unit. Channel UP/DOWN status depends only on state definitions (not the temperature sensor)
* **GPIO target** -  Internal relay in the ESP8266 control unit. Channel UP/DOWN status depends on state definitions and temperature sensor value. If the target value is reached the channel will be down even if target states are enabled.
* **Shelly ON/OFF** - External (from the ESP8266 control unit) relay in Shelly 3EM. Channel UP/DOWN status depends only on state definitions (not the temperature sensor)
* ** Shelly target. ** - External (from the ESP8266 control unit) relay in Shelly 3EM. Channel UP/DOWN status depends on state definitions and temperature sensor value.

### Channel states 
There are typically 3 or 4 levels of condition rows that are checked in order. For example, if the states of the first row match (one of the listed states are currently active) the subsequent (#2, #3...) are not checked. 
If the channel type is **ON/OFF** the channel will be up, if the "ON" check box is checked on the matching condition row. 

If the channel type is **Target**  the channel will be up, if the target value is not reached on the matching condition row. 



## Energy meter

Current three energy/production meters are supported. [Shelly 3EM](https://shelly.cloud/products/shelly-3em-smart-home-automation-energy-meter/) meters imported/exported grid energy (recommended if you have production). Arska Node can also read production information from selected Fronius and SMA inverters.

### Shelly 3EM

#### Host
Enter IP address and user id and password of the Shelly 3EM, in the form: `admin:password@192.168.1.100` (replace password and IP address with actual info of your device).

#### Fronius Solar API inverter
Enter the IP address of your Fronius inverter, in the form: `192.168.1.100` (replace the IP address with the actual address of your device). Enter estimated baseload of your property in watts. Production exceeding the baseload is considered to be "extra power" - local state 1010 is activated and can be used in channel condition rows.

#### SMA Modbus TCP 
Enter the IP address of your SMA inverter, in the form: `192.168.1.100`. The default port is 502 and the default unit id is 3. Check that settings match your inverter settings and Modbus TCP service is enabled.


## Arska Server
Arska Server provides processed price and energy forecast data to Arska Node instances. It generates additional state info (in addition to node specific and local states created by Arska Node) [regional states](https://github.com/Netgalleria/arska-node/wiki/State-numbering--example-schema) which can be used in channel condition rows. For example state 11111 will be active if the current day-ahead spot price is cheapest within 24 hours window (24 hours from the current time if there is enough market information, otherwise 24 h window can contain also past hours). 

You can install your own [Arska Server](https://github.com/Netgalleria/arska-server) or use a shared server. 

#### Host
Enter the hostname or IP address and optional port of Arska Server used. For example: `192.168.1.100` (internal server in port 80), `arska.netgalleria.fi:8080` (external shared server in port). Leave empty if state queries to Arska Server are disabled.

#### API key
Acces key given by your Arska Server providers, e.g. `353f55d5-ca07-4d50-a780-2f4079c6e` .

#### Coordinates
Latitude, and longitude of your location, e.g `64.96` for latitude and `27.59` for longitude. Currently, location information is used to calculate solar times.

#### Forecast location:
Enter the name of the nearest location with BCDC energy forecasts (only in Finland), e.g. `Espoo`. [See locations and more info](http://www.bcdcenergia.fi/).

### Admin access
Here you can change the administrator (id: `admin`)  password. Please note that password protection of your device is not strong and the passwords are stored in clear text in the memory of the device. So, never use your most secret password here and protect your network from the public internet with a firewall/router.
## Wifi

## Action

Use these actions if you are sure what you a doing.
####none
No additional action, just save form data. Use this...
#### Sync with workstation time
If you have no internet connection to get time from NTP servers but you have an optional Real-Time Clock (RTC) installed, you can sync the clock of your device.
#### Firmware update mode  
Restart your device in update mode. When the device is in update mode you can find the upload form in address `http://192.168.1.100/update`(use your device IP address). On the form, you can upload new firmware (application software) or files (file system image). When the update is finished go to `http://192.168.1.100/` and restart if needed.

#### Restart
Restarts the device and clear energy counters.

#### Reset to factory defaults
Reset the device to factory settings / initial settings. Before you decide to do that, write down all your settings.

