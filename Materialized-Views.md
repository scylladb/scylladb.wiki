# Introduction
In Cassandra, data is divided into partitions, which can be found by a partition key. Sometimes, the application needs to find a partition - or partitions - by the value of another column. Doing this efficiently (without scanning all the partitions) requires _indexing_. **Materialized Views**, which we cover here, is one of the three indexing options supported in Cassandra 3 (see are short survey [here](Indexing in Cassandra 3)).

Cassandra's two other indexing options ("Secondary Indexing" and "SASI") are "local indexes", in the sense 

Cassandra's "Materialized Views" feature was developed in https://issues.apache.org/jira/browse/CASSANDRA-6477 and explained in http://www.datastax.com/dev/blog/new-in-cassandra-3-0-materialized-views.

Often a distributed **index** will only list partition keys matching a column value (although Lucene, for example, does support general "payloads" in the inverted index), but Cassandra's implementation, 
[Materialized Views](http://www.datastax.com/dev/blog/new-in-cassandra-3-0-materialized-views), basically builds a new table (a regular distributed Cassandra table) with the indexed column as a partition key, and the user's choice of data as values.

People have been doing this, creating additional tables containing other "views" into the same data (and calling them "Materialized Views") for a long time. The new feature in Cassandra 3.0 is how to do this in the server without application support, 
[automatically, safely and efficiently](http://www.slideshare.net/carlyeks/cassandra-materialized-views). In other words, the application just updates the base table, and the additional materialized-view tables gets updated automatically as needed. Ensuring correctness and atomicity (the materialized views are updated together with the tables) makes updates to a table with materialized views significantly slower than normal updates, although Cassandra docs claim its performance is still acceptable. Reads, however, are just regular fast reads (as opposed to secondary index), and both read and write operations are scalable.

Materialized Views do not have the sophisticated Lucene-inspired query features of SASI.
