## Problem: Scylla metric are not shown on my monitoring tool
You might use [scylla-monitoring](https://github.com/scylladb/scylla-monitoring) or any other monitoring tool. You came to this page because its not working. Here is what you should do.

### Do Scylla generate metrics?
* Login to scylla box, install wireshark 
```sudo yum install wireshark```
* Use tshark (the CLI version) to look for collect metrics:
```sudo tshark -i eth0 -f "dst port 25826"```
* If you see metrics,  Scylla generate metrics, and you can jump to the next step.
* If not, make sure scylla is [configure to send metrics](http://www.scylladb.com/doc/admin/#collectd)

### Do the monitoring server get metrics?
* Login to monitoring box, install wireshark (see above) and run ```sudo tshark -i eth0 -f "dst port 25826"```
* See metrics? the problem might be the monitoring system
  * Does the monitoring server listen for on the right port?
* Do not see metrics? might be one of the following:
  * Firewall between the servers block the metric port
  * Scylla send metric to the wrong IP:port
  * Monitoring IP is not accessible from scylla server










