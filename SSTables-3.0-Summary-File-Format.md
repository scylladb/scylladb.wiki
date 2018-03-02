# Overview

SSTables summary file contains samples of keys that are used for the first, coarse-grained, stage of search through the index. Every summary entry points to a sequence of index entries commonly referred to as an index page where the key looked for is located. So with the summary, it is possible to only read and search through a small part of the index.

The summary file is meant to be read and stored entirely in memory, therefore it is aimed to be reasonably small. This incurs some trade-off between the size of the summary and the cardinality of an index page (number of index entries covered by it). The less the cardinality is, the better precision the initial lookup through summary gives, but this also tends to increase the size of the summary. The balance between two is regulated by the sampling level which rules how many index entries should one summary entry cover.

# SSTables Summary File Layout

The summary file format in SSTables 3.0 has minimal changes compared to the previous version of the format described here: [SSTables-Summary-File](https://github.com/scylladb/scylla/wiki/SSTables-Summary-File)
The only noticeable change is that in 3.0 the summary file does not store information about [segment boundaries](https://github.com/scylladb/scylla/wiki/SSTables-Summary-File#segment-boundaries). See [CASSANDRA-8630](https://issues.apache.org/jira/browse/CASSANDRA-8630) for more details about this change.

Other than that, the data format remains the same. Note that, unlike data and index files, the summary file does not make use of variable-length integers:

```c++
struct summary {
    
};
```