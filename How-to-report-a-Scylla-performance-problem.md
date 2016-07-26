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

#### Metric to look at: Client

* client side: look for client side CPU using `top`. If the CPU is close to 100%, the bottleneck is the client CPU. In this case, you should add more loaders to stress Scylla.

#### Metric to look at: Server

* Scylla metric: `reactor.load` - If the load is close to 100%, the bottleneck is Scylla CPU. Note that the CPU load using `top` is [not a good metric for Scylla](http://www.scylladb.com/doc/faq/#i-have-an-8-core-server-and-top-shows-scylla-is-using-800-cpu-whats-up-with-that)

* `sar -P ALL` to see if one of Scylla core is busier than the others. Use  `perf top -C0` to check the load on one CPU (0 in this example)

* `iostat -x 1` To observe the disk utilization. If the `%util` is close to 100%, the disk might be the bottleneck.

* [quickstats](https://github.com/avikivity/quickstats) is small util which measures the network utilization every 100ms.  If the traffic is close to the effective bandwidth, the network might be the bottleneck

## Advanced information collection

* prerequisites: perf, scylla-debuginfo

To install scylla-debuginfo:

* CentOS `sudo yum install scylla-debuginfo`
* Scylla AMI:
  * update [Scylla repo](http://www.scylladb.com/download/#fndtn-RPM)
  * `sudo yum clean all`
  * `sudo yum install scylla-debuginfo`

Use `perf record` to capture data from one of the CPUs (0 in this example)

```sh
ps -C scylla
  PID TTY          TIME CMD
 1888 ?        00:00:54 scylla
```

(using scylla pid 1888)

```sh
sudo perf record --call-graph dwarf -C 0 -F 99 -p 1888 -g -- sleep 10
sudo perf report --stdio

...
# Children      Self  Command  Shared Object                Symbol                                                                                         
# ........  ........  .......  ...........................  .............................................................................................................................
#
    61.10%     0.52%  scylla   scylla                       [.] reactor::run                                                                                                             
             |
             ---reactor::run
                |          
                |--98.03%-- app_template::run_deprecated
                |          |          
                |           --100.00%-- main
                 --1.97%-- [...]

    59.90%     0.00%  scylla   scylla                       [.] app_template::run_deprecated                                                                                             
             |
             ---app_template::run_deprecated
                |          
                |--94.54%-- main
                 --5.46%-- [...]

    56.63%     0.00%  scylla   scylla                       [.] main                                                                                                                     
             |
             ---main

    39.41%     1.03%  scylla   scylla                       [.] logalloc::tracker::impl::compact_on_idle                                                                                 
             |
             ---logalloc::tracker::impl::compact_on_idle
                reactor::run
                app_template::run_deprecated
                main

    22.20%    21.51%  scylla   scylla                       [.] std::__adjust_heap<__gnu_cxx::__normal_iterator<logalloc::region_impl**, std::vector<logalloc::region_impl*, std::allocat
             |
             ---std::__adjust_heap<__gnu_cxx::__normal_iterator<logalloc::region_impl**, std::vector<logalloc::region_impl*, std::allocator<logalloc::region_impl*> > >, long, logalloc::
                logalloc::tracker::impl::compact_on_idle
                reactor::run
                app_template::run_deprecated
                main

    17.04%     0.52%  scylla   scylla                       [.] reactor::run_tasks           
```

  