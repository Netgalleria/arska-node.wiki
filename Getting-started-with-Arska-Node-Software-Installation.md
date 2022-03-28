The development version of Arska Node does not have binaries for installation, so you need to build and install the application from source code with PlatformimIO IDE which is built on the top Visual Studio Code (Windows, macOS, and Linux versions available). 

Prerequisites - development environment:
* [Visual Studio Code](https://code.visualstudio.com/)
* [PlatformIO installation](https://platformio.org/install/ide?install=vscode)

When the development environment is installed you can clone (Source Control function the left menu bar) Arska Node repository  `git@github.com:Netgalleria/arska-node.git`.
|

The actual source code you can find in file `src/main.cpp`. The basic configuration is done by selecting the right build environment and editing `build_flags` options in `platformio.ini` file. Build process creates a fresh version of `firmware.bin` file. After changing wifi and other required custom parameters in `data/config.json`, you should build filesystem image `littlefs.bin` containing files in `data` folder of PlatformIO. To install and update a version of Arska Node application both files should be uploaded to the microcontroller.

If your ESP8266 development board has a USB connection, you can upload the built binary file directly via USB cable. Many ESP8266 boards with integrated relay modules, for example, [2-channel module used in the pilot installation](https://www.aliexpress.com/item/1005001908708140.html), do not have USB port and you need a UART TTL module with wires [for example](https://www.aliexpress.com/item/4000120687489.html) to connect USB port of your computer and the ESP8266 board. When you have uploaded  Arska Node to the ESP8266 board you can upgrade the software through the OTA web interface and cables are not needed for upload process.

|Parameter name | Description|
| - | - |
|wifi_ssid | WiFi SSID |
|wifi_password | WiFi password |
|| |
|| |
|| |
|| |
|| |
    "http_username": "admin",
    "http_password": "arska!",
    "pg_host": "arska.netgalleria.fi:8080",
    "pg_cache_age": 7200,
    "pg_api_key": "353f55d5-ca07-4d50-a790-2f2079c6e",
    "baseload": 1000,
    "energy_meter_type": 1,
    "energy_meter_host": "admin:password2@192.168.68.105",
    "energy_meter_port": 502,
    "energy_meter_id": 3,
    "lat": 60.27,
    "lon": 24.92,
    "forecast_loc": "Espoo",
    "group_id": 0,
    "node_priority": 1,
    "timezone_info" : "EET-2EEST,M3.5.0/3,M10.5.0/4",
    "ntp_server" : "europe.pool.ntp.org", 
    "price_area" : "FI"
If connection parameters are not defined or existing wifi cannot be connected, Arska Node creates its own AP mode wifi for configuration. Connect to that network (name ARSKANODE-483fda77e35d ending with mac address of the ESP8266 board) and when connected go with your browser to URL http://192.168.4.1/ for configuration screen (userid: admin, password: arska). Configure wifi parameters:  check "Connect to existing wifi network" and edit Wifi SSID  and Wifi password to match your local wifi network. After saving and restarting your ESP8266 should be connected to local Wifi. Check the IP address allocated to your ESP board from  PlatformIO serial monitor or your Wifi router.

Now you can start configuring your Arska Node with your browser at http://123.123.123.123 (use your newly allocated IP address)


