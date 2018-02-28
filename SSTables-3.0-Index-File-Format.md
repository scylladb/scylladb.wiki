# Overview

The SSTables index file, together with the SSTables summary file, provides a way to efficiently locate a partition with a specific key or some position within a partition in the SSTables data file.

Broadly, the index file lists the keys in the data file in order, giving for each key its position in the data file. The summary file, which is held in memory, contains a sample of these keys, pointing to their position in the index file. So to efficiently search for a specific key, we use the summary to find a (relatively short) range of positions in the index file which may hold this key - and then read this range from the index file, and look for the specific key. The details on how to further pinpoint specific columns inside very long partitions are explained below.

# The Index File Layout
The index file format changes in v3.0 from [the old format](https://github.com/scylladb/scylla/wiki/SSTables-Index-File) are moderate compared to how significantly the data file layout has changed. Still, there are some new fields and entities that are worth a detailed look.

