[KairosDB](https://github.com/kairosdb/kairosdb) is a TS DB on top of Cassandra.

The following will allow you to run KairosDB

### prerequisites
install and run Cassandra.

### KairosDB
1. download the [rpm](https://github.com/kairosdb/kairosdb/releases/download/v0.9.4/kairosdb-0.9.4-6.rpm)
1. install
  ```
  sudo rpm -ivh ~/Downloads/kairosdb-0.9.4-6.rpm
  ```

1. KairosDB can work with different data stores, you need to config it to C*
  ```
  sudo vi ./opt/kairosdb/conf/kairosdb.properties
  ```
  change 
  ```
  kairosdb.service.datastore=org.kairosdb.datastore.cassandra.CassandraModule
  ```
  [source](http://kairosdb.github.io/kairosdocs/GettingStarted.html#using-with-cassandra)

1. restart the service to apply the parameters
  ```
  sudo systemctl restart kairosdb
  ```

### Work 
insert data via telnet API:
```
echo "put test_metric 1419950350 19 host=A" nc -w localhost 4242
```
to get current time
```
date +%s
```

Watch the data:
http://localhost:8080/