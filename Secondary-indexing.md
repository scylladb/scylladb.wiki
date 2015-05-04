Introduce in Cassandra 0.7 
"Indexes on column values are called “secondary indexes,” to distinguish them from the index on the row key that all ColumnFamilies have. 
Secondary indexes allow querying by value and can be built in the background automatically without blocking reads or writes." [1] 

```
CREATE TABLE user_accounts (
    username text PRIMARY KEY,
    email text,
    password text,
    last_visited timestamp,
    country text
);
```

```
create index user_accounts_country on user_accounts(country);
```

```
select * from user_accounts where country = 'UK';
```

Implementation of secondary index is different than partitions (main) keys:
Secondary Index is always located at the same node as the data.
This mean that any query to a secondary key will ALWAYS query ALL nodes!
This makes Secondary Index useful in a very specific use cases, as covered here [2]

Aerospike have similar sec index mechanism [5]

The locality should allows the main row and the secondary to be written atomically (TODO: check C* code to validate). This will be harder if the key and data will be in two different nodes.

Known issues:
Secondary index can go out of sync, and the only way to fix it is rebuild [3][4]

- [1] http://www.datastax.com/dev/blog/whats-new-cassandra-07-secondary-indexes
- [2] http://www.wentnet.com/blog/?p=77
- [3] http://dev.nuclearrooster.com/2013/01/20/using-nodetool-to-rebuild-secondary-indexes-in-cassandra/
- [4] https://issues.apache.org/jira/browse/CASSANDRA-8712
- [5] https://www.aerospike.com/docs/architecture/secondary-index.html