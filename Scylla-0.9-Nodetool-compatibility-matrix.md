# Scylla 0.9 Nodetool Compatibility Matrix

* NA - Not Available in Scylla
* NC - Available, not compatible with Apache Cassandra 

Scylla with unmodified Cassandra 2.1.8 nodetool.
However, some of the operations are not supported, or partially supported.

## Nodetool generic options

All options are supported:
```
( -h | --host ) <host name> | <ip address>
( -p | --port ) <port number>
( -pw | --password ) <password >
( -u | --username ) <user name>
( -pwf <passwordFilePath | --password-file <passwordFilePath> )
```

## Nodetool Monitoring

Operation which are not listed below are currently not available

| Operation | Option | Scylla Support | Comments
|-----------|--------|----------------|----------
| Info      |        | Yes | JVM level parameters, like uptime are from the Java proxy, not Scylla process.
| | tokens | NA
| cfhistograms | | Yes
| cfstats | | Yes
| cleanup | | Yes
| clearsnapshot | | Yes
| compact | | Yes
| compactionhistory | | Yes
| compactionstats | | Yes
| decommission | | Yes
| flush | | Yes
| help | | Yes
| info | | Yes
| netstat | | Yes
| rebuild | | Yes
| refresh | | Yes
| removenode | | Yes
| repair | | Yes
| ring | | Yes
| snapshot | | Yes
| status | | Yes
| tpstats | | Yes
| upgradesstables | | Yes
 
Options which are not mentioned are available.

