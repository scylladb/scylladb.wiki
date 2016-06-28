The sstable _index file_, together with the [[SSTables Summary File]], provide a way to efficiently locate a specific sstable row in the [[SSTables Data File]]. It also allows (as we'll explain below) to coarsely seek inside very long rows without reading the entire row from the data file.

# The index file
The index file is a long sequence of entries:
```c
struct index_file {
    struct index_entry entries[]; 
}

struct index_entry {
    ? key
    be64 position;
    ? promoted_index
}
```