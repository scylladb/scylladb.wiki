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

| Operation | Option | From Version |Comments
|-----------|--------|--------------|----------
|cfhistograms||0.11||
|cfstats||0.11||
|cleanup||0.17||
|clearsnapshot||0.11||
|compact||0.18||
|compactionhistory||0.17||
|compactionstats||0.17||
|decommission||0.17||
|describecluster||0.11||
|describering||0.11||
|disablegossip||0.11||
|disablethrift||0.11||
|drain||0.17||
|enablegossip||0.11||
|enablethrift||0.11||
|flush||0.11||
|gcstats||0.13|Reflect only the JMX proxy|
|getendpoints||0.11||
|getlogginglevels||0.17||
|gossipinfo||0.13||
|help||0.11||
|info||0.11||
|listsnapshots||0.17||
|move||0.14||
|netstats||0.11||
|proxyhistograms||0.13||
|rebuild||0.17||
|refresh||0.17||
|removenode||0.17||
|repair||0.11||
|ring||0.11||
|setlogginglevel||0.17||
|snapshot||0.13||
|status||0.11||
|statusbinary||0.11||
|statusgossip||0.11||
|statushandoff||0.11||
|statusthrift||0.11||
|stop||0.19||
|tpstats||0.11||
|version||0.11||