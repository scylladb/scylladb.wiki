## Using [Grafana/Prometheus](https://github.com/scylladb/scylla-grafana-monitoring) monitoring tool

### Problem: All of Grafana chart shows error (!) sign
The problem is probably the connection to Prometheus. On the monitoring server:

1. check prometheus is running with `sudo docker ps`. 
If its not running is probably a mistake in the prometheus.yml file
2. if it is running, go to "Data Source" in the Grafana GUI, choose prometheus and click Test Connection.

### Problem: Grafana shows Dead nodes, but Scylla nodes are running
prometheus fail to fetch metrics from Scylla servers.

* Go to `scylla-server-ip:9103/metrics` to validate scylla is exporting metrics.
Where scylla-server-ip is the same as used in prometheus.yml

* If you do not see metrics, collectd_exporter is not running on the Scylla server. Follow the instructions to run it [as a service](https://github.com/scylladb/scylla/wiki/Monitor-Scylla-with-Prometheus-and-Grafana#running-collectd_exporter-as-a-service)

### Problem: Grafana dashboard shows all nodes are alive, but no metrics are visible
This means prometheus can read metrics from scylla server, just not Scylla metrics.
To validate its the case go to `scylla-server-ip:9103/metrics` and look for scylla metrics. If you only see go_ and http_ metrics, the Scylla metrics are not forwarded to collectd_exporter

This can be result of a few reasons:

1. Scylla is not running, or not exporting metrics to collectd. run `scyllatop *sla*` to check it. If you see metrics, its not the case.

2. collectd does not export metrics to collectd_exporter. Make sure to update `/etc/collectd.d/scylla.conf` and **restart** collectd service as [explained here](https://github.com/scylladb/scylla/wiki/Monitor-Scylla-with-Prometheus-and-Grafana#collectd_exporter)
3. collectd_exporter does not listen on port 65534. Make sure to include the `-collectd.listen-address=0.0.0.0:65534` parameter to collectd_exporter command 

### Most of Scylla metrics are visibale on Grafana, but not Disk and Interface (network) metrics
These metrics are not coming from Scylla, rather from collectd plugin. The reasone is probably that Grafana is looking for the wrong disk or interface name. To bypass, just edit the name on Grafana. 

## Using Scylla collectd metrics directly

### Problem: Scylla metric are not shown on my monitoring tool
You might use [scylla-monitoring](https://github.com/scylladb/scylla-monitoring) or any other monitoring tool. You came to this page because its not working. Here is what you should do.

#### Do Scylla generate metrics?
* Login to scylla box, install wireshark 
```sudo yum install wireshark```
* Use tshark (the CLI version) to look for collect metrics:
```sudo tshark -i eth0 -f "dst port 25826"```
* If you see metrics,  Scylla generate metrics, and you can jump to the next step.
* If not, make sure scylla is [configure to send metrics](http://www.scylladb.com/doc/admin/#collectd)

#### Do the monitoring server get metrics?
* Login to monitoring box, install wireshark (see above) and run ```sudo tshark -i eth0 -f "dst port 25826"```
* See metrics? the problem might be the monitoring system
  * Does the monitoring server listen for on the right port?
* Do not see metrics? might be one of the following:
  * Firewall between the servers block the metric port
  * Scylla send metric to the wrong IP:port
  * Monitoring IP is not accessible from scylla server










