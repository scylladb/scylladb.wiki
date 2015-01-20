# The conceptual data model

sstables can be represented as

```c++
   sstable = map<blob, map<blob, blob>, order>
```

where the first blob is the row key, the second blob is the column name, and the third blob is the column value. The `order` parameter represents an implied ordering on keys determined by the natural ordering of tokens assigned by partitioner for given key.

thrift and CQL have different models that map to this. How each blob is formatted and sorted depends on the schema.

The CQL model is something like

```c++
   // some primitives can be null, some cannot:
   primitive = optional<int> | optional<bigint> | optional<varint> | varchar | ...
   composite = tuple<primitive...>
   scalar = primitive | composite
   collection = list<frozen_type> | map<frozen_type, frozen_type> | set<frozen_type> | tuple<frozen_type...>
   frozen_type = primitive | frozen<collection>
   type = primitive | composite | collection

   row = tuple<type>
   partition = struct {
       row static_columns;
       map<composite, row> columns;
   };
   partition_key = scalar;
   order = function<bool(partition_key)>; // "less than" total ordering determined by partitioner
   table = map<partition_key, partition, order>;
```

If we have

```
  create table foo (
     id varchar,
     color text,
     n int,
     s int static,
     x varchar,
     foo map<int, int>,
     primary key (id, color, n)
  )
```

this maps to

```c++
   row = struct {
        sstring x;
        map<int, int> foo;
   };

   clustering_key = struct {
          sstring color;
          int n;
   };

   partition = struct {
        int s;
        map<clustering_key, row> rows;
   };

   partition_key = sstring;

   table = map<sstring, partition, order>;
```

Cassandra defines mapping between the various fields and the three blobs `(rowkey, colkey, value)` that go into the sstable.  In our example `id` would be mapped to `pkey`, and tuples

```c++
        ("s", s)  // the static column
        ({color ":" n ":x"}, x)
        ({color ":" n ":foo:" foo_key, foo_value)
```

would map into `(colkey, value)`.

So in the end, all the extra layers of indirection in CQL translate to concatenating various field names and values together, and stuffing them into either the sstable row key, the sstable column key, the sstable column value.

# Data-size constraints

We generally follow Origin here.

