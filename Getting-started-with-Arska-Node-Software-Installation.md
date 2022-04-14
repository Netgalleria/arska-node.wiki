## Install or upgrade Arska Node from the installation web page
 Installation from the web page does not necessarily include latest
[https://iot.netgalleria.fi/arska-install/](https://iot.netgalleria.fi/arska-install/) . This option is under development, the first tests started 2022-04-14.

## Build Arska Node from source code
You can build and install the application from the source code. Arska Node is built with PlatformIO IDE which is built on the top Visual Studio Code (Windows, macOS, and Linux versions available). 

### Prerequisites - development environment (Windows, MacOS or Linux):
* [Visual Studio Code](https://code.visualstudio.com/)
* [PlatformIO installation](https://platformio.org/install/ide?install=vscode)

### Preparations for building
When the development environment is installed you can clone (Source Control function the left menu bar) Arska Node repository  `git@github.com:Netgalleria/arska-node.git`.

The actual source code you can find in the file `src/main.cpp`. The basic configuration is done by selecting the right build environment and editing `build_flags` options in `platformio.ini` file. The build process creates a fresh version of `firmware.bin` file. After changing wifi and other required custom parameters in `data/config.json`, build filesystem image `littlefs.bin` containing files in `data` folder of PlatformIO. To install and update a new version of Arska Node application both files should be uploaded to the microcontroller.

### Parameters in `data/config.json` file. 
Parameters marked with an asterisk (*) cannot be changed in the admin web interface. Check first that these parameters and wifi settings are correct. Other parameters you can easily change later in the web admin. [See also.](https://github.com/Netgalleria/arska-node/wiki/Setting-Arska-Node-(Software))
|Parameter name | Description|
| - | - |
|wifi_ssid | WiFi SSID |
|wifi_password | WiFi password |
|http_password| Admin password id for the web ui , default "arska"|
|pg_host| Arska Server Name and optional port, e.g. arska.netgalleria.fi:8080 |
|pg_cache_age| Max cache age for Arska server queries |
|pg_api_key| API key for Arska Server queries |
|baseload| baseload for inverter measurements|
|energy_meter_type| 0 - none, 1 - Shelly 3 EM, 2 - Fronius Solar API, 3 - SMA Modbus|
|energy_meter_host|energy_meter_host|
|energy_meter_port| valid for SMA Modbus, default 503|
|energy_meter_id|  valid for SMA Modbus, default 3|
|lat, lon| coordinates |
|forecast_loc| Forecast location, e.g. Espoo|
|* timezone_info| Time zone info, for EET: "EET-2EEST,M3.5.0/3,M10.5.0/4", cor CET: "CET-1CEST,M3.5.0/02,M10.5.0/03" |
|* ntp_server| internet NTP time server, default "europe.pool.ntp.org"|
|* price_area| NordPool price area, "FI" for Finland|


![PlatformIO build menu](https://github.com/Netgalleria/arska-node/blob/main/docs/img/platformio-build-menu.png?raw=true)
PlatformIO build menu

### How to install or update a new version (cable connection to the board) 
* After editing config.json, build file system: `Platform / Build Filesystem Image`
* Upload file system: `Platform / Upload Filesystem Image`
* Build and upload new system software (firmware.bin): `General / Upload and Monitor`

If your ESP8266 board has a USB connection, you can upload the built binary file directly via USB cable. Many ESP8266 boards with integrated relay modules, for example, [2-channel module used in the pilot installation](https://www.aliexpress.com/item/1005001908708140.html), do not have a USB port and you need a UART TTL module to connect the USB port of your computer and the ESP8266 board. When you have uploaded Arska Node to the ESP8266 board you can upgrade the software through the OTA web interface and cables are not needed for the upload process.

### Connecting to Arska Node without connection to local wifi
If wifi connection parameters are not defined or existing wifi cannot be connected with a given SSID and password, Arska Node creates its own AP mode wifi for configuration. Connect to that network (name ARSKANODE-483fda77e35d ending with the mac address of the ESP8266 board) and when connected go with your browser to URL `http://192.168.4.1/` for the configuration screen (user id: admin, password: arska). Configure wifi parameters, Wifi SSID, and Wifi password to match your local wifi network. After saving and restarting the ESP8266 should be connected to local Wifi. Check the IP address allocated to your ESP board from  PlatformIO serial monitor or your Wifi router.

Now you can start configuring your Arska Node with your browser at `http://123.123.123.123`. Instead of `123.123.123.123` use the newly allocated IP address for the ESP8266 board, which you can get from your Wifi router or Serial monitor of the ESP8266 board. Make the IP address fixed in your wifi router settings.

[Continue with settings](https://github.com/Netgalleria/arska-node/wiki/Setting-Arska-Node-(Software))

## Updating Arska Node via OTA web interface
When you have Arska Node up and running you can update it with your browser. To make a full update of Arska Node, upload new versions of both `firmware.bin` (program) and `littlefs.bin` (data and config).
*  Restart the controller in "Firmware update mode"
*  Wait and go to http://123.123.123.123/update
* Select firmware to upload `firmware.bin`
* Select File system to upload `littlefs.bin`
* After files are updated, go to  http://123.123.123.123/ and restart the controller in normal mode. 




