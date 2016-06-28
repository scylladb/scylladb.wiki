The sstable _index file_, together with the [[SSTables Summary File]], provide a way to efficiently locate a specific sstable row in the [[SSTables Data File]].

Broadly, the index lists the keys in the data file in order, giving for each key its position in the data file. The summary file, which is held in memory, contains a sample of these keys, pointing to their position in the index file. So to efficiently search for a specific key, we use the summary to find a (relatively short) range of positions in the index file which may hold this key - and then read this range from the index file, and look for the specific key.

Beyond looking for a specific key, the index file also allows (in a way we'll explain below) to coarsely seek inside very long rows and find specific columns - without needing to reading the entire row from the data file.

# The index file
The index file is a long sequence of entries:
```c
struct index_file {
    struct index_entry entries[]; 
}

struct index_entry {
    be16 key_length;
    char key[key_length];
    be64 position;
    be32 promoted_index_length;
    char promoted_index[promoted_index_length];
}
```

The `key` is the sstable row's key, and `position` is the position in the data file of that row.
For an extremely long row (in CQL nomenclature, a partition with many rows), when we need to find a specific range of columns, just finding the beginning of the row is not efficient enough. So the "promoted index" was added, which samples the row at `column_index_size_in_kb` (by default, 64 KB) chunks and gives the column name range for each chunk.

The reason for the name "promoted index" is that originally it started as a separately stored row index, until in Cassandra 1.2, [CASSANDRA-2319](https://issues.apache.org/jira/browse/CASSANDRA-2319), it was "promoted" to live inside the sstable index file, reducing the number of seeks required to find a given column.

The structure of the promoted index (when promoted_index_length != 0) is as follows:

```c
struct promoted_index {
   ? deletion_time;
   be32 num_blocks;
   index_info infos[num_blocks];
}

struct index_info {
   be16 start_name_length;
   char start_name[start_name_length];
   be16 end_name_length;
   char end_name[end_name_length];
   be64 offset;
   be64 width;
}
```

A promoted index for a row divides the row into blocks of roughly 64 KB in size, each summarized by an `index_info` structure: `start_name` and `end_name` are the names of the first and last columns in that block, respectively. `offset` is the start of the block (TODO: relative to what? I think relative to the beginning of the index_entry, but the code in ColumnIndex doesn't seem to agree???) and `width` is the length of the block.

The number of blocks, `num_blocks`, is always bigger than 1: For one block, the promoted index is pointless and would not be written in the first place.

Note that the `promoted_index_length` is not actually needed to deserializing the promoted_index - the deserializer just checks if it is 0 (and no promoted_index follows) or non-zero (and a promoted_index follows). Nevertheless, Cassandra does write a correct promoted_index_length, which is the size in bytes of the to-be-serialized promoted_index, and does use this size when it needs to efficiently skip an index_entry.

TODO: how the blocks are determined (and which code)

TODO: deletion time type? why deletion time?

## Implementation in Cassandra:
In Cassandra (version 2), `RowIndexEntry` holds one index_entry. This base class comes with no promoted index (i.e, promoted_index_length==0), and the ambiguously-named subclass `RowIndexEntry.IndexedEntry` is one which additionally holds a promoted index (i.e., a sample of columns in that row). Code in the `RowIndexEntry` class serializes and deserializes this 
The promoted index, also known as a "columns index", is a `List<IndexHelper.IndexInfo>` (i.e. `IndexHelper.IndexInfo` holds one `index_info`).
The method DatabaseDescriptor.getColumnIndexSize() returns the configured block size in bytes (taken from the `column_index_size_in_kb` configuration option, defaulting to 64 KB).

The code building the promoted index is `SSTableWriter` which uses the class `ColumnIndex` to actually build the promoted index.