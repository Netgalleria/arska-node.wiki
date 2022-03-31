
Telegraf is a plugin-driven server agent for collecting & reporting metrics. Telegraf is required by Arska Server or if you like store statistical data e.g. from energy production and consumption. Telegraf gets metrics from sensors and other data sources through input plugins and forwards them to Arska Server and influxDB analytics database (optional) through output plugins. In addition to standard Telegraf plugins, custom Arska Telegraf input plugins are used.

[InfluxDB](https://www.influxdata.com/) is an open-source time-series database .  Analytics of collected metrics and data is optional. A cloud-based service, e.g. [InfluxDB Cloud](https://www.influxdata.com/products/influxdb-cloud/) is probably the easiest to start with if you like to store and analyze your time series.


## Installing

[Installing Telegraf](https://docs.influxdata.com/telegraf/v1.21/introduction/installation/)

## Configuration
In Linux installation default configuration file is `/etc/telegraf/telegraf.conf` and additional configuration files can be added to directory `/etc/telegraf/telegraf.d`. [Sample configuration you can finds here.](https://github.com/Netgalleria/arska-server/blob/main/settings/telegraf-arska.conf.sample)


### Output plugin to Arska Server
```
[[outputs.http]]
# Output sensor data to Arska Server process (with http server)
  url = "http://127.0.0.1:8080/telegraf"
  data_format = "json"
 ## Additional HTTP headers
[outputs.http.headers]
  #   Should be set manually to "application/json" for json data_format
  #   Content-Type = "text/plain; charset=utf-8"
 	Content-Type = "application/json; charset=utf-8"
```  
### Output plugin to Influxdata.com
The easiest way to start with time-series data is to use a cloud-based service, e.g. [influxdata](https://www.influxdata.com/), where you can open a free account and create a bucket for your data.
```
[[outputs.influxdb_v2]]
  urls = ["https://europe-west1-1.gcp.cloud2.influxdata.com"]
  json_timestamp_units = "1ns"
  ## Token for authentication. 
  token = "your-authentication-token-comes-here"
  ## Organization is the name of the organization you wish to write to; must exist.
  organization = "your@domain.com"

  ## Destination bucket to write into. Create this one manually
  bucket = "arska"

```
### Market and forecast data required by Arska Server 

[Input plugin code for day-ahead prices from EntsoE](https://github.com/Netgalleria/arska-server/blob/main/entsoe_telegraf_pl.py)

[Input plugin code for energy forecast from BCDC-energia](https://github.com/Netgalleria/arska-server/blob/main/bcdc_telegraf_pl.py)  Only for selected locations in Finland.

Add the following plugin configuration to Telegraf config files (check paths):
```
[[inputs.exec]]
# Fetch energy spot prices (Entsoe) and solar forecast (BCDC Energia)
  	commands = [ "/usr/bin/python3 /home/pi/arska-server/bcdc_telegraf_pl.py" ,"/usr/bin/python3 /home/pi/arska-server/entsoe_telegraf_pl.py"]
  	timeout = "30s"
# get update once in 4 hours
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
## Read energy from Shelly 3em with a Python script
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
# Put your inverter ip address here, 502 is default port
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




