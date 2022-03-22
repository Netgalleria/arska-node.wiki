DS18B20 sensors are wired and terminated (see one-wire wiring) and how to enable one-wire https://pinout.xyz/pinout/1_wire. 



`ESP ONEWIRE_DATA_GPIO (13) ----------------          --------          --- ... -----`
                           `|`
                      `4.7k ohm pull-up`
                           `|`
`ESP ONEWIRE_VOLTAGE_GPIO (14)    ----------------  DS18B20 --------  DS18B20 --- ... -----`

`ESP GND    ----------------          --------          --- ... -----`

Sensors should be bound to the warmest part of the pipeline (outside) so that it gets as hot as possible (may silicon paste and insulation outside could help). Anyway, keep in mind that sensor values will be lower than real water temperature. See mounting example https://www.openheating.org/doc/faschingbauer/thermometers.html