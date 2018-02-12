Cassandra 2.2 format is very similar to 2.1 format, it differs in file names (`la` format) and in a fix of an issue with parallel flushes of the same SSTable (`lb` format), this issue is related to CommitLog.

# la format
Related C* issue:  https://issues.apache.org/jira/browse/CASSANDRA-7443.

Goal of this change was to add support for changed file names and for more SSTables formats. First table format: *big* or *BigTable* was introduced. The format seems to be used to represent storage engine so there can be in theory more storage engines.

Old file names looked this way: `keyspace-table-version-generation-componentname` (like `xyz-events-ia-1-Data.db`). New file names look this way: `version-generation-format-componentname` (like `lb-1-big-Data.db`) . 