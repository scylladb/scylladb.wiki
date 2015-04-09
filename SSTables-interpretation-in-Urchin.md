The SSTables Data File contains rows of data. This document discusses how to interpret the various fields described in [SSTables Data File](SSTables Data File) in the context of Urchin, and how to convert this data into Urchin's native data structure: **mutation_partition**.

## SSTable rows ##
Each row in the SSTable isn't necessarily a full row of data. Rather, it is just a _mutation_, a list of changed (added or deleted) columns and their new values (or "tombstone" for a deleted column), and a timestamp for each such change (this timestamp is used for reconciling conflicting mutations). The full data row needs to be composed from potentially multiple sstables and/or the in-memory table(s).

Urchin's internal representation for such a mutation is a `class mutation_partition`.

## Cell names ##
As explained in [SSTables Data File](SSTables Data File), Starting with Cassandra 1.2 (and unless `WITH COMPACT STORAGE` is used), cell names aren't plain strings, but are rather a composite name - a list of name components.