# Scylla Compatibility Matrix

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
| SSL | NC |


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
| |  Local One | Yes
| |  Local Qurum | Yes
| |  Each quorum | Yes
| | SERIAL | NA
| | LOCAL_SERIAL | NA
| row / key cache || NC (see [here](http://www.scylladb.com/technology/memory/#the-scylla-row-cache) for more) |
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
| |  EC2Snitch | Yes|
| |  EC2MultiRegionSnitch | Yes|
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
| | Encryption | Yes |
| | Authentication | Yes |
| | Authorization | Yes |
| vNode Enable | | Yes, default |
| vNode Disable | | NA |
| Lightweight transactions | | NA |
| Triggers | | NA |
|  Batch Requests | | Yes (not including conditional updates) |
|  Counters | | NA |
| User Define Types | | NA |
| User Define Functions | | NA |
| Time to live (TTL) | | Yes |
| Repair | |  
| | sequential | NA |
| | parallel | Yes |
| | Incremental | NA |
| Backup / Restore
| | Snapshot | Yes |
| | Incremental backup | Yes |
| | Restore | | Yes  |

### CQL

| Feature  | Options | Support
| ------------- |-------------|----------|
| CREATE KEYSPACE | | Yes
| | WITH REPLICATION | Yes (see below)
| | DURABLE_WRITES | Yes
| | IF NOT EXISTS | Yes
| CREATE KEYSPACE REPLICATION Class
| | SimpleStrategy | Yes
| | NetworkTopologyStrategy | Yes
| | OldNetworkTopologyStrategy | NA
| CREATE TABLE | | Yes
| | Primary key column | Yes
| | compound primary key  | Yes
| | composite partition key  | Yes
| | clustering order  | Yes
| | static column  | Yes
| CREATE TABLE Att| | Yes
| | bloom_filter_fp_chance | Yes
| | caching	| NA (ignored)
| | comment | Yes
| | compaction | Yes (see below)
| | compression | Yes (see below)
| | dclocal_read_repair_chance | Yes
| | default_time_to_live | Yes
| | gc_grace_seconds | Yes
| | index_interval | NA
| | max_index_interval | Yes
| | memtable_flush_period_in_ms | NA (ignored)
| | min_index_interval | Yes
| | populate_io_cache_on_flush | NA
| | read_repair_chance | Yes
| | replicate_on_write | NA
| | speculative_retry | `ALWAYS`, `NONE`
| CREATE TABLE compaction 
| | SizeTieredCompactionStrategy (STCS) | Yes
| | LeveledCompactionStrategy (LCS) | Yes
| | DateTieredCompactionStrategy (DTCS) | NA
| STCS Atts
| | bucket_high | Yes
| | bucket_low | Yes
| | cold_reads_to_omit | Yes
| | enabled | NA
| | max_threshold | Yes
| | min_threshold |  Yes
| | min_sstable_size | Yes
| | tombstone_compaction_interval | NA
| | tombstone_threshold | NA
| | unchecked_tombstone_compaction | NA
| LCS Atts
| | Compaction Subproperties | NA
| | enabled | NA
| | sstable_size_in_mb | NA (Hard-coded to 160 MB)
| | tombstone_compaction_interval | NA
| | tombstone_threshold | NA
| | unchecked_tombstone_compaction | NA
| DTCS Atts
| | base_time_seconds | NA
| | enabled | NA
| | max_sstable_age_days | NA
| | max_threshold | NA
| | min_threshold | NA
| | timestamp_resolution | NA
| | tombstone_compaction_interval | NA
| | tombstone_threshold | NA
| | unchecked_tombstone_compaction | NA
| CREATE TABLE compression
| | sstable_compression LZ4Compressor | Yes
| | sstable_compression SnappyCompressor | Yes
| | sstable_compression DeflateCompressor | Yes
| | chunk_length_kb | Yes
| | crc_check_chance | NA
| CREATE TABLE compression | 
| ALTER KEYSPACE | | NA
| ALTER TABLE | | NA
| ALTER TYPE | | NA
| ALTER USER | | NA
| BATCH | | Yes
| CREATE INDEX | | NA
| CREATE TRIGGER | | NA
| DROP INDEX | | NA
| DROP KEYSPACE | | Yes
| DROP TABLE | | Yes
| DROP TRIGGER | | NA
| DROP TYPE | | NA
| DROP USER | | NA
| GRANT | | NA
| INSERT | | Yes
| Prepared Statements | | Yes
| LIST PERMISSIONS | | NA
| LIST USERS | | NA
| REVOKE | | NA
| SELECT | | Yes
| TRUNCATE | | Yes
| UPDATE | | Yes
| USE | | Yes

### JMX
[MBean Support Status](https://github.com/scylladb/scylla/wiki/MBean-Support)

### Nodetool
[Nodetool Support Status](https://github.com/scylladb/scylla/wiki/Nodetool-Compatibility-Matrix)

## CQL binary protocol

* ``REGISTER`` is not supported.
* ``AUTHENTICATE`` and ``AUTH_RESPONSE`` is not supported.
* Compression is not supported.