List of utilities and 3rd party integrated with Cassandra

### Works with Scylla, tested by the Scylla team
* [Apache Spark™](https://spark.apache.org/) - Lightning-fast cluster computing
* [KairosDB](https://kairosdb.github.io/) - Fast time series database on Apache Cassandra
* [Apache Flink®](https://flink.apache.org/) - Stateful Computations over Data Streams
* [Apache Zeppelin](http://zeppelin.apache.org/) - Web-based tool for interactive data analytics and collaborative documents with SQL, Scala and more.

### Known to work with Scylla
* [JanusGraph](http://janusgraph.org/) - Distributed graph database
* [Newts](https://github.com/OpenNMS/newts) - Time-series data store based on Apache Cassandra
* [Presto](https://prestodb.io/) - Distributed SQL query engine for Big Data
* [cassandra-loader](https://github.com/brianmhess/cassandra-loader) - loader of CSV files to scylla
* [Kong](https://konghq.com/kong-community-edition/) - Open Source
Microservice API Gateway
* [Apache Kafka®](https://kafka.apache.org/) - Distributed streaming platform

### Known not to work with Scylla (yet)
* [Cyanite](http://cyanite.io/) - timeseries data storage service. Use UDT
* [cassandra-mesos](https://github.com/mesosphere/cassandra-mesos) Cassandra on Mesos, with:
  * Health checks
* [cassandra-reaper](https://github.com/spotify/cassandra-reaper) - Missing JMX APIs in Scylla (https://github.com/scylladb/scylla-jmx/issues/36)

### Should work with Scylla, not tested yet
* [cassandra-unloader](https://github.com/brianmhess/cassandra-loader#cassandra-unloader)
* OpCenter
* [Netflix Priam](https://github.com/Netflix/Priam) - Co-Process for backup/recovery, Token Management, and Centralized Configuration management for Cassandra.
* [Kiji] (https://github.com/kijiproject) - complete framework for RESTapi, analytics and more for websites who needs shopping cart and more. On top of C* and HBase. By Wibidata.
<dor> The cto told me they don't use it no more and Kiji itself may be dead
* [Cassandra-spring](https://github.com/spring-projects/spring-data-cassandra) Client java code that eases the work of the developer
* [hdfs2cass](https://github.com/spotify/hdfs2cass) Spotify tool form migrating HDFS data into C*
* [ctop] (https://github.com/hailocab/ctop) Cassandra top - see what's going on w/ C*
* [Migration tool](https://github.com/Contrast-Security-OSS/cassandra-migration) Migration tool between clusters
* [Aegisthus](https://github.com/Netflix/aegisthus) A Bulk Data Pipeline out of Cassandra
  * scheduling repairs, cleanup, Replace Node Rolling restart
* [Doradus](https://github.com/dell-oss/Doradus) -  REST service that extends Cassandra, from Dell
* [cassandra-lucene-index](https://github.com/Stratio/cassandra-lucene-index) a plugin for Apache Cassandra that extends its index functionality to provide near real time search such as ElasticSearch or Solr
* [migration tool for Apache Cassandra](https://github.com/Contrast-Security-OSS/cassandra-migration)
* [Legacy](https://github.com/iamthemovie/legacy)  utility for uploading Cassandra snapshots and incremental backups to S3.
* [tablesnap](https://github.com/JeremyGrosser/tablesnap) Script that uses inotify to monitor SSTables and upload them to S3
* [cmb](https://github.com/Comcast/cmb) distributed and scalable queue on top of C*
* [cassieq](https://github.com/paradoxical-io/cassieq) A distributed queue built off cassandra
* [DataStax DevCenter](http://www.datastax.com/what-we-offer/products-services/devcenter)
* [Netflix/astyanax](https://github.com/Netflix/astyanax) - no CQL support
* [Hector](https://github.com/hector-client/hector) - no CQL support
* [TitanDB](https://github.com/thinkaurelius/titan) Graph database on top of C* - no CQL support
#### Kafka integration
   * [kafka-connect-cassandra](https://github.com/tuplejump/kafka-connect-cassandra) Kafka Connect Cassandra Connector. This project includes source & sink connectors.
   * [stream-reactor](https://github.com/datamountaineer/stream-reactor) Streaming reference architecture built around Kafka
   * [Kafka Connect Cassandra Sink](http://docs.datamountaineer.com/en/latest/cassandra-sink.html) The Cassandra Sink allows you to write events from Kafka to Cassandra


