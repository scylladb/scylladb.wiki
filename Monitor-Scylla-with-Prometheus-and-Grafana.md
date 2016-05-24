[Prometheus](https://prometheus.io) / [Grafana](http://docs.grafana.org/) is a popular monitoring stack these days.
The following is a quick and dirty instruction on how to set a Prometheus / Grafana monitoring server, and how to connect Scylla to it.

Note this is NOT a production setup. For that you probably need to run all program below as services etc

## Setting Scylla
*I'm using 100.100.100.100 as Scylla node IP example*

### prerequisites
* git 

### collectd_exporter
Unlike other monitoring stacks, like Graphite, Prometheus **pull** metrics from servers.
By default Scylla push metrics in collectd format to the local server. To have Prometheus read the metrics, we will run a local [collectd_exporter](https://github.com/prometheus/collectd_exporter) server on each Scylla node.
collectd_exporter act as collectd server, and expose the metrics as http server for Prometheus.

first, we need the local collectd server to forward metrics to collectd_exporter.
Update `/etc/collectd.d/scylla.conf` as proxy
```
LoadPlugin network
LoadPlugin disk
LoadPlugin interface
LoadPlugin unixsock
LoadPlugin df
<Plugin network>
        Listen "127.0.0.1" "25826"
        Server "127.0.0.1" "65534"
        Forward true
</Plugin>
<Plugin disk>
</Plugin>
<Plugin interface>
</Plugin>
<Plugin "df">
  FSType "xfs"
  IgnoreSelected false
</Plugin>
<Plugin unixsock>
	SocketFile "/var/run/collectd-unixsock"
	SocketPerms "0666"
</Plugin>
```
and restart collectd

```
sudo service collectd restart
```


Second we need to start collectd_exporter

1. download collectd_exporter
```wget https://github.com/prometheus/collectd_exporter/releases/download/0.2.0/collectd_exporter-0.2.0.linux-amd64.tar.gz```

2. extract
```
gunzip collectd_exporter-0.2.0.linux-amd64.tar.gz
tar -xvf collectd_exporter-0.2.0.linux-amd64.tar
```
2. run 
```
./collectd_exporter -collectd.listen-address="0.0.0.0:65534"
```
(source: https://github.com/prometheus/collectd_exporter)

Done. To Validate, direct your browser to the server address, port 9103 path /metrics.
For example: `http://100.100.100.100:9103/metrics`

## Server side
*I'm using 200.200.200.200 as Monitoring server IP example*

### prerequisites
* Docker

### Prometheus 
```vi prometheus.yml```

```
global:
  scrape_interval:     15s # By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
    monitor: 'codelab-monitor'

scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'scylla'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s

    target_groups:
      - targets: ['100.100.100.100:9103']
```
Note the target above, which should include a list of your monitored servers.

* Run ```sudo docker run -v ~/prometheus.yml:/etc/prometheus/prometheus.yml -p 9090:9090 prom/prometheus```

Validate in `http://200.200.200.200:9090/`

### Grafana
* run ```sudo docker run -i -p 3000:3000 grafana/grafana```
* connect to `http://200.200.200.200:3000`

  1. Use `admin` as default login/password
  2. Add Prometheus as data source
  3. Create a new dashboard. You should now be able to create a graph with Scylla metrics. For example, average reactor load across all cores `avg(collectd_reactor_gauge{type="load"})`