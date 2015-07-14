There's two modes of schema distribution:

* Push
* Pull

Push happens whenever a schema is changed (e.g. ``CREATE KEYSPACE``) via migration manager. This makes schema changes visible across all available nodes in the cluster. The local node sends schema change mutations in a ``DEFINITIONS_UPDATE`` message to all live members. Each node that receives the message, applies the mutations via schema merging.