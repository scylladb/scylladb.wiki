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
|tpstats||Y|||
|info||Y|||
|cfhistograms||Y|0.11||
|cfstats||Y|||
|clearsnapshot||Y|||
|compact||Y|||
|decommission||Y|||
|describecluster||Y|||
|describering||Y|||
|disablegossip||Y|||
|enablegossip||Y|||
|flush||Y|||
|getendpoints||Y|||
|gossipinfo||Y|||
|help||Y|||
|move||Y|||
|netstats||Y|||
|proxyhistograms||Y|||
|refresh||Y|||
|repair||Y|||
|ring||Y|||
|status||Y|||
|statusbinary||Y|||
|statusgossip||Y|||
|statushandoff||Y|||
|statusthrift||Y|||
|version||Y|||
Options which are not mentioned are available.
