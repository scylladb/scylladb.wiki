The data file contains a part of the actual data stored in the database. Basically, it is one long list of rows, where each row lists its key and its columns. The data file on its own is not useful for finding a row with a specific key - for this the "Index" and "Summary" exist, and are described below.

The data file may be compressed as described in [SSTables Compression](SSTables Compression). As we explain there, the compression layer offers random access to the uncompressed data, similar to how ordinary files are accessed, so here we can assume the data file is uncompressed.
# Format summary
```c++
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

struct cell_atom {
    // name_length!=0, otherwise this would be the end-of-row atom
    be16 name_length;  
    char[] name;
    be32 value_length;
    char[] value;
}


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

struct row {
    struct row_header header;
    struct atom atoms[];
};


struct data_file {
    struct row[];
};
```

# Detailed explanation
## The data file
The data file is nothing more than a long sequence of `row`s:

```c++
struct data_file {
    struct row[];
};
```

## A row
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