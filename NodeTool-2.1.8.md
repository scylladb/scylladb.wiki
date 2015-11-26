# The NodeTool command 2.1.8
The nodetool is a command line utility that uses the JMX API to query a node and perform actions on it.
This document describes the supported nodetool commands and output, note that due to the different implementation, there could be some minor changes between Scylla and Cassandra.

## cfhistograms
Provides statistics about a table that could be used to plot a frequency function.
```
keyspace1/standard1 histograms
Percentile  SSTables     Write Latency      Read Latency    Partition Size        Cell Count
                              (micros)          (micros)           (bytes)                  
50%             0.00           6866.00              0.00                 0                 0
75%             0.00           6866.00              0.00                 0                 0
95%             0.00           8239.00              0.00                 0                 0
98%             0.00           9887.00              0.00                 0                 0
99%             0.00           9887.00              0.00                 0                 0
Min             0.00           2300.00              0.00                 0                 0
Max             0.00        2346799.00              0.00                 0                 0
```
##cfstats
Provides statistics about tables.
```
Keyspace: keyspace1
	Read Count: 0
	Read Latency: NaN ms.
	Write Count: 429645
	Write Latency: 0.0065865237579862445 ms.
	Pending Flushes: 0
		Table: standard1
		SSTable count: 0
		SSTables in each level: [		Space used (live): 0
		Space used (total): 0
		Space used by snapshots (total): 0
		Off heap memory used (total): 355729408
		SSTable Compression Ratio: 0.0
		Number of keys (estimate): 0
		Memtable cell count: 404170
		Memtable data size: 342737129
		Memtable off heap memory used: 355729408
		Memtable switch count: 0
		Local read count: 0
		Local read latency: NaN ms
		Local write count: 429645
		Local write latency: 0.007 ms
		Pending flushes: 0
		Bloom filter false positives: 0
		Bloom filter false ratio: 0.00000
		Bloom filter space used: 0
		Bloom filter off heap memory used: 0
		Index summary off heap memory used: 0
		Compression metadata off heap memory used: 0
		Compacted partition minimum bytes: 0
		Compacted partition maximum bytes: 0
		Compacted partition mean bytes: 0
		Average live cells per slice (last five minutes): 0.0
		Maximum live cells per slice (last five minutes): 0.0
		Average tombstones per slice (last five minutes): 0.0
		Maximum tombstones per slice (last five minutes): 0.0

----------------
.......
.....
```
##clearsnapshot
Removes one or more snapshots.

##compact
Forces a major compaction on one or more tables.

##decommission
Deactivates a node by streaming its data to another node.

##describecluster
Provide the name

##describering	

##disablegossip
Disables the gossip protocol.

##enablegossip
Enables the gossip portocol

##flush
Flushes one or more tables from the memtable.

##getendpoints	

##gossipinfo
Provides the gossip information for the cluster.

##info
Provides node information

##netstats
Provides network information about the host.

##refresh
Loads newly placed SSTables onto the system without a restart.

##repair
Repairs one or more tables.

##ring
Provides node status and information about the ring.