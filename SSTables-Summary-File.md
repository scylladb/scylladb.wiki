
```c
struct summary_entry {
    char key[...]; // variable-length.
    be64 position;
};

struct summary_la {
    struct header {
        be32 min_index_interval;
        be32 size;
        be64 memory_size;
        be32 sampling_level;
        be32 size_at_full_sampling;
    } header;

    le32 positions[header.size];
    summary_entry entries[header.size];

    be32 first_key_size;
    char first_key[first_key_size];

    be32 last_key_size;
    char last_key[last_key_size];
};
```

Note that while most integers stored in the SSTable files are encoded in big-endian order (a.k.a. "network order", least significant byte last), the items in the `positions` array are exceptional in that they are stored in little-endian order (`le32` above). Actually, Cassandra stores them in the machine's *native* order, which might be different on different machine (making sstables not interoperable between them!) but on modern machines, this native order is little endian. 

Each `summary_entry` holds a key, which can have a variable length, but does not describe it own length (e.g., it is not preceded by a length, nor is it a null-terminated string). Instead, the `positions` array is used to say where each `entry` is relative to the end of the header (whose size is fixed). For example, if in some case `size` is 1, then `positions` is an array of 1 item, with the value 4, because the first `summary_entry` starts 4 bytes after the header (right after the 4-byte single position).

To know where the last `summary_entry` ends, we need one more position, and this, somewhat confusingly, is stored not as an additional entry in the `positions` array, but rather as `memory_size` in the header. This "memory_size" is the offset of the end of the entries array, again relative to the end of the header.