## Metrics change
In Scylla version 1.7 we completed a major migration of our metrics reporting. 

The main change was moving away from collectd as the main reporting mechanism and uses a general metric layer with multiple interfaces. We still support collectd, but now Prometheus is the preferred way for metrics reporting.

When doing this move to the general layer, we made changes to the names. We moved away from the collectd naming convention, to a form more like Prometheus.

Each metric belongs to a group (in collectd it is mapped to an instance) and has a name (collect type_instance), the number of collectd types was reduced, and for the most part, it's either gauge or derived.

Labels are now supported in Prometheus, in collectd, label values are concatenated to the the type_instance.

### Collectd type change

Collectd in the table bellow are on the form of: instance_id, type_instance, type


| Version 1.6 | Version 1.7|
--------------|-----|
|batchlog_manager total_operations_total write replay attempts total_operations|batchlog_manager total_write_replay_attempts derive
|cache bytes_total bytes|cache total bytes
|cache bytes_used bytes|cache used bytes
|cache objects_partitions objects|cache partitions objects
|cache total_operations_concurrent_misses_same_key total_operations|cache concurrent_misses_same_key total_operations
|cache total_operations_evictions total_operations|cache evictions total_operations
|cache total_operations_hits total_operations|cache hits total_operations
|cache total_operations_insertions total_operations|cache insertions total_operations
|cache total_operations_merges total_operations|cache merges total_operations
|cache total_operations_misses total_operations|cache misses total_operations
|cache total_operations_removals total_operations|cache removals total_operations
|cache total_operations_uncached_wide_partitions total_operations|cache uncached_wide_partitions total_operations
|cache total_operations_wide_partition_evictions total_operations|cache wide_partition_evictions total_operations
||cache wide_partition_mispopulations total_operations
|commitlog memory_buffer_list_bytes memory|commitlog memory_buffer_bytes gauge
|commitlog memory_total_size memory|commitlog disk_total_bytes gauge
|commitlog queue_length_allocating_segments queue_length|commitlog allocating_segments gauge
|commitlog queue_length_pending_allocations queue_length|commitlog pending_allocations gauge
|commitlog queue_length_pending_flushes queue_length|commitlog pending_flushes gauge
|commitlog queue_length_segments queue_length|commitlog segments gauge
|commitlog queue_length_unused_segments queue_length|commitlog unused_segments gauge
|commitlog total_bytes_slack total_bytes|commitlog slack derive
|commitlog total_bytes_written total_bytes|commitlog bytes_written derive
|commitlog total_operations_alloc total_operations|commitlog alloc derive
|commitlog total_operations_cycle total_operations|commitlog cycle derive
|commitlog total_operations_flush_limit_exceeded total_operations|commitlog flush_limit_exceeded derive
|commitlog total_operations_flush total_operations|commitlog flush derive
|commitlog total_operations_requests_blocked_memory total_operations|commitlog requests_blocked_memory derive
|compaction_manager objects_compactions objects|compaction_manager compactions gauge
|cql total_operations_batches total_operations|cql batches derive
|cql total_operations_deletes total_operations|cql deletes derive
|cql total_operations_inserts total_operations|cql inserts derive
|cql total_operations_reads total_operations|cql reads derive
|cql total_operations_updates total_operations|cql updates derive
||cql batches_unlogged_from_logged derive
||cql batches_pure_logged derive
||cql batches_pure_unlogged derive
||cql statements_in_batches derive
|database bytes_total_result_memory bytes|database total_result_bytes gauge
|database queue_length_active_reads queue_length|database active_reads_system_keyspace gauge
|database queue_length_active_reads_system_keyspace queue_length|database active_reads gauge
|database queue_length_queued_reads queue_length|database queued_reads_system_keyspace gauge
|database queue_length_queued_reads_system_keyspace queue_length|database queued_reads gauge
|database queue_length_requests_blocked_memory queue_length|database requests_blocked_memory gauge
|database total_operations_clustering_filter_count total_operations|database clustering_filter_count derive
|database total_operations_clustering_filter_fast_path_count total_operations|database clustering_filter_fast_path_count derive
|database total_operations_clustering_filter_sstables_checked total_operations|database clustering_filter_sstables_checked derive
|database total_operations_clustering_filter_surviving_sstables total_operations|database clustering_filter_surviving_sstables derive
|database total_operations_requests_blocked_memory total_operations|database requests_blocked_memory derive
|database total_operations_short_data_queries total_operations|database short_data_queries derive
|database total_operations_short_mutation_queries total_operations|database short_mutation_queries derive
|database total_operations_sstable_read_queue_overloads total_operations|database sstable_read_queue_overloads derive
|database total_operations_total_reads_failed total_operations|database total_reads_failed derive
|database total_operations_total_reads total_operations|database total_reads derive
|database total_operations_total_writes_failed total_operations|database total_writes_failed derive
|database total_operations_total_writes_timedout total_operations|database total_writes_timedout derive
|database total_operations_total_writes total_operations|database total_writes derive
|gossip derive_heart_beat_version derive|gossip heart_beat derive
|httpd connections_http-connections connections|httpd connections_total derive
|httpd current_connections_current current_connections|httpd connections_current gauge
|httpd http_requests_served http_requests|httpd requests_served derive
|io_queue delay_commitlog delay|io_queue commitlog_delay gauge
|io_queue delay_compaction delay|io_queue compaction_delay gauge
|io_queue delay_default delay|io_queue default_delay gauge
|io_queue delay_memtable_flush delay|io_queue memtable_flush_delay gauge
|io_queue delay_query delay|io_queue query_delay gauge
|io_queue derive_commitlog derive|io_queue commitlog_total_bytes derive
|io_queue derive_compaction derive|io_queue compaction_total_bytes derive
|io_queue derive_default derive|io_queue default_total_bytes derive
|io_queue derive_memtable_flush derive|io_queue memtable_flush_total_bytes derive
|io_queue derive_query derive|io_queue query_total_bytes derive
|io_queue queue_length_commitlog queue_length|io_queue commitlog_queue_length queue_length
|io_queue queue_length_compaction queue_length|io_queue compaction_queue_length queue_length
|io_queue queue_length_default queue_length|io_queue default_queue_length queue_length
|io_queue queue_length_memtable_flush queue_length|io_queue memtable_flush_queue_length queue_length
|io_queue queue_length_query queue_length|io_queue query_queue_length queue_length
|io_queue total_operations_commitlog total_operations|io_queue commitlog_total_operations derive
|io_queue total_operations_compaction total_operations|io_queue compaction_total_operations derive
|io_queue total_operations_default total_operations|io_queue default_total_operations derive
|io_queue total_operations_memtable_flush total_operations|io_queue memtable_flush_total_operations derive
|io_queue total_operations_query total_operations|io_queue query_total_operations derive
|lsa bytes_free_space_in_zones bytes|lsa free_space_in_zones gauge
|lsa bytes_large_objects_total_space bytes|lsa large_objects_total_space_bytes gauge
|lsa bytes_non_lsa_used_space bytes|lsa non_lsa_used_space_bytes gauge
|lsa bytes_small_objects_total_space bytes|lsa small_objects_total_space_bytes gauge
|lsa bytes_small_objects_used_space bytes|lsa small_objects_used_space_bytes gauge
|lsa bytes_total_space bytes|lsa total_space_bytes gauge
|lsa bytes_used_space bytes|lsa used_space_bytes gauge
|lsa objects_zones objects|lsa zones gauge
|lsa operations_segments_compacted operations|lsa segments_compacted derive
|lsa operations_segments_migrated operations|lsa segments_migrated derive
|lsa percent_occupancy percent|lsa occupancy gauge
|memory bytes_dirty bytes|memory dirty_bytes gauge
|memory bytes_regular_dirty bytes|memory regular_dirty_bytes gauge
|memory bytes_regular_virtual_dirty bytes|memory regular_virtual_dirty_bytes gauge
|memory bytes_streaming_dirty bytes|memory streaming_dirty_bytes gauge
|memory bytes_streaming_virtual_dirty bytes|memory streaming_virtual_dirty_bytes gauge
|memory bytes_system_dirty bytes|memory system_dirty_bytes gauge
|memory bytes_system_virtual_dirty bytes|memory system_virtual_dirty_bytes gauge
|memory bytes_virtual_dirty bytes|memory virtual_dirty_bytes gauge
|memory memory_allocated_memory memory|memory allocated_memory bytes
|memory memory_free_memory memory|memory free_memory bytes
|memory memory_total_memory memory|memory total_memory bytes
|memory objects_malloc objects|memory malloc_live_objects gauge
|memory total_operations_cross_cpu_free total_operations|memory cross_cpu_free_operations derive
|memory total_operations_free total_operations|memory free_operations derive
|memory total_operations_malloc total_operations|memory malloc_operations derive
|memory total_operations_reclaims total_operations|memory reclaims_operations derive
|memtables bytes_pending_flushes bytes|memtables pending_flushes_bytes gauge
|memtables queue_length_pending_flushes queue_length|memtables pending_flushes gauge
|query_processor total_operations_statements_prepared total_operations|query_processor statements_prepared derive
|reactor derive_aio-read-bytes derive|reactor aio_bytes_read total_bytes
|reactor derive_aio-write-bytes derive|reactor aio_bytes_write total_bytes
|reactor derive_busy_ns derive|reactor cpu_busy_ns derive
|reactor fstream_read_bytes_blocked derive|reactor fstream_read_bytes_blocked derive
|reactor fstream_read_bytes derive|reactor fstream_read_bytes derive
|reactor fstream_reads_ahead_bytes_discarded derive|reactor fstream_reads_ahead_bytes_discarded derive
|reactor fstream_reads_aheads_discarded counter|reactor fstream_reads_aheads_discarded counter
|reactor fstream_reads_blocked counter|reactor fstream_reads_blocked counter
|reactor fstream_reads counter|reactor fstream_reads counter
|reactor gauge_load gauge|reactor utilization gauge
|reactor gauge_queued-io-requests gauge|reactor io_queue_requests gauge
|reactor queue_length_tasks-pending queue_length|reactor tasks_pending gauge
|reactor queue_length_timers-pending queue_length|reactor timers_pending derive
|reactor total_operations_aio-reads total_operations|reactor aio_reads derive
|reactor total_operations_aio-writes total_operations|reactor aio_writes derive
|reactor total_operations_c++exceptions total_operations|reactor cpp_exceptions derive
|reactor total_operations_fsyncs total_operations|reactor fsyncs derive
|reactor total_operations_io-threaded-fallbacks total_operations|reactor io_threaded_fallbacks derive
|reactor total_operations_logging_failures total_operations|reactor logging_failures derive
|reactor total_operations_tasks-processed total_operations|reactor polls derive
||reactor tasks_processed derive
|storage_proxy_coordinator background_reads queue_length|storage_proxy_coordinator background_reads queue_length
|storage_proxy_coordinator background_write_bytes bytes|storage_proxy_coordinator background_write_bytes bytes
|storage_proxy_coordinator background_writes queue_length|storage_proxy_coordinator background_writes queue_length
|storage_proxy_coordinator canceled_read_repairs total_operations|storage_proxy_coordinator canceled_read_repairs total_operations
|storage_proxy_coordinator completed_data_reads_local_node derive|storage_proxy_coordinator completed_reads_local_node-data derive
|storage_proxy_coordinator completed_digest_reads_local_node derive|storage_proxy_coordinator completed_reads_local_node-digest derive
|storage_proxy_coordinator completed_mutation_data_reads_local_node derive|storage_proxy_coordinator completed_reads_local_node-mutation_data derive
||storage_proxy_coordinator foreground_reads queue_length
|storage_proxy_coordinator foreground_writes queue_length|storage_proxy_coordinator foreground_writes queue_length
|storage_proxy_coordinator queued_write_bytes bytes|storage_proxy_coordinator queued_write_bytes bytes
|storage_proxy_coordinator data_read_errors_local_node derive|storage_proxy_coordinator read_errors_local_node-data derive
|storage_proxy_coordinator data_reads_local_node derive|storage_proxy_coordinator reads_local_node-data derive
|storage_proxy_coordinator digest_read_errors_local_node derive|storage_proxy_coordinator read_errors_local_node-digest derive
|storage_proxy_coordinator digest_reads_local_node derive|storage_proxy_coordinator reads_local_node-digest derive
|storage_proxy_coordinator mutation_data_read_errors_local_node derive|storage_proxy_coordinator read_errors_local_node-mutation_data derive
|storage_proxy_coordinator mutation_data_reads_local_node derive|storage_proxy_coordinator reads_local_node-mutation_data derive
|storage_proxy_coordinator range_timeouts total_operations|storage_proxy_coordinator range_timeouts total_operations
|storage_proxy_coordinator range_unavailable total_operations|storage_proxy_coordinator range_unavailable total_operations
|storage_proxy_coordinator read_repair_write_attempts_local_node derive|storage_proxy_coordinator read_repair_write_attempts_local_node-mutation_data derive
|storage_proxy_coordinator read_retries total_operations|storage_proxy_coordinator read_retries total_operations
|storage_proxy_coordinator reads queue_length|
|storage_proxy_coordinator read_timeouts total_operations|storage_proxy_coordinator read_timeouts total_operations
|storage_proxy_coordinator read_unavailable total_operations|storage_proxy_coordinator read_unavailable total_operations
|storage_proxy_coordinator throttled_writes queue_length|storage_proxy_coordinator throttled_writes queue_length
|storage_proxy_coordinator throttled_writes total_operations|storage_proxy_coordinator throttled_writes total_operations
|storage_proxy_coordinator total_write_attempts_local_node derive|storage_proxy_coordinator total_write_attempts_local_node-mutation_data derive
|storage_proxy_coordinator write_errors_local_node derive|storage_proxy_coordinator write_errors_local_node-mutation_data derive
|storage_proxy_coordinator write_timeouts total_operations|storage_proxy_coordinator write_timeouts total_operations
|storage_proxy_coordinator write_unavailable total_operations|storage_proxy_coordinator write_unavailable total_operations
|storage_proxy_replica forwarded_mutations total_operations|storage_proxy_replica forwarded_mutations total_operations
|storage_proxy_replica forwarding_errors total_operations|storage_proxy_replica forwarding_errors total_operations
|storage_proxy_replica received_mutations total_operations|storage_proxy_replica received_mutations total_operations
||storage_proxy_replica reads-data total_operations
||storage_proxy_replica reads-digest total_operations
||storage_proxy_replica reads-mutation_data total_operations
|streaming derive_total_incoming_bytes derive|
|streaming derive_total_outgoing_bytes derive|
|thrift connections_thrift-connections connections|
|thrift current_connections_current current_connections|
|thrift total_requests_served total_requests|
|tracing_keyspace_helper total_operations_bad_column_family_errors total_operations|streaming total_incoming_bytes derive
|tracing_keyspace_helper total_operations_tracing_errors total_operations|streaming total_outgoing_bytes derive
|tracing queue_length_active_sessions queue_length|thrift thrift-connections derive
|tracing queue_length_cached_records queue_length|thrift current_connections gauge
|tracing queue_length_flushing_records queue_length|thrift served derive
|tracing queue_length_pending_for_write_records queue_length|tracing_keyspace_helper bad_column_family_errors derive
|tracing total_operations_dropped_records total_operations|tracing_keyspace_helper tracing_errors derive
|tracing total_operations_dropped_sessions total_operations|tracing active_sessions gauge
|tracing total_operations_trace_errors total_operations|tracing cached_records gauge
|tracing total_operations_trace_records_count total_operations|tracing flushing_records gauge
||tracing pending_for_write_records gauge
||tracing dropped_records derive
||tracing dropped_sessions derive
||tracing trace_errors derive
||tracing trace_records_count derive
|transport connections_cql-connections connections|transport cql-connections derive
|transport current_connections_current current_connections|transport current_connections gauge
|transport queue_length_requests_blocked_memory queue_length|transport requests_blocked_memory gauge
|transport queue_length_requests_serving queue_length|transport requests_serving gauge
|transport total_requests_requests_served total_requests|transport requests_served derive

