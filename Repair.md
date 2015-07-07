# Introduction

Cassandra keeps several replicas (_replication factor_) for each key range, on several different machines. These replicas are in danger of becoming slightly out of sync with each other, e.g., when one replicate is briefly unavailable while writes are done to the other replicas, or when a transient network problem caused a write not to reach one replica, despite being ready and willing to accept requests.

Cassandra employs three mechanisms to solve this problem:
1. **Hinted handoff**,

The third mechanism is the topic of this document. The other two are discussed in [[Hinted Handoff]] and [[Read Repair]].


# Sources

1. [https://wiki.apache.org/cassandra/AntiEntropy](https://wiki.apache.org/cassandra/AntiEntropy)
2. [http://wiki.apache.org/cassandra/ReadRepair](http://wiki.apache.org/cassandra/ReadRepair)
3. [https://wiki.apache.org/cassandra/HintedHandoff](https://wiki.apache.org/cassandra/HintedHandoff)