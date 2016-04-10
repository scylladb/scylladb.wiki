See also [[Secondary Indexing]]

Cassandra partitions can be found using a **partition key**. What if the applications wants to find the partition by the value of a certain column?

Of course, it's easy to do this _inefficiently_ by scanning all the data. Doing this _efficiently_ requires building additional indexes to make the new type of lookups quick. Cassandra 3 has three implementations of such indexes: The classic **secondary index**, the newer **SASI**, and **materialized** views, briefly described here:

# Local Indexing
The two methods "**secondary index**" and "**SASI**"

## Secondary Index
## SASI
# Distributed Indexing
# Materialized Views