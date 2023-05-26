# Energy Meter and Inverter configuration Shelly 3EM, HAN P1 SMA Modbus, Fronius Solar API
Arska can read imported and exported energy information from a smart meter. Shelly 3EM and HomeWizard Wi-Fi P1 Meter (HWE-P1-G1) are currently supported. 
## Imported and exported energy metrics from Shelly 3EM
 Shelly 3EM is a separate energy monitor metering you exported and imported energy. To read grid data from Shelly 3EM energy meter it should be connected to the local wifi. More information you can find in Shelly's documentation. Leave installation of the meter to the main current to certified electrician professionals. 

Check that Shelly gets a fixed IP address. Use Shelly configuration or get a fixed IP address from your wifi router. 

![Shelly 3EM 3 Phase Energy Meter and Contactor Control, Image: https://shop.shelly.cloud/](https://github.com/Netgalleria/arska-node/blob/main/docs/img/Shelly-3EM-Photo-by-Shelly.JPG?raw=true)
Shelly 3EM 3 Phase Energy Meter and Contactor Control, Image: https://shop.shelly.cloud/

### Shelly 3EM configuration

* Set NTP time server, e.g. time.google.com
* Set password (RESTRICT LOGIN)
*

### Arska configuration
* Energy Meter: ´Shelly 3EM´
* Host: ´admin:password@192.168.1.2´ (use password and IP address of Shelly installed), if you do not use a password (not recommended) enter the IP address of Shelly only.
* Port: 80

## Imported and exported energy metrics from a smart meter with HAN P1 port

[HomeWizard Wi-Fi P1 Meter (HWE-P1-G1)](https://www.homewizard.com/shop/wi-fi-p1-meter/) is a wifi-enabled connector module plugged into a modern smart energy meter (installed by your grid company) with a compatible P1 port. Tested with Aidon 7534 (Helen Sähköverkko), HWE-P1-G1 firmware version 4.14. More infomation by Helen Sähköverkko: 
* [EN - RJ12 HAN Interface Feature Description](https://www.helensahkoverkko.fi/globalassets/hsv/dokumentit/aidonfd_-rj12_han-liitin.pdf) 
* [FI - Helen RJ12 HAN-rajapinta - Toiminnallinen kuvaus](https://www.helensahkoverkko.fi/globalassets/hsv/dokumentit/aidon-rj12-han-fin.pdf)

![HWE-P1-G1-AIdon](https://user-images.githubusercontent.com/1752838/216784865-327bdf1a-fc29-467c-bf63-25b187139dd5.jpg)

### HWE-P1-G1
Install the meter according to the manufacturer's [instructions](https://helpdesk.homewizard.com/en/articles/5936058-how-to-install-the-wi-fi-p1-meter). You may need to use an additional external power source before the device software is updated to the latest version.



### Arska configuration
* Energy Meter: ´HAN P1 telegram´
* Host: ´192.168.1.2´ (IP address of the HWE-P1-G1 device. Check from your wifi router.)

## SMA Inverter with Modbus TCP interface
To read production data from an SMA inverter and Arska should be connected (WLAN recommended or Wifi). Arska reads production data with Modbus TCP from Ethernet or Wifi of the inverter:
### On the SMA inverter enable Modbus TCP
#### External Communications / Ethernet / Modbus:
* Unit Id: 3 (default 3)
* P-settings at input 2: On

#### External Communications / Ethernet / TCP server
* Activated: Yes
* Port: (default 502)

### Arska configuration
* Energy Meter: SMA Modbus TCP
* Host: IP address of the inverter (wifi/WLAN), just numbers and dots
* Port: 502 (should match inverter settings)
* Unit Id: 3 (should match inverter settings)
* Baseload (W): Estimated base consumption. For example, if baseload is 1000W and production is 3000W, "extra production" available is 2000W

Tested with STP8.0-3AV-40 (Sunny Tripower 8.0).


## Fronius Solar API 
Solar power production values energy (cumulated) and current power can be read from a Fronius inverter (Solar API).  To read production data from Fronius Solar API inverter and Arska should be connected (WLAN/Wifi). Arska reads production data with an HTTP/JSON queries

### Arska configuration
* Energy Meter: Fronius Solar API
* Host: IP address of the inverter (wifi/WLAN), just numbers and dots
* Port: 80 (should match inverter settings)
* Baseload (W): Estimated base consumption. For example, if baseload is 1000 W and production is 3000 W, "excess production" available is 2000 W


Tested with FRONIUS Eco 27.0-3-S.