### Prometheus name change

Promehtues metrics are shown without the shard label for readablility.


| Version 1.6 | Version 1.7|
--------------|-----|
|batchlog_manager_total_operations_total write replay attempts{type=total_operations, shard=#cpu}|batchlog_manager_total_write_replay_attempts{type=derive, shard=0}
|cache_bytes_total{type=bytes, shard=#cpu}|cache_total{type=bytes, shard=0}
|cache_bytes_used{type=bytes, shard=#cpu}|cache_used{type=bytes, shard=0}
|cache_objects_partitions{type=objects, shard=#cpu}|cache_partitions{type=objects, shard=0}
|cache_total_operations_concurrent_misses_same_key{type=total_operations, shard=#cpu}|cache_concurrent_misses_same_key{type=total_operations, shard=0}
|cache_total_operations_evictions{type=total_operations, shard=#cpu}|cache_evictions{type=total_operations, shard=0}
|cache_total_operations_hits{type=total_operations, shard=#cpu}|cache_hits{type=total_operations, shard=0}
|cache_total_operations_insertions{type=total_operations, shard=#cpu}|cache_insertions{type=total_operations, shard=0}
|cache_total_operations_merges{type=total_operations, shard=#cpu}|cache_merges{type=total_operations, shard=0}
|cache_total_operations_misses{type=total_operations, shard=#cpu}|cache_misses{type=total_operations, shard=0}
|cache_total_operations_removals{type=total_operations, shard=#cpu}|cache_removals{type=total_operations, shard=0}
|cache_total_operations_uncached_wide_partitions{type=total_operations, shard=#cpu}|cache_uncached_wide_partitions{type=total_operations, shard=0}
|cache_total_operations_wide_partition_evictions{type=total_operations, shard=#cpu}|cache_wide_partition_evictions{type=total_operations, shard=0}
||cache_wide_partition_mispopulations{type=total_operations, shard=0}
|commitlog_memory_buffer_list_bytes{type=memory, shard=#cpu}|commitlog_memory_buffer_bytes{type=gauge, shard=0}
|commitlog_memory_total_size{type=memory, shard=#cpu}|commitlog_disk_total_bytes{type=gauge, shard=0}
|commitlog_queue_length_allocating_segments{type=queue_length, shard=#cpu}|commitlog_allocating_segments{type=gauge, shard=0}
|commitlog_queue_length_pending_allocations{type=queue_length, shard=#cpu}|commitlog_pending_allocations{type=gauge, shard=0}
|commitlog_queue_length_pending_flushes{type=queue_length, shard=#cpu}|commitlog_pending_flushes{type=gauge, shard=0}
|commitlog_queue_length_segments{type=queue_length, shard=#cpu}|commitlog_segments{type=gauge, shard=0}
|commitlog_queue_length_unused_segments{type=queue_length, shard=#cpu}|commitlog_unused_segments{type=gauge, shard=0}
|commitlog_total_bytes_slack{type=total_bytes, shard=#cpu}|commitlog_slack{type=derive, shard=0}
|commitlog_total_bytes_written{type=total_bytes, shard=#cpu}|commitlog_bytes_written{type=derive, shard=0}
|commitlog_total_operations_alloc{type=total_operations, shard=#cpu}|commitlog_alloc{type=derive, shard=0}
|commitlog_total_operations_cycle{type=total_operations, shard=#cpu}|commitlog_cycle{type=derive, shard=0}
|commitlog_total_operations_flush_limit_exceeded{type=total_operations, shard=#cpu}|commitlog_flush{type=derive, shard=0}
|commitlog_total_operations_flush{type=total_operations, shard=#cpu}|commitlog_flush_limit_exceeded{type=derive, shard=0}
|commitlog_total_operations_requests_blocked_memory{type=total_operations, shard=#cpu}|commitlog_requests_blocked_memory{type=derive, shard=0}
|compaction_manager_objects_compactions{type=objects, shard=#cpu}|compaction_manager_compactions{type=gauge, shard=0}
|cql_total_operations_batches{type=total_operations, shard=#cpu}|cql_batches{type=derive, shard=0}
|cql_total_operations_deletes{type=total_operations, shard=#cpu}|cql_deletes{type=derive, shard=0}
|cql_total_operations_inserts{type=total_operations, shard=#cpu}|cql_inserts{type=derive, shard=0}
|cql_total_operations_reads{type=total_operations, shard=#cpu}|cql_reads{type=derive, shard=0}
|cql_total_operations_updates{type=total_operations, shard=#cpu}|cql_updates{type=derive, shard=0}
||cql_batches_unlogged_from_logged{type=derive, shard=0}
||cql_batches_pure_logged{type=derive, shard=0}
||cql_batches_pure_unlogged{type=derive, shard=0}
||cql_statements_in_batches{type=derive, shard=0}
|database_bytes_total_result_memory{type=bytes, shard=#cpu}|database_total_result_bytes{type=gauge, shard=0}
|database_queue_length_active_reads_system_keyspace{type=queue_length, shard=#cpu}|database_active_reads_system_keyspace{type=gauge, shard=0}
|database_queue_length_active_reads{type=queue_length, shard=#cpu}|database_active_reads{type=gauge, shard=0}
|database_queue_length_queued_reads_system_keyspace{type=queue_length, shard=#cpu}|database_queued_reads_system_keyspace{type=gauge, shard=0}
|database_queue_length_queued_reads{type=queue_length, shard=#cpu}|database_queued_reads{type=gauge, shard=0}
|database_queue_length_requests_blocked_memory{type=queue_length, shard=#cpu}|database_requests_blocked_memory{type=gauge, shard=0}
|database_total_operations_clustering_filter_count{type=total_operations, shard=#cpu}|database_clustering_filter_count{type=derive, shard=0}
|database_total_operations_clustering_filter_fast_path_count{type=total_operations, shard=#cpu}|database_clustering_filter_fast_path_count{type=derive, shard=0}
|database_total_operations_clustering_filter_sstables_checked{type=total_operations, shard=#cpu}|database_clustering_filter_sstables_checked{type=derive, shard=0}
|database_total_operations_clustering_filter_surviving_sstables{type=total_operations, shard=#cpu}|database_clustering_filter_surviving_sstables{type=derive, shard=0}
|database_total_operations_requests_blocked_memory{type=total_operations, shard=#cpu}|database_requests_blocked_memory{type=derive, shard=0}
|database_total_operations_short_data_queries{type=total_operations, shard=#cpu}|database_short_data_queries{type=derive, shard=0}
|database_total_operations_short_mutation_queries{type=total_operations, shard=#cpu}|database_short_mutation_queries{type=derive, shard=0}
|database_total_operations_sstable_read_queue_overloads{type=total_operations, shard=#cpu}|database_sstable_read_queue_overloads{type=derive, shard=0}
|database_total_operations_total_reads_failed{type=total_operations, shard=#cpu}|database_total_reads_failed{type=derive, shard=0}
|database_total_operations_total_reads{type=total_operations, shard=#cpu}|database_total_reads{type=derive, shard=0}
|database_total_operations_total_writes_failed{type=total_operations, shard=#cpu}|database_total_writes_failed{type=derive, shard=0}
|database_total_operations_total_writes_timedout{type=total_operations, shard=#cpu}|database_total_writes_timedout{type=derive, shard=0}
|database_total_operations_total_writes{type=total_operations, shard=#cpu}|database_total_writes{type=derive, shard=0}
|gossip_derive_heart_beat_version{type=derive, shard=#cpu}|gossip_heart_beat{type=derive, shard=0}
|httpd_connections_http-connections{type=connections, shard=#cpu}|httpd_connections_total{type=derive, shard=0}
|httpd_current_connections_current{type=current_connections, shard=#cpu}|httpd_connections_current{type=gauge, shard=0}
|httpd_http_requests_served{type=http_requests, shard=#cpu}|httpd_requests_served{type=derive, shard=0}
|io_queue_delay_commitlog{type=delay, shard=#cpu}|io_queue_commitlog_delay{type=gauge, shard=0}
|io_queue_delay_compaction{type=delay, shard=#cpu}|io_queue_compaction_delay{type=gauge, shard=0}
|io_queue_delay_default{type=delay, shard=#cpu}|io_queue_default_delay{type=gauge, shard=0}
|io_queue_delay_memtable_flush{type=delay, shard=#cpu}|io_queue_memtable_flush_delay{type=gauge, shard=0}
|io_queue_delay_query{type=delay, shard=#cpu}|io_queue_query_delay{type=gauge, shard=0}
|io_queue_derive_commitlog{type=derive, shard=#cpu}|io_queue_commitlog_total_bytes{type=derive, shard=0}
|io_queue_derive_compaction{type=derive, shard=#cpu}|io_queue_compaction_total_bytes{type=derive, shard=0}
|io_queue_derive_default{type=derive, shard=#cpu}|io_queue_default_total_bytes{type=derive, shard=0}
|io_queue_derive_memtable_flush{type=derive, shard=#cpu}|io_queue_memtable_flush_total_bytes{type=derive, shard=0}
|io_queue_derive_query{type=derive, shard=#cpu}|io_queue_query_total_bytes{type=derive, shard=0}
|io_queue_queue_length_commitlog{type=queue_length, shard=#cpu}|io_queue_commitlog_queue_length{type=queue_length, shard=0}
|io_queue_queue_length_compaction{type=queue_length, shard=#cpu}|io_queue_compaction_queue_length{type=queue_length, shard=0}
|io_queue_queue_length_default{type=queue_length, shard=#cpu}|io_queue_default_queue_length{type=queue_length, shard=0}
|io_queue_queue_length_memtable_flush{type=queue_length, shard=#cpu}|io_queue_memtable_flush_queue_length{type=queue_length, shard=0}
|io_queue_queue_length_query{type=queue_length, shard=#cpu}|io_queue_query_queue_length{type=queue_length, shard=0}
|io_queue_total_operations_commitlog{type=total_operations, shard=#cpu}|io_queue_commitlog_total_operations{type=derive, shard=0}
|io_queue_total_operations_compaction{type=total_operations, shard=#cpu}|io_queue_compaction_total_operations{type=derive, shard=0}
|io_queue_total_operations_default{type=total_operations, shard=#cpu}|io_queue_default_total_operations{type=derive, shard=0}
|io_queue_total_operations_memtable_flush{type=total_operations, shard=#cpu}|io_queue_memtable_flush_total_operations{type=derive, shard=0}
|io_queue_total_operations_query{type=total_operations, shard=#cpu}|io_queue_query_total_operations{type=derive, shard=0}
|lsa_bytes_free_space_in_zones{type=bytes, shard=#cpu}|lsa_free_space_in_zones{type=gauge, shard=0}
|lsa_bytes_large_objects_total_space{type=bytes, shard=#cpu}|lsa_large_objects_total_space_bytes{type=gauge, shard=0}
|lsa_bytes_non_lsa_used_space{type=bytes, shard=#cpu}|lsa_non_lsa_used_space_bytes{type=gauge, shard=0}
|lsa_bytes_small_objects_total_space{type=bytes, shard=#cpu}|lsa_small_objects_total_space_bytes{type=gauge, shard=0}
|lsa_bytes_small_objects_used_space{type=bytes, shard=#cpu}|lsa_small_objects_used_space_bytes{type=gauge, shard=0}
|lsa_bytes_total_space{type=bytes, shard=#cpu}|lsa_total_space_bytes{type=gauge, shard=0}
|lsa_bytes_used_space{type=bytes, shard=#cpu}|lsa_used_space_bytes{type=gauge, shard=0}
|lsa_objects_zones{type=objects, shard=#cpu}|lsa_zones{type=gauge, shard=0}
|lsa_operations_segments_compacted{type=operations, shard=#cpu}|lsa_segments_compacted{type=derive, shard=0}
|lsa_operations_segments_migrated{type=operations, shard=#cpu}|lsa_segments_migrated{type=derive, shard=0}
|lsa_percent_occupancy{type=percent, shard=#cpu}|lsa_occupancy{type=gauge, shard=0}
|memory_bytes_dirty{type=bytes, shard=#cpu}|memory_dirty_bytes{type=gauge, shard=0}
|memory_bytes_regular_dirty{type=bytes, shard=#cpu}|memory_regular_dirty_bytes{type=gauge, shard=0}
|memory_bytes_regular_virtual_dirty{type=bytes, shard=#cpu}|memory_regular_virtual_dirty_bytes{type=gauge, shard=0}
|memory_bytes_streaming_dirty{type=bytes, shard=#cpu}|memory_streaming_dirty_bytes{type=gauge, shard=0}
|memory_bytes_streaming_virtual_dirty{type=bytes, shard=#cpu}|memory_streaming_virtual_dirty_bytes{type=gauge, shard=0}
|memory_bytes_system_dirty{type=bytes, shard=#cpu}|memory_system_dirty_bytes{type=gauge, shard=0}
|memory_bytes_system_virtual_dirty{type=bytes, shard=#cpu}|memory_system_virtual_dirty_bytes{type=gauge, shard=0}
|memory_bytes_virtual_dirty{type=bytes, shard=#cpu}|memory_virtual_dirty_bytes{type=gauge, shard=0}
|memory_memory_allocated_memory{type=memory, shard=#cpu}|memory_allocated_memory{type=bytes, shard=0}
|memory_memory_free_memory{type=memory, shard=#cpu}|memory_free_memory{type=bytes, shard=0}
|memory_memory_total_memory{type=memory, shard=#cpu}|memory_total_memory{type=bytes, shard=0}
|memory_objects_malloc{type=objects, shard=#cpu}|memory_malloc_live_objects{type=gauge, shard=0}
|memory_total_operations_cross_cpu_free{type=total_operations, shard=#cpu}|memory_cross_cpu_free_operations{type=derive, shard=0}
|memory_total_operations_free{type=total_operations, shard=#cpu}|memory_free_operations{type=derive, shard=0}
|memory_total_operations_malloc{type=total_operations, shard=#cpu}|memory_malloc_operations{type=derive, shard=0}
|memory_total_operations_reclaims{type=total_operations, shard=#cpu}|memory_reclaims_operations{type=derive, shard=0}
|memtables_bytes_pending_flushes{type=bytes, shard=#cpu}|memtables_pending_flushes{type=gauge, shard=0}
|memtables_queue_length_pending_flushes{type=queue_length, shard=#cpu}|memtables_pending_flushes_bytes{type=gauge, shard=0}
|query_processor_total_operations_statements_prepared{type=total_operations, shard=#cpu}|query_processor_statements_prepared{type=derive, shard=0}
|reactor_derive_aio-read-bytes{type=derive, shard=#cpu}|reactor_aio_bytes_read{type=total_bytes, shard=0}
|reactor_derive_aio-write-bytes{type=derive, shard=#cpu}|reactor_aio_bytes_write{type=total_bytes, shard=0}
|reactor_derive_busy_ns{type=derive, shard=#cpu}|reactor_cpu_busy_ns{type=derive, shard=0}
|reactor_fstream_read_bytes_blocked{type=derive, shard=0}|reactor_fstream_read_bytes_blocked{type=derive, shard=0}
|reactor_fstream_read_bytes{type=derive, shard=0}|reactor_fstream_read_bytes{type=derive, shard=0}
|reactor_fstream_reads_ahead_bytes_discarded{type=derive, shard=0}|reactor_fstream_reads_ahead_bytes_discarded{type=derive, shard=0}
|reactor_fstream_reads_aheads_discarded{type=counter, shard=0}|reactor_fstream_reads_aheads_discarded{type=counter, shard=0}
|reactor_fstream_reads_blocked{type=counter, shard=0}|reactor_fstream_reads_blocked{type=counter, shard=0}
|reactor_fstream_reads{type=counter, shard=0}|reactor_fstream_reads{type=counter, shard=0}
|reactor_gauge_load{type=gauge, shard=#cpu}|reactor_utilization{type=gauge, shard=0}
|reactor_gauge_queued-io-requests{type=gauge, shard=#cpu}|reactor_io_queue_requests{type=gauge, shard=0}
|reactor_queue_length_tasks-pending{type=queue_length, shard=#cpu}|reactor_tasks_pending{type=gauge, shard=0}
|reactor_queue_length_timers-pending{type=queue_length, shard=#cpu}|reactor_timers_pending{type=derive, shard=0}
|reactor_total_operations_aio-reads{type=total_operations, shard=#cpu}|reactor_aio_reads{type=derive, shard=0}
|reactor_total_operations_aio-writes{type=total_operations, shard=#cpu}|reactor_aio_writes{type=derive, shard=0}
|reactor_total_operations_c++exceptions{type=total_operations, shard=#cpu}|reactor_cpp_exceptions{type=derive, shard=0}
|reactor_total_operations_fsyncs{type=total_operations, shard=#cpu}|reactor_fsyncs{type=derive, shard=0}
|reactor_total_operations_io-threaded-fallbacks{type=total_operations, shard=#cpu}|reactor_io_threaded_fallbacks{type=derive, shard=0}
|reactor_total_operations_logging_failures{type=total_operations, shard=#cpu}|reactor_logging_failures{type=derive, shard=0}
|reactor_total_operations_tasks-processed{type=total_operations, shard=#cpu}|reactor_polls{type=derive, shard=0}
||reactor_tasks_processed{type=derive, shard=0}
|storage_proxy_coordinator_background_reads{type=queue_length, shard=0}|storage_proxy_coordinator_background_reads{"shard"="0"}
|storage_proxy_coordinator_background_write_bytes{type=bytes, shard=0}|storage_proxy_coordinator_background_write_bytes{"shard"="0"}
|storage_proxy_coordinator_background_writes{type=queue_length, shard=0}|storage_proxy_coordinator_background_writes{"shard"="0"}
|storage_proxy_coordinator_canceled_read_repairs{type=total_operations, shard=0}|storage_proxy_coordinator_canceled_read_repairs{"shard"="0"}
|storage_proxy_coordinator_completed_data_reads_local_node{type=derive, shard=0}|storage_proxy_coordinator_completed_reads_local_node{"op_type"="data","shard"="0"}
|storage_proxy_coordinator_completed_digest_reads_local_node{type=derive, shard=0}|storage_proxy_coordinator_completed_reads_local_node{"op_type"="digest","shard"="0"}
|storage_proxy_coordinator_completed_mutation_data_reads_local_node{type=derive, shard=0}|storage_proxy_coordinator_completed_reads_local_node{"op_type"="mutation_data","shard"="0"}
||storage_proxy_coordinator_foreground_reads{"shard"="0"}
|storage_proxy_coordinator_foreground_writes{type=queue_length, shard=0}|storage_proxy_coordinator_foreground_writes{"shard"="0"}
|storage_proxy_coordinator_queued_write_bytes{type=bytes, shard=0}|storage_proxy_coordinator_queued_write_bytes{"shard"="0"}
|storage_proxy_coordinator_data_read_errors_local_node{type=derive, shard=0}|storage_proxy_coordinator_read_errors_local_node{"op_type"="data","shard"="0"}
|storage_proxy_coordinator_data_reads_local_node{type=derive, shard=0}|storage_proxy_coordinator_reads_local_node{"op_type"="data","shard"="0"}
|storage_proxy_coordinator_digest_read_errors_local_node{type=derive, shard=0}|storage_proxy_coordinator_read_errors_local_node{"op_type"="digest","shard"="0"}
|storage_proxy_coordinator_digest_reads_local_node{type=derive, shard=0}|storage_proxy_coordinator_reads_local_node{"op_type"="digest","shard"="0"}
|storage_proxy_coordinator_mutation_data_read_errors_local_node{type=derive, shard=0}|storage_proxy_coordinator_read_errors_local_node{"op_type"="mutation_data","shard"="0"}
|storage_proxy_coordinator_mutation_data_reads_local_node{type=derive, shard=0}|storage_proxy_coordinator_reads_local_node{"op_type"="mutation_data","shard"="0"}
|storage_proxy_coordinator_range_timeouts{type=total_operations, shard=0}|storage_proxy_coordinator_range_timeouts{"shard"="0"}
|storage_proxy_coordinator_range_unavailable{type=total_operations, shard=0}|storage_proxy_coordinator_range_unavailable{"shard"="0"}
|storage_proxy_coordinator_read_repair_write_attempts_local_node{type=derive, shard=0}|storage_proxy_coordinator_read_repair_write_attempts_local_node{"op_type"="mutation_data","shard"="0"}
|storage_proxy_coordinator_read_retries{type=total_operations, shard=0}|storage_proxy_coordinator_read_retries{"shard"="0"}
|storage_proxy_coordinator_reads{type=queue_length, shard=0}|
|storage_proxy_coordinator_read_timeouts{type=total_operations, shard=0}|storage_proxy_coordinator_read_timeouts{"shard"="0"}
|storage_proxy_coordinator_read_unavailable{type=total_operations, shard=0}|storage_proxy_coordinator_read_unavailable{"shard"="0"}
|storage_proxy_coordinator_throttled_writes{type=queue_length, shard=0}|storage_proxy_coordinator_throttled_writes{"shard"="0"}
|storage_proxy_coordinator_throttled_writes{type=total_operations, shard=0}|storage_proxy_coordinator_throttled_writes{"shard"="0"}
|storage_proxy_coordinator_total_write_attempts_local_node{type=derive, shard=0}|storage_proxy_coordinator_total_write_attempts_local_node{"op_type"="mutation_data","shard"="0"}
|storage_proxy_coordinator_write_errors_local_node{type=derive, shard=0}|storage_proxy_coordinator_write_errors_local_node{"op_type"="mutation_data","shard"="0"}
|storage_proxy_coordinator_write_timeouts{type=total_operations, shard=0}|storage_proxy_coordinator_write_timeouts{"shard"="0"}
|storage_proxy_coordinator_write_unavailable{type=total_operations, shard=0}|storage_proxy_coordinator_write_unavailable{"shard"="0"}
|storage_proxy_replica_forwarded_mutations{type=total_operations, shard=0}|storage_proxy_replica_forwarded_mutations{"shard"="0"}
|storage_proxy_replica_forwarding_errors{type=total_operations, shard=0}|storage_proxy_replica_forwarding_errors{"shard"="0"}
|storage_proxy_replica_received_mutations{type=total_operations, shard=0}|storage_proxy_replica_received_mutations{"shard"="0"}
||storage_proxy_replica_reads{"op_type"="data","shard"="0"}
||storage_proxy_replica_reads{"op_type"="digest","shard"="0"}
||storage_proxy_replica_reads{"op_type"="mutation_data","shard"="0"}
|streaming_derive_total_incoming_bytes{type=derive, shard=#cpu}|
|streaming_derive_total_outgoing_bytes{type=derive, shard=#cpu}|
|thrift_connections_thrift-connections{type=connections, shard=#cpu}|
|thrift_current_connections_current{type=current_connections, shard=#cpu}|
|thrift_total_requests_served{type=total_requests, shard=#cpu}|
|tracing_keyspace_helper_total_operations_bad_column_family_errors{type=total_operations, shard=#cpu}|streaming_total_incoming_bytes{type=derive, shard=0}
|tracing_keyspace_helper_total_operations_tracing_errors{type=total_operations, shard=#cpu}|streaming_total_outgoing_bytes{type=derive, shard=0}
|tracing_queue_length_active_sessions{type=queue_length, shard=#cpu}|thrift_thrift-connections{type=derive, shard=0}
|tracing_queue_length_cached_records{type=queue_length, shard=#cpu}|thrift_current_connections{type=gauge, shard=0}
|tracing_queue_length_flushing_records{type=queue_length, shard=#cpu}|thrift_served{type=derive, shard=0}
|tracing_queue_length_pending_for_write_records{type=queue_length, shard=#cpu}|tracing_keyspace_helper_bad_column_family_errors{type=derive, shard=0}
|tracing_total_operations_dropped_records{type=total_operations, shard=#cpu}|tracing_keyspace_helper_tracing_errors{type=derive, shard=0}
|tracing_total_operations_dropped_sessions{type=total_operations, shard=#cpu}|tracing_active_sessions{type=gauge, shard=0}
|tracing_total_operations_trace_errors{type=total_operations, shard=#cpu}|tracing_cached_records{type=gauge, shard=0}
|tracing_total_operations_trace_records_count{type=total_operations, shard=#cpu}|tracing_flushing_records{type=gauge, shard=0}
||tracing_pending_for_write_records{type=gauge, shard=0}
||tracing_dropped_records{type=derive, shard=0}
||tracing_dropped_sessions{type=derive, shard=0}
||tracing_trace_errors{type=derive, shard=0}
||tracing_trace_records_count{type=derive, shard=0}
|transport_connections_cql-connections{type=connections, shard=#cpu}|transport_cql-connections{type=derive, shard=0}
|transport_current_connections_current{type=current_connections, shard=#cpu}|transport_current_connections{type=gauge, shard=0}
|transport_queue_length_requests_blocked_memory{type=queue_length, shard=#cpu}|transport_requests_blocked_memory{type=gauge, shard=0}
|transport_queue_length_requests_serving{type=queue_length, shard=#cpu}|transport_requests_serving{type=gauge, shard=0}
|transport_total_requests_requests_served{type=total_requests, shard=#cpu}|transport_requests_served{type=derive, shard=0}
