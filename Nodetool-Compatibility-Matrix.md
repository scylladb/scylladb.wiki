# Scylla Nodetool Compatibility Matrix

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

| Operation | Option | Scylla Support | From Version |Comments
|-----------|--------|----------------|--------------|----------
|tpstats||Y|0.11||
|info||Y|0.11||
|cfhistograms||Y|0.11||
|cfstats||Y|0.11||
|clearsnapshot||Y|||
|compact||Y|0.14||
|decommission||Y|0.14||
|describecluster||Y|0.11||
|describering||Y|0.11||
|disablegossip||Y|0.11||
|disablethrift||Y|0.11||
|enablegossip||Y|0.11||
|enablethrift||Y|0.11||
|flush||Y|0.11||
|getendpoints||Y|0.13||
|gossipinfo||Y|0.13||
|help||Y|||
|move||Y|0.14||
|netstats||Y|0.11||
|proxyhistograms||Y|0.13||
|refresh||Y|||
|repair||Y|0.11||
|ring||Y|0.11||
|status||Y|0.11||
|statusbinary||Y|0.11||
|statusgossip||Y|0.11||
|statushandoff||Y|0.11||
|statusthrift||Y|0.11||
|version||Y|0.11||
|snapshot||Y|0.13||
|gcstats||Y|0.13|Reflect only the JMX proxy|
|listsnapshots|||||
Options which are not mentioned are unavailable.