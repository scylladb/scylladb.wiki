Connecting Scylla to an external collectd server
```
scylla --collectd=1 --collectd-address=127.0.0.1:25826
```

If you do not have a collectd server in place, we recommend using [scylla-monitoring](https://github.com/scylladb/), a collection of monitoring tools, wrapped in docker containers and tested with scylla. 


