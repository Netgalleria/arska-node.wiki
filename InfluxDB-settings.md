# How setup InfluxDB reporting to InfluxData.com cloud
InfluxDB is an open-source time series database developed by the company InfluxData. With this very brief introduction, you get an idea of how to get started with InfluxData reporting in the InfluxData cloud, which offers free accounts with limited functionality (30 days retention, limited data). You can also use another InfluxDB instance or set up your own InfluxDB service.  

- Go to [InfluxData](https://cloud2.influxdata.com/signup) and sign up for an account for you.
- Login with your new account
- Create a new bucket named **arska** (Buckets / + Create bucket)
- Create a new API token that has full access to the newly created bucket **arska** (API tokens / Generate API token). Copy the API token to the clipboard / save it to a file and then to Arska settings.
- Go to `InfluxDb Server` section at the end of Arska services definition page. Fill in all four parameters:


| Parameter | Description|
| ------------- |---|
| Server URL |Server address, e.g. https://europe-west1-1.gcp.cloud2.influxdata.com, check from the organization settings, should be the same with beginning of the url in your browser | 
| Token| Your newly created access token, very long string| 
| Org | Your account name (typically email) | 
| Bucket | **`arska`** . Your newly created bucket name. Could be something else than `arska`, but in this case, the example graph definitions must be modified. | 

![Get account/organization name and serverl url from the Settings page.](https://user-images.githubusercontent.com/1752838/204087595-f148f388-0d24-432f-8478-21e9ad6fbcd7.png)

- Open  [the dashboard definition file arska_graphs.json](https://raw.githubusercontent.com/Netgalleria/arska-node/main/docs/influxdb/arska_graphs.json), copy content to the clipboard, and past it as a new dashboard _Arska Graphs_.   ( Dashboards / + Create dashboard / Import dashboard / Paste JSON) 

Now you should have the first dashboard with graph panels. Arska updates values once per hour (in the beginning an hour) so it would take a while before you have visible time series.

## InfluxDB time series updated by Arska

| measurement | field| time|description |
|-------------|------|-----|------------|
| `period_price`|  `price` | middle of the period| day-ahead price of the period |
| `period_avg`| `sellingWh`| middle of the period | net sales during the period in kWh, negative if net purchase|
| `period_avg`| `ch1`, `ch2`, ...| middle of the period  | channel utilization, between 0 and 1, 0 indicates that channel has been down whole period, 1 that up | 
| `sensors`| `sensor1`, `sensor2`, ...| measurement time, in beginning of period| temperature sensor values, if installed | 
| `sensors`| `uptime` |measurement time, at the beginning of period | debug info tells seconds since the last restart of the device| 

All measurements have a tag `device` that is a unique identifier of the device. So, you can insert measurements to one bucket from multiple devices and separate devices in the queries based on the `device` tag.



This preliminary article will be updated with more detailed info.


