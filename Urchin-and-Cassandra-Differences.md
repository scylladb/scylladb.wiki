## CQL

* ``ALTER [KEYSPACE|TABLE|TYPE|USER]`` is not supported.
* ``CREATE [TRIGGER|TYPE|USER]`` is not supported.
* ``DROP [INDEX|KEYSPACE|TABLE|TRIGGER|TYPE|USER]`` is not supported.
* ``GRANT`` is not supported.
* ``LIST [PERMISSIONS|USERS]`` is not supported.
* ``REVOKE`` is not supported.
* ``TRUNCATE`` is not supported.
* ```CREATE TABLE with```
  * ```durable_writes``` is not supported
  * ```caching``` is not supported
  * ```populate_io_cache_on_flush``` is not supported

## Data Types
* counters are not supported

## CQL binary protocol

* ``REGISTER`` is not supported.
* ``AUTHENTICATE`` and ``AUTH_RESPONSE`` is not supported.
* Compression is not supported.