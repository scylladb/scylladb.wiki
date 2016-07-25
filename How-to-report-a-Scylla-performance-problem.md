To save time and increase the likelihoods of a solution, please follow the following guides lines when reporting a Scylla performance problem.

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

* `sar -P ALL` to see if one of Scylla core is busier than the others

* `iostat -x 1` To observe the disk utilization. If the `%util` is close to 100%, the disk might be the bottleneck.

* [quickstats](https://github.com/avikivity/quickstats) is small util which measures the network utilization every 100ms.  If the traffic is close to the effective bandwidth, the network might be the bottleneck

## Advance information collection
Use `perf record` to capture data from one of the cpu (0 in this example)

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

    33.45%     0.00%  scylla   [kernel.kallsyms]   [k] system_call_fastpath               
             |
             ---system_call_fastpath
                |          
                |--91.49%-- __libc_send
                |          |          
                |          |--40.54%-- 0x5a15d6
                |          |          0x5a175a
                |          |          0x5a0ee8
                |          |          0x5a0f9a
                |          |          0x58d88d
                |          |          0x53398b
                |          |          0x4ecee9
                |          |          0x4d1bf5
                |          |          0x501726
                |          |          0x57779d
                |          |          0x47247a
                |          |          __libc_start_main
                |          |          0x4d0a45
                |          |          
                |          |--4.05%-- 0x21a8000
                |          |          
                |          |--4.05%-- 0x1
                |          |          
                |          |--2.70%-- 0x6000008f00b0
                |          |          
                |          |--2.70%-- 0x4ecee9
                |          |          0x4d1bf5
                |          |          0x501726
                |          |          0x57779d
                |          |          0x47247a
                |          |          __libc_start_main
                |          |          0x4d0a45
                |          |          
 
```

  