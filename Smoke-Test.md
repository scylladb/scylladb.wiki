Check list for a release

1. Passed all unitests
1. Passed all dtests
1. Install rpms on fedora / centos and check:
    1. cassandra-stress is working
    1. nodetool is working
    1. cqlsh is working
1. Start an AWS cluster via the AMI and check:
    1. Check scylla-server and scylla-jmx process start correctly
         1. ps aux|grep -E 'scylla | jmx' to check Scylla and JMX process are started. 
         1. If the instance has >= 8 cpus, you should see (--cpuset 1-7 --smp 7 parameter for scylla. N is the number of cpus - 1.)
    1. Check the number of live nodes equals the number of nodes you started ``` curl --silent -X GET --header "Accept: application/json" "http://`hostname`:10000/gossiper/endpoint/live/";echo ```
    1. nodetool works ``` nodetool info ```, ```nodetool status ```
    1. cassandra-stress ```cassandra-stress write n=100000 -node <ip>```
    1. cqlsh  ```cqlsh <ip> -e "select * from system.local;"```

