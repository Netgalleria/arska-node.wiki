
See [the introduction video](https://youtu.be/MvDFJclwr6A) and its description. 

# Hardware Configuration
With standard configuration, you can control 6 channels:  4 channels connected to integrated GPIO relays and 2 optional wifi relays (Shelly or Tasmota).  With this configuration, you can control for example 12 VDC-controlled AC relays by switching power on and off or you can select between the pre-programmed temperature levels of a heat pump or a floor heating system by simulating a manual away/home switch. 

![lilygo-junction-box](https://user-images.githubusercontent.com/1752838/191096612-b3b9b3fa-6916-463a-9157-74ef50390943.jpg)

This document shows how low-voltage (24 VDC and below in this case) wiring (power to the ESP32 board and external relays) is made inside the junction box containing only low-voltage. ***Always leave mains current installations to a licensed electrician who also selects components that can be used in the mains current installations.***


## Wiring the board and modules
![LilyGo Relay- Arska 24VDC wiring drawio](https://user-images.githubusercontent.com/1752838/194699499-ac56464d-da16-4a74-a724-736955ed0f5e.png)

![LilyGo Relay- Arska 24VDC wiring](https://user-images.githubusercontent.com/1752838/191097727-a67e22ef-5ff0-460a-baa4-25f5dd163181.png)


## Components and Tools used in this sample configuration
### Components
* [LILYGO TTGO T-Relay ESP32 4-channel relay board + T-U2T USB to TTL](https://www.aliexpress.com/item/1005003165143666.html) with integrated relays
* Female jack DC 5.5*2.1mm for connecting a 24 VDC power supply with a male jack [AliExpress](https://www.aliexpress.com/item/4000353876165.html)
* 24V power supply, supplying power to the ESP32 module and pulling external relays
* Electric wires for 24VDC connection (two-color, e.g. red and black)
* Terminal blocks for +24 VDC and GND

### Enclosure for the microcontroller
You can use for example [an electrical connection box](https://www.biltema.fi/en-fi/construction/electrical-installations/electrical-connection-boxes/) (metal would block wifi signals) for the controller and mount first the microcontroller board with spacer screws to a thin plywood or plastic board, which is fixed with screws to the box.
 
Make holes and prepare strain relief (strain relief connector, clamps, cable tie, knots...) for the wires, so that pulling accidentally a wire does not harm the connections. Make sure that there is ventilation/airflow through the box so that the controller (with wifi) does not run too hot, which could shorten its life expectancy.

### Tools
* Soldering iron and soldering tin for pin headers
* Cutters, crimping tools
* Screwdriver(s)
* Drill

Optional tools:
* Multimeter for checking wiring and connections


