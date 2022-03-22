* ONEWIRE_DATA_GPIO (13) - yellow
* ESP ONEWIRE_VOLTAGE_GPIO (14) - red
* ESP GND - black.

4.7k ohm pull-up resistor is connected between data and voltage gpios.


Sensors should be bound to the warmest part of the pipeline (outside) so that it gets as hot as possible (may silicon paste and insulation outside could help). Anyway, keep in mind that sensor values will be lower than real water temperature. See mounting example https://www.openheating.org/doc/faschingbauer/thermometers.html