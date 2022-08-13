# How setup InfluxDB reporting in InfluxData cloud
InfluxDB is an open-source time series database developed by the company InfluxData. With this very brief introduction, you get an idea of how to get started with InfluxData reporting in the InfluxData cloud, which offers free accounts with limited functionality (30 days retention, limited data). You can also use another InfluxDB instance or set up your own InfluxDB service.  

- Go to [InfluxData](https://cloud2.influxdata.com/signup) and sign up for an account for you.
- Login with your new account
- Create a new bucket named **arska** (Buckets / + Create bucket)
- Create a new API token that has full access to the newly created bucket **arska** (API tokens / Generate API token). Copy the API token to the clipboard / save it to a file and then to Arska settings.
- Go to `InfluxDb Server` section at the end of Arska services definition page. Fill in all four parameters:

| Parameter | Description|
| ------------- |---|
| Server URL |Server address, e.g. https://europe-west1-1.gcp.cloud2.influxdata.com | 
| Token| Your new created access token, a long string with | 
| Org | Your account name (typically email) | 
| Bucket | **`arska`** . Your newly created bucket name. Could be something else than `arska`, but in this case, the example graph definitions must be modified. | 

- Open  [the dashboard definition file arska_graphs.json](https://raw.githubusercontent.com/Netgalleria/arska-node/main/docs/influxdb/arska_graphs.json), copy content to the clipboard, and past it as a new dashboard _Arska Graphs_.   ( Dashboards / + Create dashboard / Import dashboard / Paste JSON) 

Now you should have the first dashboard with graph panels. Arska updates values once per hour (in the beginning of hours) so it would take a while before you have visible time series.

This preliminary article will be updated with more detailed info.


