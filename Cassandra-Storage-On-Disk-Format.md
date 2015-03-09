# Cassandra Storage On-Disk Format

## Introduction

This document describes the on-disk format for Cassandra's storage. This includes the commit log and SSTables. This specification does _not_ discuss Cassandra's in-memory representation ("memtables").

### Data Types

Integer values are in big-endian (network byte order) format unless specified otherwise.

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

### Data

```c
/* Used in on_disk_atom_header::mask */
enum {
    DELETION_MASK        = 0x01,
    EXPIRATION_MASK      = 0x02,
    COUNTER_MASK         = 0x04,
    COUNTER_UPDATE_MASK  = 0x08,
    RANGE_TOMBSTONE_MASK = 0x10,
};

/* Atoms are either cells or tombstones. */
struct atom {
};

struct deletion_time {
    be32 local_deletion_time;
    be64 marked_for_delete_at;
};

struct row_header {
    struct utf8 key;
    struct deletion_time deletion_time;
};

struct row {
    struct row_header header;
    struct atom atoms[];
    be16 end_of_row;
};
```

### Filter

### Statistics

### Summary

## References

http://distributeddatastore.blogspot.fi/2013/08/cassandra-sstable-storage-format.html