* We can assume that an entire mutation will fit into memory
* We can assume that an entire query page will fit into memory
* We can assume that an entire cell will fit into memory
* We **cannot** assume that an entire CQL row will fit into memory (*I'm not sure about this one*)
* We **cannot** assume that partition will fit into memory

Links:

 http://wiki.apache.org/cassandra/CassandraLimitations

 http://www.datastax.com/documentation/cassandra/1.2/cassandra/architecture/architecturePlanningAntiPatterns_c.html?scroll=concept_ds_emm_hwl_fk__multiple-gets

# In-memory data structures

The requirements are:

  * efficient lookup given a key (both row keys and collection keys)
  * efficient scanning given a key range (- " -)
  * efficiently reading and writing a given row (row should not be scattered around memory)
  * efficiently updating a part of a row (should not copy entire row to update a single value)
  * be able to hold part of a row (a row can be larger than memory)
  * effective eviction of cached data from memory (anti fragmentation)
  * compact storage so caching is effective

```c++

column_family = struct {
   intrusive_multimap<decorated_row_key, versioned_row> for_scan;
   intrusive_multihash<row_key, versioned_row> for_lookup;

   // static columns
   intrusive_multimap<decorated_partition_key, versioned_row> static_for_scan;
   intrusive_multihash<partition_key, versioned_row> static_for_lookup;

   // for supporting thrift out-of-schema columns, the versioned row has only one element, columns's value
   intrusive_multimap<tuple<partition_key, bytes>, versioned_row> out_of_schema;
}
```

To support both lookup and scan, we have separate indexes using `map` and `hash` associative containers (`for_lookup` and `for_scan`).

The partition key is not ordered according to the natural ordering of its components but according to the ordering of tokens assigned by the partitioner. Therefore for range lookups we store the keys together with corresponding `tokens` (`decorated_row_key`).

**TODO**:
 * describe layout of `partition_key`, `row_key` and `decorated_row_key`.
 * We avoid duplication of column names per non-PK columns, but duplication may still exist inside row keys. Eg. if we have a clustering column, the partitioning key is duplicated for each value of that column for the same partitioning key. This could be solved by using multi-level hierarchy (first lookup by partition key, then by clustering columns), but that would add extra step to lookups and would fragment scans. The problem could still exist if there are multiple clustering columns (though to a lesser degree). Another solution would be to intern cell name components and represent keys as vectors of pointers. That would slow down lookups though because of an extra indirection.

In order to support incremental updates of individual cells, we store multiple immutable `versioned_rows` to represent each row. Versioned rows are stored in insertion order. Cell values in newer versioned rows hide those from older versioned rows.

A versioned row is a single byte vector in memory, but designed to be easily parsed, and not to replicate metadata information (column names). It could look something like this:

```
versioned_row = struct {
   int ref_count;               // for intrusive_ptr<>

   vector<int> column_offset;   // column_offset[3] describes where to find the value of the 4th column
                                // Each column can be present (>=0), missing (-1) or deleted (-2)
   column value 0
   column value 1
   ...
}
```

Column values are stored in a semi-serialized form:
  - C++ primitive types (int, bool, etc.) are stored with native alignment and byte order (can be accessed using plain pointers)
  - Compound types (strings, blobs, maps, whatnot) replace pointers with uint16_t offsets from the start of the row. This means a versioned_row can be moved around memory for compaction.

With each value (that applies to collection elements too) we need to store a *timestamp* for conflict resolution.

A versioned_row should also contain an indication whether the rows preceding and following it in memory are also the preceding and following rows on disk; if that's true a scan can avoid looking at the sstable. If false we must scan the sstable and memory simultaneously, and merge the results.



## Data model in Origin

This section describes how data is modeled in Origin. Later I'll add how this maps to our data model and APIs.

`org.apache.cassandra.db.ColumnFamilyStore#getSequentialIterator()` returns an abstract iterator which yields sequence of `Row` objects. A `Row` object holds a decorated key (partition key) and a `ColumnFamily`. `ColumnFamily` represents a partition (**not** a table). It can be used to iterate over partition `Cells` (in clustering order). Each `Cell` has a name (`CellName`) and a value in serialized form (`ByteBuffer`).

The same abstractions are used across in-memory storage (**memtables** and **row cache**).

The `Cell` type is packed with responsibilities:
 * it holds the cell name
 * it holds the cell value
 * it knows how to resolve conflicts (reconciliation)
 * it knows how to expire
 * ...

The 'Cell' type hierarchy has multiple dimensions:
 * `Buffer*` types mean the cell data is kept on heap (in Cell objects), `Native*` types mean the data (including Cell fields) is stored off heap
 * Cell "kind": `*CounterCell`, `*DeletedCell`, `*ExpiringCell`, `*Cell`.

I think we don't need a distinction between on-heap and off-heap in our data model.

The information about cell type (Counter/Expiring/Regular) could be extracted from the schema. In that sense, `Cell` type hierarchy duplicates information which is already in the schema. We certainly can drop this information from the storage model. We could integrate schema information at the time data is queried and expose it the the user. **TODO**: analyze usages in more detail to determine what's the best way to do that.

Every cell can be deleted, so this type is sort of orthogonal to other cell types. This information is not encoded in the schema, it's part of the cell's dynamic state. We could therefore have: `cell = variant<deleted_cell,live_cell>`.

`CellName` is an abstraction which represents cell's location within partition (it does not hold the partitioning key). This type is packed with information:
 * it knows about the number of components and their values (obviously)
 * it knows which components correspond to clustering or static columns
 * it knows about data types of its components
 * it knows about the column name of the non-clustering component

The `CellName` class hierarchy encodes information about:
 * whether storage format is dense or not (`*DenseCellName`) (See *Compatibility with thrift*)
 * whether the column comparator is compound or not (`Compound*CellName` vs `Simple*CellName`) which determines whether the cell name is a composite or not. 

**Note**: non-compact CQL tables are always `CompoundSparse*`, compact CQL with only one clustering column are `SimpleDense*`, with more than one clustering column are `CompoundDense*`, with no clustering columns are `SimpleSparse*`. `SimpleSparse*` is also for static thrift column families (with column definitions).

All this information could be extracted from the schema. We certainly don't need to replicate it in storage, it could be integrated from the schema at query time. **TODO**: investigate what would be the best API to return this information to the user.


## Handling TTL

**TODO**

## Commit log

**TODO**

## Handling schema changes

These are the allowed schema transformations in CQL3:

  1) renaming a column

This is cheap, because we store the names in one place and can update it in-place.

  2) adding new column

