# Energy Meter Configuration 
Arska can read imported and exported energy information from HAN P1 enabled smart meters (installed by your grid company) or from a separately installed Shelly 3EM energy meter. Read also how to [configure Arska energy meter settings](Settings#grid-energy-metering)
 

## Energy metering with a HAN P1 Serial Adapter 
A direct connection to the energy meter via the adapter enables almost real-time monitoring of your electricity consumption. The meter sends measurement data at least once every 10 seconds. This requires that the meter installed by the network company has a HAN P1 port. In Finland, the installation of meters began in 2022, and in the coming years all meters will be replaced with new meters. If you have a meter with a HAN P1 port, you must request activation of the port from your grid company's customer service before you can use it.
### HAN P1 TO LILYGO ADAPTER
![image](https://github.com/Netgalleria/arska-node/assets/1752838/fb90fa21-e820-4093-8f23-6d26887db161)

[Han P1 to LilyGo adapter](https://robomaa.fi/index.php?route=product/product&product_id=8874) is plugged to the extension port of [LilyGo T-relay ESP32-S3 6-way relay board](https://robomaa.fi/index.php?route=product/product&product_id=8873).

[See how to install and configure the adapter (Youtube)](https://www.youtube.com/watch?v=tg8wLuIKFNg)

### UEXT HAN P1 Serial Adapter 
![20231212_095106olimex-han400](https://github.com/Netgalleria/arska-node/assets/1752838/a179e25a-c8c7-4704-9630-e471b02bd8f3)



The serial adapter package includes cables for a energy meter with a HAN P1 port (RJ12 connection) and ESP32 boards (Olimex) with an UEXT interface. If your ESP32 device is not equipped with UEXT interface you can connect your MCU to the adapter with 3 wires: GND, 3.3V and RXD (io gpio). You can buy an adapter from [Robomaa.com Oy](https://robomaa.fi/han-p1-to-serial-uext-adapter).
![image](https://github.com/Netgalleria/arska-node/assets/1752838/a2e4bd28-4b5c-45f6-ae76-75203d2adf4f)



### Arska configuration
* Energy Meter: `HAN P1 Serial`
* GPIO (RXD): `36` (GPIO number of connected IO pin. Depends on your hardware, e.g. 36 for Olimex boards with UEXT connection.)



## Energy metering with Shelly 3EM
Shelly 3EM is a separate energy monitor metering you exported and imported energy. To read grid data from Shelly 3EM energy meter it should be connected to the local wifi. More information you can find in Shelly's documentation. Leave installation of the meter to the main current to certified electrician professionals. 

Check that Shelly gets a fixed IP address. Use Shelly configuration or get a fixed IP address from your wifi router. 

![Shelly 3EM 3 Phase Energy Meter and Contactor Control, Image: https://shop.shelly.cloud/](https://github.com/Netgalleria/arska-node/blob/main/docs/img/Shelly-3EM-Photo-by-Shelly.JPG?raw=true)
Shelly 3EM 3 Phase Energy Meter and Contactor Control, Image: https://shop.shelly.cloud/

### Shelly 3EM configuration

* Set NTP time server, e.g. time.google.com
* Set password (RESTRICT LOGIN)


### Arska configuration
* Energy Meter: `Shelly 3EM`
* Host: ´admin:password@192.168.1.2´ (use password and IP address of Shelly installed), if you do not use a password (not recommended) enter the IP address of Shelly only.
* Port: 80


## Energy metering from a smart meter with HAN P1 port via HomeWizard proxy

_From version 1.3 version Arska with a serial HAN P1 connection can also function as a HAN P1 proxy. I exposes URL endpoint
/api/v1/telegram (equal to HomeWizard) which can be read from another Arska device with `HAN P1 Proxy` type._

[HomeWizard Wi-Fi P1 Meter (HWE-P1-G1)](https://www.homewizard.com/shop/wi-fi-p1-meter/) is a wifi-enabled connector module plugged into a modern smart energy meter (installed by your grid company) with a compatible P1 port. Tested with Aidon 7534 (Helen Sähköverkko), HWE-P1-G1 firmware version 4.14. More information by Helen Sähköverkko: 
* [EN - RJ12 HAN Interface Feature Description](https://www.helensahkoverkko.fi/globalassets/hsv/dokumentit/aidonfd_-rj12_han-liitin.pdf) 
* [FI - Helen RJ12 HAN-rajapinta - Toiminnallinen kuvaus](https://www.helensahkoverkko.fi/globalassets/hsv/dokumentit/aidon-rj12-han-fin.pdf)

![HWE-P1-G1-AIdon](https://user-images.githubusercontent.com/1752838/216784865-327bdf1a-fc29-467c-bf63-25b187139dd5.jpg)

### HWE-P1-G1
Install the meter according to the manufacturer's [instructions](https://helpdesk.homewizard.com/en/articles/5936058-how-to-install-the-wi-fi-p1-meter). You may need to use an additional external power source before the device software is updated to the latest version.


### Arska configuration
* Energy Meter: `HAN P1 Proxy`
* Host: `192.168.1.2` (IP address of the HWE-P1-G1 device. Check from your wifi router.)

