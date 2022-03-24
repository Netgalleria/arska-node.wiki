Currently, one DS18B20 temperature sensor is supported per one Arska Node device. The sensor is optional but needed if you want to have multiple target temperature levels depending on conditions. For example, a water heater temperature target could be 90°C, when there is extra solar power, 60 °C when cheap electricity is available and 45°C otherwise. The sensor must be in contact with the boiler, hot water pipeline, or another object you are measuring.

* ONEWIRE_DATA_GPIO (13) - yellow
* ESP ONEWIRE_VOLTAGE_GPIO (14) - red
* ESP GND - black.

4.7k ohm pull-up resistor is connected between data and voltage gpios.


Sensors should be bound to the warmest part of the pipeline (outside) so that it gets as hot as possible (may silicon paste and insulation outside could help). Anyway, keep in mind that sensor values will be lower than real water temperature. See mounting example https://www.openheating.org/doc/faschingbauer/thermometers.html

Getting DS18B20:
* [Aliexpress, many sellers](https://www.aliexpress.com/item/32827810300.html)
* [Partco](https://www.partco.fi/fi/search?search_query=DS18B20)