One can only add regular columns (those not part of the primary key), so we can append the column to the list of regular columns and leave our versioned rows as they are, provided we store the column count with each row and do the bounds check on access. Bound miss is interpreted as missing data.

  3) changing column's value type to a more generic type

This is cheap, the bytes stored in columns remain unchanged.

  4) deleting a column

If we want to avoid rewriting/invalidating rows in memory (Origin does not do that), we need to store additional information with versioned rows which will allow us to identify rows with stale data. Note: sstable flush in progress should not be affected by deletes, and we cannot invalidate such rows right away. So we need some way to identify stale rows. One way to do that is to store a pointer to the schema with each row. **TODO**.

**TODO**: describe schema altering via thrift

## Handling deletions

When deleting cells we need to record that fact (`tuple<cell_name, timestamp>`) so that this information can be later used for resolving inconsistencies. Such record is called a tombstone. We must retain tombstones for at least `gc_grace_period` (configuration) so that nodes which were unavailable (partition, failure) can be healed.

Tombstones need to be written back to sstables. Because tombstones are reconciled with records from other sstables, a tombstone can go away only when we know that the row is not present in any other sstable on current node.

Tombstone accumulation was causing issues for Spotify. In one of their tables rows were immutable which meant that changing state involved removal of the current row followed by insertion of the new row with a different key. This generates a tombstones with every update. They said that in one case they saw 500k accumulated tombstones, processing of which was causing latency spikes.

**TODO**: describe interaction with our data model.

## Compatibility with thrift

Not all tables created from CQL are compatible with thrift and vice versa.

When creating a table in CQL one can use "WITH COMPACT STORAGE" to make the table thrift-compatible. This imposes some limitations on the schema:
  - there may be only one column which is not part of the primary key
  - table cannot have collections

In Origin it also affects the way data is stored. Unless we want to be compatible on storage level, we could ignore that aspect.

We could implement this CQL syntax by marking the table as compact and enforce constraints on the schema during table creation and altering. When returning data to thrift, we would have to transform the data appropriately.

**TODO**: describe how the transformation will look like

**Dense tables**

Origin has a notion of a dense table.

A dense table is a table in which all components of the comparator (aka. cell name type) correspond to clustering columns, ie no component is used to encode column name.

Dense is not the same as compact. Creating a compact table with any clustering columns makes the table dense. But a compact table without any clustering columns is not dense. 

The following tables are not dense:
 * tables created from CQL which have only partition key column(s)
 * tables created from thrift with any columns defined (such tables cannot have compound comparator)

You cannot add new columns to dense tables.

## Concurrency control

Data inside versioned rows can be accessed concurrently from other cores, hence it should be immutable (at least the part which is accessed from other cores) and ref counted.

Versioned rows which are undergoing a flush also need to be locked in memory and their content left untouched. Immutable versioned rows and ref counting allows for that.

## Row cache

This section describes how read cache works in Origin.

Origin has a row cache which is meant to speed up frequent queries so that they don't have to integrate the state of a row, which is expensive (see *Reads* section).

Row cache stores only a contiguous subset of CQL rows. In case the whole query can be satisfied by row cache, it's used.

Any update made to a partition **discards** all cached rows for that partition. See: https://issues.apache.org/jira/browse/CASSANDRA-2864, https://issues.apache.org/jira/browse/CASSANDRA-5357.

The amount of data cached is configured per column family.

Row caching can be configured to cache the whole partition or a fixed number of rows. Caching whole partition is not recommended because it may exhaust memory.

Read cache, when enabled, is **populated** lazily on read. We populate the whole cache for given partition on each read, even if the read touches less data.

Read cache is supposed to help workloads which mostly access head or tail of the partition and rarely the middle parts.

## SSTable flushing

In Origin SSTable flushing can be triggered externally via mgmt interface or happens when amount of dirty data passes a threshold. Origin keeps dirty data in memtables. There may be multiple memtables holding data at the same time. After flushing starts, later writes are directed into a new table. Queries are satisfied from all memtables (and sstables).

**TODO: describe interaction with the new data model**

## Column aliases

**TODO**

## Replication

**TODO**

## Schema persistence

**TODO**

## Compaction

**TODO**

## Memory allocation

**TODO**

