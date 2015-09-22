### To start a cluster

1. Step 1: Choose an Amazon Machine Image (AMI) 
    1.  My AMI (select AMI), 
1. Step 2: Choose an Instance Type
    1. Select m4.xlarge or higher, 
1. Step 3: Configure Instance Details  
    1.  Number of instances : 3
    1.  Advanced Details, User data   
`    --clustername sl`  
`    --totalnodes 3`  
`    --version community`  
1. Step 4: Add Storage
    1. Add New Volumne: /dev/sdb
    1. Add New Volumne: /dev/sdc
1. Step 5: Modify security group
    1. Open port 9042 (for cql)
    1. Open port 10000 (for http api)
    1. Open port 7000 (for inter-node communication)
    1. Open port 7199 (make cassandra-stress fail on JMX quickly, otherwise you will see a long delay before benchmark starts)
    1. Open port 40882 (for JMX communication)




### Some helpful cmds
* To check what nodes are live, you can run this cmd on all the nodes

```
curl --silent -X GET --header "Accept: application/json" "http://`hostname`:10000/gossiper/endpoint/live/";echo
```

* To check important node config

```
sudo cat /var/lib/scylla/conf/scylla.yaml|grep -E 'seeds|rpc_address|listen_address|cluster_name'|grep -v "#"|sort
```

* To get the tokens of the cluster

```
curl --silent -X GET --header "Accept: application/json" "http://`hostname`:10000/storage_service/tokens";echo
```

* To check if there is any cql (port 9042) or cql traffic (9160)

`sudo  tshark -i eth0 -f "tcp and (port 9042 or port 9160)"`

* To start / stop scylla server
```
sudo systemctl  start  scylla-server

sudo systemctl  stop  scylla-server

sudo systemctl  status  scylla-server

```

* To clear up data

If you installed scylla using rpm

```sudo rm -rf  /var/lib/scylla/{commitlog,data} ;sudo -u scylla mkdir /var/lib/scylla/{commitlog,data}; sudo find /var/lib/scylla```

If you are using the ami which mount scylla data under /data directory

```sudo chown scylla.scylla /data; sudo rm -rf /data/{commitlog,data}; sudo -u scylla mkdir /data/{commitlog,data}; sudo find /data```

Note there might a .lock find under commitlog or data directory which will prevent scylla boots up.

* A script to run cassandra-stress against all your node and monitor

```
IPS="127.0.0.1 127.0.0.2 127.0.0.3"
IPS="172.30.0.145 172.30.0.146 172.30.0.147"
export IPS
rm -f perf.write.log.*
for IP in $IPS;do
    echo === start cassandra-stress against $IP ===
    cassandra-stress write duration=1m no-warmup -mode simplenative cql3 -rate threads=10 -node $IP -log file=perf.write.log.$IP >perf.write.log.${IP}.err 2>&1 &
    sleep 5
done

get_output() {
    echo "=================================  node status: $IPS"
    for IP in $IPS; do
        curl --silent -X GET --header "Accept: application/json" "http://${IP}:10000/gossiper/endpoint/live/";echo
    done;
    echo "=================================  perf status"
    echo "type,      total ops,    op/s,    pk/s,   row/s,    mean,     med,     .95,     .99,    .999,     max,   time,   stderr, errors,  gc: #,  max ms,  sum ms,  sdv ms,      mb"
    tail -n 3 perf.write.log.*
}
export -f get_output
watch -n 1 get_output

cat perf.write.log.*|grep 'op rate'
pkill java

exit 0
```


### To build an ami

1. under the same root directory from  scylladb repos
    1. clone scylla (and all its sub projects)
    1. clone scylla-jmx
    1. clone cassandra with an appropriate branch
1. cd scylla
1. copy dist/ami/variables.json.example dist/ami/variables.json
1. edit dist/ami/variables.json and fill in the appropriate info 
1. ./dist/ami/build_ami.sh