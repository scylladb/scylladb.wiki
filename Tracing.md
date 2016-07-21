### Motivation
Tracing is a ScyllaDB tool that is meant to help debugging and analysing the internal flows in the server. One example of such a flow is a CQL request processing. 

### How traces are stored?
Traces are stored in a `system_traces` keyspace for 24 hours, which consists of 2 tables with replication factor of 2:
```
CREATE TABLE system_traces.events (
    session_id uuid,
    event_id timeuuid,
    activity text,
    source inet,
    source_elapsed int,
    thread text,
    PRIMARY KEY (session_id, event_id)
)

CREATE TABLE system_traces.sessions (
    session_id uuid PRIMARY KEY,
    client inet,
    command text,
    coordinator inet,
    duration int,
    parameters map<text, text>,
    request text,
    started_at timestamp
)
```
Traces are created in a context of a `tracing session`. For instance, if we trace an `INSERT` CQL command, a tracing session with a unique ID (`session_id` column in the tables above) will be created and all trace points hit during the execution will be stored in a context of this session. And this defines the format in which tracing data is stored: 
* `sessions` table contains a single raw for each tracing session
* `events` table contains a single raw for each trace point.

If we need trace points for a specific session we may query `events` table for this session's ID (see examples below).

#### Descriptions of columns
`events` columns are quite straight forward. The most interesting among them are:

* session_id: ID of a session this trace
* event_id: ID of this specific trace entry
* activity: a trace message
* source: address of a Node where the trace entry has been created
* source_elapsed: a number of microseconds passed since the beginning of the tracing session on a specific Node (see examples below)
* thread: currently this contains a number of a shard on which this trace point has been taken


sessions columns are:

    command: it's a string representing an enum value from the following enum set: {NONE, QUERY, REPAIR}.
    client: address of a Client that has sent this query.
    coordinator: address of a coordinator that received this query from a Client.
    duration: the total duration of this tracing session from a begin() call till the session object destruction.
    parameters: this map contains string pairs that describe the query which may include:
        query string
        consistency level
        etc.
    request: is another field with a controversal name - it's not a query string as one could suggest - it's a short string describing the current query, like "Execute CQL3 query".
    started_at: is a timestamp taken when begin() is called.





### How to enable?
#### cqlsh
Users of a `cqlsh` may enable Tracing with `TRACING ON|OFF` command:
```
cqlsh> TRACING ON
Now Tracing is enabled
cqlsh> INSERT into keyspace1.standard1  (key, "C0") VALUES (0x12345679, bigintAsBlob(123456));

Tracing session: 227aff60-4f21-11e6-8835-000000000000

 activity                                                                                   | timestamp                  | source    | source_elapsed
--------------------------------------------------------------------------------------------+----------------------------+-----------+----------------
                                                                         Execute CQL3 query | 2016-07-21 11:57:21.238000 | 127.0.0.2 |              0
                                                                    Parsing a statement [1] | 2016-07-21 11:57:21.238335 | 127.0.0.2 |              1
                                                                 Processing a statement [1] | 2016-07-21 11:57:21.238405 | 127.0.0.2 |             71
 Creating write handler for token: 2309717968349690594 natural: {127.0.0.1} pending: {} [1] | 2016-07-21 11:57:21.238433 | 127.0.0.2 |             99
                                 Creating write handler with live: {127.0.0.1} dead: {} [1] | 2016-07-21 11:57:21.238439 | 127.0.0.2 |            105
                                                       Sending a mutation to /127.0.0.1 [1] | 2016-07-21 11:57:21.238490 | 127.0.0.2 |            156
                                                       Message received from /127.0.0.2 [0] | 2016-07-21 11:57:21.238562 | 127.0.0.1 |             17
                                                    Sending mutation_done to /127.0.0.2 [0] | 2016-07-21 11:57:21.238658 | 127.0.0.1 |            113
                                                              Mutation handling is done [0] | 2016-07-21 11:57:21.238675 | 127.0.0.1 |            130
                                                         Got a response from /127.0.0.1 [1] | 2016-07-21 11:57:21.238950 | 127.0.0.2 |            616
                                                        Mutation successfully completed [1] | 2016-07-21 11:57:21.238958 | 127.0.0.2 |            624
                                                   Done processing - preparing a result [1] | 2016-07-21 11:57:21.238962 | 127.0.0.2 |            628
                                                                           Request complete | 2016-07-21 11:57:21.238639 | 127.0.0.2 |            639
```


