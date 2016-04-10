Cassandra partitions can be found using a _partition key_. What if the applications wants to find the partition by the value of a different column?

Of course, it's easy to do this inefficiently by scanning all the data. But doing this _efficiently_ requires building additional indexes to make the new type of lookups quick. Cassandra 3 has three implementations of such indexes: The classic **secondary index**, the newer **SASI**, and **materialized** views, briefly described here:

# Local Indexing
The two indexing methods "**secondary index**" and "**SASI**" share a common design: Each indexes the data held by a given node, on that node. The downside to such a design is that when we search for a column with a particular value, we need to forward the query to _all_ nodes, because we cannot know in which node to look. This makes search with this method **unscalable**: if a cluster with 1 node can process K search requests per second, a cluster with N nodes can also process only K - and not N*K - search requests per second.

On the other hand, the benefit of this approach is fairly efficient modifications to the index.

## Secondary Index
See also [[Secondary Indexing]]
This is the classic indexing method of Cassandra, [introduced in Cassandra 0.7](http://www.datastax.com/dev/blog/whats-new-cassandra-07-secondary-indexes).
## SASI
# Distributed Indexing
## Materialized Views

# CQL Syntax for indexing