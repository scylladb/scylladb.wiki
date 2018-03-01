# Overview

The SSTables index file, together with the SSTables summary file, provides a way to efficiently locate a partition with a specific key or some position within a partition in the SSTables data file.

Broadly, the index file lists the keys in the data file in order, giving for each key its position in the data file. The summary file, which is held in memory, contains a sample of these keys, pointing to their position in the index file. So to efficiently search for a specific key, we use the summary to find a (relatively short) range of positions in the index file which may hold this key - and then read this range from the index file, and look for the specific key. The details on how to further pinpoint specific columns inside very long partitions are explained below.

# The Index File Layout
The index file format changes in v3.0 from [the old format](https://github.com/scylladb/scylla/wiki/SSTables-Index-File) are moderate compared to how significantly the data file layout has changed. Still, there are some new fields and entities that are worth a detailed look.

The new index file format makes use of variable-length integers referred to as `varint`s. You can read about them here: https://github.com/scylladb/scylla/wiki/SSTables-3.0-Data-File-Format#variable-length-integers-varints

The index file is a long sequence of entries, each of them matching a partition in the corresponding data file:

```c++
struct index_file {
    struct index_entry entries[]; 
};

struct index_entry {
    be16 key_length;
    char key[key_length];
    varint position; // decoded into a 64-bit integer
    varint promoted_index_length; // decoded into a 32-bit integer
    byte promoted_index[promoted_index_length];
};
```

Here, `key` is the SSTable partition key, and `position` is the position of that partition in the data file.

For large partitions, finding a specific range of columns within them requires more than just the starting position to be efficient. For those, the so-called "promoted index" is stored along. It samples the partition at roughly column_index_size_in_kb (by default, 64 KB) blocks and g
For an extremely long row (in CQL nomenclature, a partition with many rows), when we need to find a specific range of columns, just finding the beginning of the row is not efficient enough. So the "promoted index" was added, which samples the row at roughly column_index_size_in_kb (by default, 64 KB) blocks and gives the column name range for each block.

The reason for the strange name "promoted index" is that it originally started as a separately stored column index, until in Cassandra 1.2, [CASSANDRA-2319](https://issues.apache.org/jira/browse/CASSANDRA-2319), it was "promoted" to live inside the SSTables index file, reducing the number of seeks required to find a given column from 3 to 2.

The structure of the promoted index (when promoted_index_length != 0) is as follows:
```c++
struct promoted_index {
    struct deletion_time deletion_time;
    varinе promoted_index_blocks_count; // decoded into a 32-bit integer
    struct promoted_index_block blocks[promoted_index_blocks_count];
}

struct promoted_index_block {
    struct clustering_prefix first_name;
    struct clustering_prefix last_name;
    varint offset;
    varint delta_width;
    byte end_open_marker_present;
    optional<struct deletion_time> end_open_marker;
};
```



