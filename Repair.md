# Introduction

Cassandra keeps several replicas (_replication factor_) for each key range, on several different machines. These replicas are in danger of becoming slightly out of sync with each other, e.g., when one replicate is briefly unavailable while writes are done to the other replicas, or when a transient network problem caused a write not to reach one replica, despite being ready and willing to accept requests.

Cassandra employs three mechanisms to solve this problem:

1. **Hinted Handoff**: Another replica remembers for an unavailable node the new data it lost, and sends it again when the node becomes available again. See [[Hinted Handoff]].
2. **Read Repair**: For a percentage of the queries, Cassandra sends the query to several replicas, and if they send different responses, we determine the most up-to-date data (using the timestamps of data and tombstones) and repair the others. The actual implementation is more elaborate - only one replica sends a full response and the others (initially) just send digets - see [[Read Repair]] for more information.
3. **Repair** (a.k.a. Anti-Entropy Repair, or Node Repair) - the full data (or parts of it) is compared between the different replicas, and the most up-to-date version of each piece of data is resolved. While the previous approaches can fix most problems, this third mechanism can solve problems the first two can't.  This repair mechanism is the topic of this document.


# Sources

1. [https://wiki.apache.org/cassandra/AntiEntropy](https://wiki.apache.org/cassandra/AntiEntropy)
2. [http://wiki.apache.org/cassandra/ReadRepair](http://wiki.apache.org/cassandra/ReadRepair)
3. [https://wiki.apache.org/cassandra/HintedHandoff](https://wiki.apache.org/cassandra/HintedHandoff)
4. [http://www.slideshare.net/ClmentLARDEUR/deep-into-cassandra-data-repair-mechanisms](http://www.slideshare.net/ClmentLARDEUR/deep-into-cassandra-data-repair-mechanisms)