### Scylla Cassandra Driver compatibility status

Scylla support CQL binary protocol version 3, each Cassandra version which support it will work.
Table below present the current (Jan 2016) status of driver testing.


Driver | version | status | comments
-------|---------|--------|----------
[Java Driver](https://github.com/datastax/java-driver) | 2.1.x | works |  
[Java Driver](https://github.com/datastax/java-driver) | 3.0.x | works | 
[Python Driver](https://github.com/datastax/python-driver) |  cassandra-driver (3.0.0a3) ,cassandra-pylib (0.0.0) | works
[csharp-driver](https://github.com/datastax/csharp-driver) | 2.1 | should work, not fully tested yet
[ruby-driver](https://github.com/datastax/ruby-driver) | v1.0.0-beta.3.| should work, not fully tested yet
[nodejs-driver](https://github.com/datastax/nodejs-driver) | 2.2 | should work, not fully tested yet
[cpp-driver](https://github.com/datastax/cpp-driver) | 2.2 | should work, not fully tested yet
[php-driver ](https://github.com/datastax/php-driver) | v1.1.0 | Works | [how to install](https://github.com/scylladb/scylla/wiki/Installing-the-DataStax-PHP-driver)
[Kassandra - Swift driver](https://github.com/IBM-Swift/Kassandra) | 0.1.1 | works |
[Astyanax](https://github.com/Netflix/astyanax) | Not supported | Do not support Cassandra 2.1 or CQL
[Hector](https://github.com/hector-client/hector) | Not supported | Do not support Cassandra 2.1 or CQL | project no longer active
