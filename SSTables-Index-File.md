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