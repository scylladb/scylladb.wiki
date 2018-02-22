# Overview
The storage format has been significantly revamped in Cassandra 3.0 compared to the 2.x series. The primary driver for that was the fact that the previous storage format has been devised long before CQL and did not reflect its concepts and abstractions. This, in turn, hindered various fixes and led to suboptimal disk space usage.

To understand what that means, you can refer to the [SSTables 2.x data file format](https://github.com/scylladb/scylla/wiki/SSTables-Data-File) description. In brief, in 2.x every data file is a sequence of partitions (called "rows" in pre-CQL terminology) where each partition is more or less a sequence of cells (or, more precisely, atoms with a majority of them being cells). There is no notion of columns or rows (in CQL terminology) at this level. Each cell has its full name comprised of the clustering prefix (values of all the clustering columns) followed by the non-PK column name. 
This scheme causes a lot of duplication since for every row in a given partition determined by a set of clustering columns values those values are stored in names of all the cells that belong to this row. For composite primary keys with long clustering columns values that would mean a lot of disk space wasted for no good reason. Another consequence is that the storage engine has to recognize and group cells from the row itself without knowing in advance their count or overall size.

SSTables 3.0 format addresses this by re-arranging the way data is stored. Now every partition is comprised of rows. Each row is defined by its clustering columns values and consists of a number of cells that all share those clustering columns values as their name prefix. So now one can reason about the data file as a sequence of partitions where partition consists of rows that consist of cells, whereas before it was a sequence of partitions with each partition consisting of cells. This is oversimplified but helpful for understanding the high-level picture of changes.

Let's examine in more detail how the data representation looks in 3.0
# Building Blocks
Before we describe the data format in every detail, let's define a few concepts that are used throughout the whole SSTables 3.0 specification. They act as building blocks for the new format and are responsible for noticeable space savings compared to the old one.
## Variable Length Integers (Varints)
Variable length integers are inspired by Google Protocol Buffers internal representation for serialised integers. They can save a significant amount of memory/space if the majority of serialised integer values are relatively small. For example, values in the range [-64, 63] can fit into a single byte.

The internal representation of varints is well explained in the Google Protobuf documentation: https://developers.google.com/protocol-buffers/docs/encoding#varints

Note that the original serialisation algorithm treats input integers as unsigned. In order to use it with signed integers, the so-called ZigZag encoding is applied first.
## Delta Encoding
A lot of values stored in a data file represent timestamps or TTL which values are microseconds since UNIX epoch. Those values are quite large and as such don't benefit much from being stored as varints. The idea that allows reducing timestamp/TTL values footprint is to only store the full value of the minimal timestamp/TTL per a set of objects. For other objects that have a different timestamp/TTL, we store its delta from the minimal value. The delta is typically much smaller and thus has a better chance to occupy fewer bytes upon serialisation.
Varints can be used for storing deltas just fine.
# The Data File Layout
The data file itself, just as before, is no more than a plain sequence of serialised partitions:
```c++
struct data_file {
    struct partition[];
};
```
## Partition
> References:
> [**Clusterable.java**](https://github.com/apache/cassandra/blob/cassandra-3.0/src/java/org/apache/cassandra/db/Clusterable.java), [**ClusteringPrefix**](https://github.com/apache/cassandra/blob/cassandra-3.0/src/java/org/apache/cassandra/db/ClusteringPrefix.java), [**ClusteringComparator**](https://github.com/apache/cassandra/blob/cassandra-3.0/src/java/org/apache/cassandra/db/ClusteringComparator.java),
 [**Unfiltered.java**](https://github.com/apache/cassandra/blob/cassandra-3.0/src/java/org/apache/cassandra/db/rows/Unfiltered.java)

A partition consists of a header, an optional static row and a sequence of clusterable objects:
```c++
struct partition {
    struct partition_header header;
    optional<struct static_row> static_row;
    struct clusterable clusterables[];
};
```

The `partition_header` contains partition key and deletion information, just as in 2.x formats.

The optional `static_row` is only present if there have been inserts to the table's static column(s). If no inserts are present in the Memtable that is flushed into the SSTable, the static row is not present even though the table schema may contain static columns. Static row structure is given below, for now, it suffices to say that it only differs from regular (non-static) rows in that it doesn't have a clustering prefix.

A `clusterable` object is generally any object that can be ordered by the `clustering_prefix`.
A `clustering_prefix` is the unit of what a `clustering_comparator` can compare. It holds values for the clustering columns of a table (potentially only a prefix of all of them) and has a "kind" that allows us to implement slices with inclusive and exclusive bounds.

In practice, `clusterable` objects are some objects that extend `unfiltered`:
```c++
struct unfiltered {
    enum class kind {
        row,
        range_tombstone_marker
    };
};
```
So any `unfiltered` is either a `row` or a `range_tombstone_marker`. We will examine both of them below.

### Partition Header
The partition_header has not changed since 2.x format and is defined as:
```c++
struct partition_header {
    be16 key_length;
    byte key[key_length];
    struct deletion_time deletion_time;
};
```

The deletion_time structure determines whether this is a partition tombstone - i.e., whether the whole row has been deleted, and if so, when:

```c++
struct deletion_time {
    be32 local_deletion_time;
    be64 marked_for_delete_at;
};
```

The special value LIVE = (MAX_BE32, MIN_BE64), i.e., the bytes `7F FF FF FF 80 00 00 00 00 00 00 00`, is the default for live, undeleted, rows. `marked_for_delete_at` is a timestamp (typically in microseconds since the UNIX epoch) after which data should be considered deleted. If set to MIN_BE64, the data has not been marked for deletion at all. `local_deletion_time` is the local server timestamp (in seconds since the UNIX) epoch when this tombstone was created - this is only used for purposes of purging the tombstone after gc_grace_seconds have elapsed.