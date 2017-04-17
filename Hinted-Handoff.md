## Abstract
Hinted Handoff is a feature that allows replaying failed writes. The mutation and the destination replica are saved in a log and replayed later according to the feature configuration. 

## Hinted Handoff Configuration Parameters 
 * hinted_handoff_enabled: Enabled or disables the Hinted Handoff feature completely.
 * hinted_handoff_disabled_datacenters: Disable the feature for the given DCs.
 * max_hint_window_in_ms: Don't generate hints if the destination Node has been down for more than this value. The hits should resume once the Node is seen up (and went down).
 * hinted_handoff_throttle_in_kb: Maximum throttle in KB per shard.
 * hints_directory: Directory where scylla will store hints. By default `$SCYLLA_HOME/data/hints`
 * hints_flush_period_in_ms: How often hints are flushed from internal buffers to disk.
 * max_hints_file_size_in_mb: Maximum hints file size.
 * hints_compression: Compression to apply to hints files. By default, hints files are stored uncompressed.
 * max_hints_in_progress: maximum amount of pending hint writes per shard. By default 128 (as in Origin). Origin also limits the maximum amount of pending hint writes to a specific destination by a single request. This solves the "RP problem".
 * 