The development version of Arska Node does not have binaries for installation, so you need to build and install the application from source code with PlatformimIO IDE which is built on the top Visual Studio Code (Windows, macOS, and Linux versions available). 

Prerequisites - development environment:
* [Visual Studio Code](https://code.visualstudio.com/)
* [PlatformIO installation](https://platformio.org/install/ide?install=vscode)

When the development environment is installed you can clone (Source Control function the left menu bar) Arska Node repository  `git@github.com:Netgalleria/arska-node.git`.

The actual source code you can find in file `src/main.cpp`. The basic configuration is done by selecting right build environment and editing `build_flags` options in `platformio.ini` file.

If your ESP8266 development board has a USB connection, you can upload the build binary file directly via USB cable. Many ESP8266 boards with integrated relay modules, for example, [2-channel module used in the pilot installation](https://www.aliexpress.com/item/1005001908708140.html), do not have USB port and you need a UART TTL module with wires [for example](https://www.aliexpress.com/item/4000120687489.html) to connect USB port of your computer and the ESP8266 board. When you have uploaded  Arska Node to the ESP8266 board you can upgrade the software through OTA web interface and cables are not needed for upload process.

After successful installation Arska Node tries to connect an existing wifi network if defined with build_flags -DINIT_WIFI_SSID='"YOUR WIFI NAME"' -DINIT_WIFI_PASSWORD='"YOURWIFIPASSWORD"'. 

If connection parameters are not defined or existing wifi cannot be connected, Arska Node creates its own AP mode wifi for configuration. Connect to that network (name ARSKANODE-483fda77e35d ending with mac address of the ESP8266 board) and when connected go with your browser to URL http://192.168.4.1/ for configuration screen (userid: admin, password: arska). Configure wifi parameters:  check "Connect to existing wifi network" and edit Wifi SSID  and Wifi password to match your local wifi network. After saving and restarting your ESP8266 should be connected to local Wifi. Check the IP address allocated to your ESP board from  PlatformIO serial monitor or your Wifi router.

Now you can start configuring your Arska Node with your browser at http://123.123.123.123 (use your newly allocated IP address)


