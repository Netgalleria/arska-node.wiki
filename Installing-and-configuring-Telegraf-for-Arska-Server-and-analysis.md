Telegraf is a plugin-driven server agent for collecting & reporting metrics. Telegraf is required by Arska Server or if you like store statistical data e.g. from energy production and consumption.

## Installing

[Installing Telegraf](https://docs.influxdata.com/telegraf/v1.21/introduction/installation/)

## Configuration
In Linux installation default configuration file is `/etc/telegraf/telegraf.conf` and additional configuration files can be added to directory `/etc/telegraf/telegraf.d`.


### Output plugin to Arska Server

### Output plugin to Influxdata.com
The easiest way to start with time-series data is to use a cloud-based service, e.g. [influxdata](https://www.influxdata.com/), where you can open a free account and create a ** bucket ** for your data.


### Market and forecast data required by Arska Server 

[Input plugin code for day-ahead prices from EntsoE](https://github.com/Netgalleria/arska-server/blob/main/entsoe_telegraf_pl.py)

[Input plugin code for energy forecast from BCDC-energia](https://github.com/Netgalleria/arska-server/blob/main/bcdc_telegraf_pl.py)  Only for selected locations in Finland.

Add following plugin configuration to Telegraf config files (check paths):
```
[[inputs.exec]]
# Fetch energy spot prices (Entsoe) and solar forecast (BCDC Energia)
  	commands = [ "/usr/bin/python3 /home/pi/arska-server/bcdc_telegraf_pl.py" ,"/usr/bin/python3 /home/pi/arska-server/entsoe_telegraf_pl.py"]
  	timeout = "30s"
	interval = "4h"
  	data_format = "influx"
  	precision = "0s"
```

### Some input plugins for energy metrics
Following plugins are not required by Arska Server, but you can use them to update metrics to influxDB.
#### Read incoming/outgoing energy from Shelly 3EM energy meter

[Code of the plugin you can find in Arska Server repository](https://github.com/Netgalleria/arska-server/blob/main/shelly_telegraf_pl.py)

Telegraf configuration (check plugin path):
```
[[inputs.exec]]
## Read energy from Shelly 3em ith a Python script
 	commands = [ "/usr/bin/python3 /home/pi/arska-server/shelly_telegraf_pl.py"]
  	timeout = "30s"
  	interval = "60s"
  	data_format = "influx"
  	precision = "0s"

```

#### SMA Modbus input plugin
Reads current power and cumulative day energy from SMA inverter. Check variables controller and slave_id. Modbus TCP service must be enabled on your inverter. 

``` 
[[inputs.modbus]]
name = "sma_production"
controller = "tcp://192.168.254.3:502"
slave_id = 3 
transmission_mode = "TCP"
configuration_type = "register"
debug_connection = true

holding_registers = [
    { name = "dayenergy", byte_order = "ABCD", data_type = "FIXED", scale=1.0,  address = [30535,30536]},
    { name = "power", byte_order = "ABCD", data_type = "UFIXED", scale=1.0,  address = [30775,30776]}
  ]
```




