# Why compaction
In Cassandra, SSTables are immutable: new data, as well mutations overriding or deleting old data, are inserted into a memory table, and the memory table is periodically dumped to disk to a fresh new SSTable. After a while, we have many separate SSTables. These SSTables might contain outdated data - e.g., both an old value and new value of the same cell, or an old value for a cell later deleted. This is fine - Cassandra uses timestamps on each value or deletion to figure out which is the most recent value. But it's a waste of disk space. Another waste is that different sstables can hold different columns of the same row, so a query might need to read from multiple SSTables to compose its result.

For these reasons, **compaction** is needed. Compaction is the process of reading several SSTables and outputting _one_ SSTable containing the merged, most recent, information.

# Efficiency of compaction
Compaction is efficient in two senses:

1. It does not involve reading all the sstables into memory.
2. It requires mostly sequential disk reads.

Both properties are the result of the choice to keep in each SSTable the partitions sorted by their key (hence their name - _sorted string tables_), making merging them into a new sorted SSTable a simple and efficient operation (see http://en.wikipedia.org/wiki/Merge_algorithm if this is not obvious to you).

# Deleting the old SSTables
While a merge of several SSTables is ongoing, the request path continues to read the old SSTables.
Ideally, the old SSTables would be deleted as soon as the merge is done, but we mustn't do that if there are in-flight reads from this SSTable.

One way we could handle this is using shared_ptr's: We'll have an in-memory object representing each SSTable, reference counted by using in through a shared_ptr. Additionally, we have a list of the live sstable shared_ptrs, keeping them alive. A request starts by copying all the live shared_ptrs (i.e., increasing these sstables' reference count)