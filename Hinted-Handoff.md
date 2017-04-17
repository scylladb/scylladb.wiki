## Abstract
Hinted Handoff is a feature that allows replaying failed writes. The mutation and the destination replica are saved in a log and replayed later according to the feature configuration. 

## Hinted Handoff Configuration Parameters 
 * hinted_handoff_enabled: Enabled or disables the Hinted Handoff feature completely.
 * hinted_handoff_disabled_datacenters: Disable the feature for the given DCs.
 * max_hint_window_in_ms: Don't generate hints if the destination Node has been down for more than this value. The hits should resume once the Node is seen up (and went down).
 * hinted_handoff_throttle_in_kb: Maximum throttle in KB per shard.
 * hints_directory: Directory where scylla will store hints. By default `$SCYLLA_HOME/data/hints`