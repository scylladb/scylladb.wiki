# The NodeTool command 2.1.8
The nodetool is a command line utility that uses the JMX API to query a node and perform actions on it.
This document describes the supported nodetool commands and output, note that due to the different implementation, there could be some minor changes between Scylla and Cassandra.

## cfhistograms
Provides statistics about a table that could be used to plot a frequency function.

##cfstats
Provides statistics about tables.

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