### Scylla Cassandra Driver compatibility status

Scylla supports the CQL binary protocol version 3 so every Cassandra/CQL driver that implement it should work with Scylla.

The table below represents the current status of driver testing (as of September 2016).


Driver | Version | Status | Comments
-------|---------|--------|----------
[DataStax Java Driver](https://github.com/datastax/java-driver) | 3.0.x | works |
[DataStax Java Driver](https://github.com/datastax/java-driver) | 2.1.x | works |
[DataStax Python Driver](https://github.com/datastax/python-driver) |  cassandra-driver (3.0.0a3) ,cassandra-pylib (0.0.0) | works |
[DataStax C# Driver](https://github.com/datastax/csharp-driver) | 2.1 | does not work | Blocked by https://github.com/scylladb/scylla/issues/1196
[DataStax Ruby Driver](https://github.com/datastax/ruby-driver) | v1.0.0-beta.3.| should work | not fully tested yet
[DataStax Node.js Driver](https://github.com/datastax/nodejs-driver) | 2.2 | should work | not fully tested yet
[DataStax C++ Driver](https://github.com/datastax/cpp-driver) | 2.2 | should work | not fully tested yet
[DataStax PHP Driver](https://github.com/datastax/php-driver) | v1.1.0 | works | [how to install](https://github.com/scylladb/scylla/wiki/Installing-the-DataStax-PHP-driver)
[gocql](https://github.com/gocql/gocql) | | works |
[IBM Swift Kassandra driver](https://github.com/IBM-Swift/Kassandra) | 0.1.1 | works
[Astyanax](https://github.com/Netflix/astyanax) | | Not supported | Do not support Cassandra 2.1 or CQL
[Hector](https://github.com/hector-client/hector) | | Not supported | Do not support Cassandra 2.1 or CQL (project no longer active)
