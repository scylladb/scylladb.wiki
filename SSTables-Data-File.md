The data file contains a part of the actual data stored in the database. Basically, it is one long list of rows, where each row lists its key and its columns. The data file on its own is not useful for finding a row with a specific key - for this the "Index" and "Summary" exist, and are described below.

The data file may be compressed as described in [SSTables Compression](SSTables Compression). As we explain there, the compression layer offers random access to the uncompressed data, similar to how ordinary files are accessed, so here we can assume the data file is uncompressed.
# Format summary
Put here just the structure definitions from below

# Detailed explanation
## The data file
The data file is nothing more than a long sequence of rows:

```c++
struct data_file {
    struct row[];
};
```

## Rows
Each row begins with a header which includes the row's key and other things (see below), followed by a sequence of cells (column values) or tombstones (deleted columns) - both known as _atoms_. The last atom in a row is special row-end atom, marking the end of the row.

```c++
struct row {
    struct row_header header;
    struct atom atoms[];
};
```

Note that the row definition does not include its length. The reader can read the row incrementally until reaching the row-end atom, or we want to read an entire row into memory before parsing it, we can figure out its length using the [SSTables Index File](SSTables Index File) - if we reached this row from a particular index entry, the next index entry will point to the byte after this row.

## Atom
A row's value is a list of _atoms_, which can be of three types, end-of-row, cell, or tombstone:

```c++
struct atom {
    be16 name_length;  
    char[] name;     
    union {
        struct cell_atom;
        struct tombstone_atom;
        struct end_of_row_atom;
    };
};
```

Each of the atom types begins with a byte-


be16 (2-byte integer). If this value is 0, this is an end-of-row atom which marks the end of the row. Otherwise, 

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