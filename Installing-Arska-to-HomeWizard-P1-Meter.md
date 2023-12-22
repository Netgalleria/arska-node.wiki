
**Please note that according to the license of the (Arska) software there is no warranty or liability. It is possible to damage the device, and even if you take a backup restoring the original software may not work. The installation was done to device model HWE-P1-C1 (P1 Dongle V0.7)** 

* Open the case with your fingers or carefully, e.g. using a screwdriver.

![20231222_123941](https://github.com/Netgalleria/arska-node/assets/1752838/9c21868b-2da1-4b8a-b76a-c14308dea9cf)


### Flashing with Voltlink Adapter 

![20231222_125526](https://github.com/Netgalleria/arska-node/assets/1752838/9173d21c-7976-4aff-8b0c-3ae26f22fc42)



Connecting with [VoltLink serial adapter programmer](https://www.tindie.com/products/voltlog/voltlink-cp2102n-usb-serial-adapter-programmer/)  was straightforward. The biggest challenge in the beginning was to properly connect the 5 signal wires to the contact pads on the PCB, because I didn't have a clamp designed for that. Something like [this](https://www.aliexpress.com/item/1005006141500626.html) (2.54mm Single row 5P) could have helped.

```
HWE-P1-C1     VoltLink CP2102N 
GND ----------- GND
IO0 ----------- IO0
RXD ----------- TX
TXD ----------- RX
EN  ----------- EN

```

![20231222_202056](https://github.com/Netgalleria/arska-node/assets/1752838/940b4795-a42f-4db5-b20d-15af568af857)


* Before upload, I backed up the original software program from the device to my computer. Recovery seemed to work too but the meter had to be paired and defined again in the application.
```
#backup, —port parameters depends you computer OS, adapter etc
esptool.py --port /dev/port_id --baud 115200 read_flash 0 0x800000 homewizardp1backup.bin
#recovery
esptool.py --port /dev/port_id --baud 115200 write_flash 0 homewizardp1backup.bin
```

* The installation was done from [Arska installation page](https://iot.netgalleria.fi/arska-install/) using the standard installation package (v 1.1 beta). 

_Arska software does not support the push button and LEDs of the device._





