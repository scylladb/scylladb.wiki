List of utilities and 3rd party integrated with Cassandra

### Worked with Scylla, tested by the Scylla team
* cqlsj
* nodeTool
* sstable2json
* Spark

### Known to work with Scylla
* [Newts](https://github.com/OpenNMS/newts) time-series data store based on Apache Cassandra
* [DataStax DevCenter](http://www.datastax.com/what-we-offer/products-services/devcenter)
  (without [compression](CQL binary compression #416))

### Known not to work with Scylla yet
* [prestodb](https://prestodb.io/)
* [cyanite](cyanite.io) timeseries data storage service. Use UDT
* [Netflix/astyanax](https://github.com/Netflix/astyanax) - no CQL support
* [Hector](https://github.com/hector-client/hector) - no CQL support
* [TitanDB](https://github.com/thinkaurelius/titan) Graph database on top of C* - no CQL support

### Not tested with Scylla
* [cassandra-loader](https://github.com/brianmhess/cassandra-loader)
* [cassandra-unloader](https://github.com/brianmhess/cassandra-loader#cassandra-unloader)
* OpCenter
* [sstableloader](http://docs.datastax.com/en/cassandra/2.0/cassandra/tools/toolsBulkloader_t.html)
* [sstablescrub](http://www.datastax.com/documentation/cassandra/1.2/cassandra/tools/toolsSSTableScrub_t.html
)
* json2sstable
* sstableupgrade
* [cassandra-reaper](https://github.com/spotify/cassandra-reaper)
* [Netflix Priam](https://github.com/Netflix/Priam) - Co-Process for backup/recovery, Token Management, and Centralized Configuration management for Cassandra.
* [Kiji] (https://github.com/kijiproject) - complete framework for RESTapi, analytics and more for websites who needs shopping cart and more. On top of C* and HBase. By Wibidata.
<dor> The cto told me they don't use it no more and Kiji itself may be dead
* [Cassandra-spring](https://github.com/spring-projects/spring-data-cassandra) Client java code that eases the work of the developer
* [hdfs2cass](https://github.com/spotify/hdfs2cass) Spotify tool form migrating HDFS data into C*
* [ctop] (https://github.com/hailocab/ctop) Cassandra top - see what's going on w/ C*
* [Migration tool](https://github.com/Contrast-Security-OSS/cassandra-migration) Migration tool between clusters
* [Aegisthus](https://github.com/Netflix/aegisthus) A Bulk Data Pipeline out of Cassandra
* [cassandra-mesos](https://github.com/mesosphere/cassandra-mesos) Cassandra on Mesos, with:
  * Health checks
  * scheduling repairs, cleanup, Replace Node Rolling restart
* [Doradus](https://github.com/dell-oss/Doradus) -  REST service that extends Cassandra, from Dell
* [cassandra-lucene-index](https://github.com/Stratio/cassandra-lucene-index) a plugin for Apache Cassandra that extends its index functionality to provide near real time search such as ElasticSearch or Solr
* [migration tool for Apache Cassandra](https://github.com/Contrast-Security-OSS/cassandra-migration)
* [Legacy](https://github.com/iamthemovie/legacy)  utility for uploading Cassandra snapshots and incremental backups to S3.
* [cmb](https://github.com/Comcast/cmb) distributed and scalable queue on top of C*
* [Kong](https://getkong.org/) API management
* [cassieq](https://github.com/paradoxical-io/cassieq) A distributed queue built off cassandra
* [zeppelin](https://zeppelin.incubator.apache.org/)
