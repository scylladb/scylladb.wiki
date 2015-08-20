# Scylla 0.9 Compatibility Matrix

* NA - Not Available in Scylla
* NC - Available, not compatible with Apache Cassandra 

### Interfaces
| Apache Cassandra  | Version | Comments |
| ------------- |-------------|----------|
| CQL   | CQL spec 3.2.0, Native protocol v3 (C* 2.1.8) | More below |
| Thrift | NA |
| SSTable format | 2.1.8 |
| JMX | 2.1.8 | More Below |
| Configuration (cassandra.yaml) | 2.1.8 | More below |
| Log | NC |
| Gossip and internal streaming | NC |
| SSL | NA |


### Tools
| Apache Cassandra  | Version | Comments |
| ------------- |-------------|----------|
| CQLSh   | 5.0.1. (C* 2.1.8) |
| node tool   | 2.1.8 |
| cassandra-stress | 2.1.8 | Modify to support CQL only |

### Features

| Feature  | Options | Support
| ------------- |-------------|----------|
| Consistency Level (read and write) |
| | Any | Yes
| |  One | Yes
| |  Two | Yes
| |  Three | Yes
| |  Quorum | Yes
| | All | Yes
| |  Local One | NA
| |  Local Qurum | NA
| |  Each quorum | NA
| | SERIAL | NA
| | LOCAL_SERIAL | NA
| row / key cache || NC (see here for more) |
| Secondary Index || NA |
| Super Column  || NA |
| replica placement strategy |
| | SimpleStrategy | Yes |
| | NetworkTopologyStrategy | Yes |
| Snitch |
| | SimpleSnitch | Yes |
| |  RackInferringSnitch | Yes |
| |  PropertyFileSnitch | NA |
| |  GossipingPropertyFileSnitch | Yes |
| | Dynamic snitching | NA |
| |  EC2Snitch | NA|
| |  EC2MultiRegionSnitch | NA|
| |  GoogleCloudSnitch | NA |
| |  CloudstackSnitch | NA |
| Partitioner |
| | Murmur3Partitioner (default) | Yes|
| | RandomPartitioner | NA |
| | OrderPreservingPartitioner | NA |
| | ByteOrderedPartitioner | NA |
| | CollatingOrderPreservingPartitioner | NA |
| Protocol options |
| | Compression | NA |
| Encryption | | NA |
| Authentication | | NA |
| Authorization | | NA |
| vNode Enable | | Yes, default |
| vNode Disable | | NA |
| Lightweight transactions | | NA |
| Triggers | | NA |
|  Batch Requests | | Yes (not including conditional updates) |
|  Counters | | NA |
| Time to live (TTL) | | Yes |
| Repair | |  (see nodetool form more)
| | sequential | Yes |
| | parallel | Yes |
| | Incremental | NA |
| Snapshot | | Yes (see nodetool form more)  |
| Restore | | Yes  (see nodetool form more) |

### CQL

| Feature  | Options | Support
| ------------- |-------------|----------|
| CREATE KEYSPACE | | Yes
| | WITH REPLICATION | Yes
| | DURABLE_WRITES | NA
| | IF NOT EXISTS | Yes
| CREATE TABLE | | Yes
| | Primary key column | Yes
| | compound primary key  | Yes
| | composite partition key  | Yes
| | clustering order  | Yes
| | static column  | Yes
| ALTER KEYSPACE | | NA
| ALTER TABLE | | NA
| CREATE TABLE | | Yes
| |  Compaction | Yes
| |  Compression | Yes
| ALTER TYPE | | NA
| ALTER USER | | NA
| BATCH | | Yes
| CREATE INDEX | | NA
| CREATE TRIGGER | | NA
| DROP INDEX | | NA
| DROP KEYSPACE | | Yes
| DROP TABLE | | Yes
| DROP TRIGGER | | Yes
| DROP TYPE | | Yes
| DROP USER | | NA
| GRANT | | NA
| INSERT | | Yes
| |  Prepared Statements | Yes
| LIST PERMISSIONS | | NA
| LIST USERS | | NA
| REVOKE | | NA
| SELECT | | Yes
| TRUNCATE | | Yes
| UPDATE | | Yes
| USE | | Yes

### JMX
TBD - list of available MBeans

### Nodetool
TBD - list of available commands / options