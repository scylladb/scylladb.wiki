To save time and increase the likelihoods of a solution, please follow the following guidelines when reporting a Scylla performance problem.

### Information to include in your mail

### System setup 
The following should allow us to reproduce your benchmark or to get close to it.

* include the complete Scylla setup info, as detailed in [[How to report a Scylla problem]], including OS, scylla version, etc.

* Hardware:
  * how many nodes in Scylla cluster
  * what is the spec of each node (CPU, Disk, RAM, network)
  * how many loaders (stress machine) are you using?
  * what is the spec of each machine?

* Stress
  * what stress software are you using (cassandra-stress, YCSB, other)
  * what are the exact parameter you are using?

check out [scylla benchmark results](http://www.scylladb.com/technology/cassandra-vs-scylla-benchmark-cluster-1/) for an example of the level of details required.

### Real-time metrics
The following should help find out the bottleneck of your deployment. You should take this measurement while the system is under maximum load.
 

#### Scylla metrics
You can read Scylla metrics using [scyllatop](http://www.scylladb.com/2016/03/22/scyllatop/) or use an external monitoring service like [Grafana](https://github.com/scylladb/scylla-grafana-monitoring)

#### Metric to collect: Client

* client side: look for client side CPU using `top`. If the CPU is close to 100%, the bottleneck is the client CPU. In this case, you should add more loaders to stress Scylla.

#### Metric to collect: Server

* Scylla metric: `gauge-load` - If the load is close to 100%, the bottleneck is Scylla CPU. Note that the CPU load using `top` is [not a good metric for Scylla](http://www.scylladb.com/doc/faq/#i-have-an-8-core-server-and-top-shows-scylla-is-using-800-cpu-whats-up-with-that)

`scyllatop *gauge-load`

* `sar -P ALL` to see if one of Scylla core is busier than the others. Use  `perf top -C0` to check the load on one CPU (0 in this example)

* `iostat -x 1` To observe the disk utilization. If the `%util` is close to 100%, the disk might be the bottleneck.

* `sudo perf record --call-graph dwarf -C 0 -F 99 -p $(ps -C scylla -o pid --no-headers) -g sleep 10` collect run time stats. Prerequisite: [install debug info](https://github.com/scylladb/scylla/wiki/How-to-install-scylla-debug-info)

Or run the `sudo ./collect-runtime-info.sh` ([source](https://gist.github.com/tzach/b2cf347a198e63939643a1af910b036e)) which does all of the above, except scyllatop and upload the compressed result to s3. You can also see the results in `./report` dir

(prerequisites: perf)

