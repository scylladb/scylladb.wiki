# Cassandra Storage On-Disk Format

## Introduction

This document describes the on-disk format for Cassandra's storage. This includes the commit log and SSTables. This specification does _not_ discuss Cassandra's in-memory representation ("memtables").

### Data Types

Integer values are in big-endian (network byte order) format unless specified otherwise. We'll mark these as be16, be32, be64.

Byte strings are represented by a length, either 16-bit or 32-bit, followed by the actual bytes.

## Commit Log

```c
struct header {
    be32 version;
    be64 id;
    be32 crc;
};

struct sync_marker {
    be32 next_marker;
    be32 crc;
};

```

## SSTables

SSTables ("sorted strings table") are organized into six component files:

* Index
* Compression info (optional)
* Data
* Filter
* Statistics
* Summary

### Data
The data file contains a part of the actual data stored in the database. Basically, it is one long list of rows, where each row lists its key and its columns. The data file on its own is not useful for finding a row with a specific key - for this the "Index" and "Summary" exist, and are described below.

The data file may be compressed as described below. As we explain there, the compression layer offers random access to fixed-sized chunks of the uncompressed data, so that both random-access and sequential access to the uncompressed data is efficient, so in this presentation we can assume the data file is uncompressed.

The data file is nothing more than a long sequence of `row`s:

```c++
struct data_file {
    struct row[];
};
```

Each row begins with a header which includes the row's key, and then sequence of "atoms", each a column (a.k.a. cell) or a tombstone. The last atom in a row is an empty one, marking the end of the row. Note how the row does not start with its length - but this can be figured out from the index file, so by using the index file we can be sure we've read an entire row into memory before parsing it, if we wish.

```c++
struct row {
    struct row_header header;
    struct atom atoms[];
};

struct atom {
    union {
        struct cell_atom;
        struct tombstone_atom;
        struct end_of_row_atom;
    };
};
```

Each of the atom types begins with a be16 (2-byte integer). If this value is 0, this is an end-of-row atom which marks the end of the row.

The most interesting atom type, `cell_atom`, includes a single cell (column's value for this row). It contains two byte strings - the serialized column name and the serialized value (Yes - the column name is repeated in its entirety on every row. The compression layer eliminates much of the disk-space waste).

```c++
struct cell_atom {
    // name_length!=0, otherwise this would be the end-of-row atom
    be16 name_length;  
    char[] name;
    be32 value_length;
    char[] value;
}
```

TODO: how do tombstones look?

```c
/* Used in on_disk_atom_header::mask */
enum {
    DELETION_MASK        = 0x01,
    EXPIRATION_MASK      = 0x02,
    COUNTER_MASK         = 0x04,
    COUNTER_UPDATE_MASK  = 0x08,
    RANGE_TOMBSTONE_MASK = 0x10,
};


struct deletion_time {
    be32 local_deletion_time;
    be64 marked_for_delete_at;
};

struct row_header {
    struct utf8 key;
    struct deletion_time deletion_time;
};
```

### Index

The index file maps row keys to their offsets in the data file. The file is filled with variable-length index entries. Please note that the data file may be compressed and the offsets point to data _after_ it has been decompressed.

```c
struct index_entry {
    be16 key_size;
    char key[key_size];
    be64 position;
    be32 promoted_index_size;
    char promoted_index[promoted_index_size];
};

struct index {
    struct index_entry[...];
};
```

### Compression Info (optional)

The compression info file is optional and only used if the data file is compressed. The info file specifies which compression algorithm is used and metadata for the compressed chunks in the data file.

```c
struct utf8 {
    be16 length;
    char value[length];
};

struct option {
    struct utf8 key;
    struct utf8 value;
};

struct compression_info {
    struct utf8 compressor_name;
    be32 options_count;
    struct option options[options_count];
    be32 chunk_length;
    be64 data_length;
    be32 chunk_count;
    be64 chunk_offsets[chunk_count];
};
```

### Filter

### Statistics

### Summary

## References

http://distributeddatastore.blogspot.fi/2013/08/cassandra-sstable-storage-format.html