## What is jepsen
Jepsen is a testing suite that checks how a distributed system behaves in different networking conditions like networking failures, Node crashes, etc.
From [here](http://lucidworks.com/blog/2014/12/10/call-maybe-solrcloud-jepsen-flaky-networks/):

_Jepsen is a tool which simulates network partitions and tests how distributed data stores behave under them. Put in a simple way, Jepsen will cut off one or more nodes from talking to other nodes in a cluster while continuing to insert, update or lookup data during the partition as well as after the partition heals to find if they lose data, read inconsistent data or become unavailable._

_Why is this important? This is important because networks are unreliable. It’s not just the network; storage back pressure or heavy activity by your neighbour in a server running on the cloud can also manifest in slowdowns which are virtually indistinguishable from a network partition. Even in the best managed data centres, things go wrong; disks fail, switches malfunction, power supplies get shorted out, RAM modules die and a distributed system that runs on a large scale should strive to work around such issues as much as possible._

_Jepsen works by setting up the data store under test on 5 different hosts (typically Linux Containers on a single host for simplicity). It creates a client, for the data store under test, pointing to each of the 5 nodes to send requests. It also creates special client(s) called a “Nemesis” which instead of talking to a data store, wreak havoc in the cluster by, for example, cutting links between nodes using iptables. Then it proceeds to make requests concurrently against different nodes while alternately partitioning and healing the network. At the end of the test run, it heals the cluster, waits for the cluster to recover and then verifies whether the intermediate and final state of the system is as expected. It’s actually more complicated but this is enough for the purposes of this discussion._

### Cool! So how does this actually work?
* The classic jepsen setup (like ours) has 5 Debian containers: _n1, n2, n3, n4 and n5_.
* These are also names of the hosts jepsen is going to use.
* Each Debian instance above has a `root` user with a password `root`

## What do we have right now?
We have a ported Cassandra jepsen clone ( https://github.com/riptano/jepsen.git) that works with ScyllaDB ( https://github.com/vladzcloudius/jepsen.git, branch: scylladb-jepsen-1).

There is also an Amazon AMI with the whole environment set up and ready for running: ami-98a64ff8 in the Oregon TZ.
The AMI is based on a Ubuntu14.04 image.

### How do jepsen tests go?
Before each test jepsen does the following:

1. Cleans up the environment on each Node (`/root/wipe.sh`):
   1. Stops `scylla` if it is running (`killall scylla`).
   2. Cleans the `data` and `commitlog` directories.
2. Starts the ScyllaDB server on each Node (`/root/scylla-run.sh`).
3. Starts the scylla-jmx on each Node (`service scylla-jmx start`).
4. Start a `sidekick` background process if requested (e.g. `cassandra-stress`).  
5. Then the test goes as explained at [jepsen::design-overview](https://github.com/aphyr/jepsen#design-overview):
   1. 5 `Clients` are started. 
   2. `Clients` start to query a `Generator` for the next operation and execute it.
6. Finally the `Checker` verifies that the test went as expected.

There are a few templates for `Generators`. See [jepsen.generator](
https://github.com/aphyr/jepsen/blob/master/jepsen/src/jepsen/generator.clj) for more details.

### Tests we have so far
Jepsen tests are arranged into several (possibly intersecting) sets. For cassandra these are:

1. steady
2. **map**
3. **set**
4. mv (for "materialized views")
5. **batch**
6. lwt (for "light weight transactions")
7. **decommission**
8. counter
9. **clock**
10. **bootstrap**
11. **slow-network**

Items in bold are supported by ScyllaDB.
ScyllaDB currently doesn't support `steady` (because of `lwt`), `mv`, `lwt` and `counter` groups.

### Currently implemented (cassandra) `Clients`:
1. [CasRegisterClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/lwt.clj#L42): uses atomic operations we currently do not support.

2. [BatchSetClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/batch.clj#L39):
   1. Creates 2 tables (`a` and `b`) with 2 columns each [int(PK), int] with SimpleStrategy and RF 3.
   2. `add` invokes an atomic batch of two `INSERT`s - one into `a` and one into `b`; with CL `QUORUM`.
   3. `read` performs a `SELECT *` command from both tables with CL `ALL` and verifies that sorted sets of read values are the same. 
   4. Checker, given a set of `add` operations followed by a final `read`, verifies that every successfully added element is present in the `read`, and that the `read` contains only elements for which an `add` was attempted.

3. [CQLMapClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/collections/map.clj#L36):
   1. Creates a table with 2 columns [int(PK), map[int->int]].
   2. `add` adds a new mapping { N : N } to the element with id 0, where N is an incremental integer value. CL is an external parameter.
   3. `read` performs `SELECT * WHERE id=0` command and pushes the map's values into the sorted set. 
   4. Checker, given a set of `add` operations followed by a final `read`, verifies that every successfully added element is present in the `read`, and that the `read` contains only elements for which an `add` was attempted. In this test a sorted set of a map values from (3) above will be verified.

4. [CQLSetClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/collections/set.clj#L36):
   1. Creates a table with 2 columns [int(PK), set[int]].
   2. `add` adds a new value N to the element with id 0, where N is an incremental integer value. CL is an external parameter.
   3. `read` performs `SELECT * WHERE id=0` command. 
   4. Checker, given a set of `add` operations followed by a final `read`, verifies that every successfully added element is present in the `read`, and that the `read` contains only elements for which an `add` was attempted.

5. [CQLCounterClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/counter.clj#L37).

6. [LwwCasRegisterClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/lww.clj#L36).

7. [MVMapClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/mv.clj#L42).

8. [ConsistencyDelayClient](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/mv.clj#L143).

### Currently implemented `Conductors`
1. [bootstrapper](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/conductors.clj#L11).
2. [decommissioner](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/conductors.clj#L29).
3. [replayer](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/conductors.clj#L45) - our `nodetool` doesn't support it yet.
4. [flush-and-compacter](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/conductors.clj#L56).
5. [flexible-partitioner](https://github.com/riptano/jepsen/blob/cassandra/cassandra/src/cassandra/conductors.clj#L70).

### `Nemesis` modes
1. `noop`.
2. `partitioner`: Responds to a :start operation by cutting network links as defined by (grudge nodes), and responds to `stop` by healing the network. The supported options of links cutting are:
   1. `bridge` - cuts the network in half, but preserves a node in the middle which has uninterrupted bidirectional connectivity to both components.
   2. `split-one` - cuts a given Node from the rest.
   3. `complete-grudge` - cuts a given set of the Nodes from the rest.
3. `partition-halves`: Responds to a :start operation by cutting the network into two halves--first nodes together and in the smaller half--and a :stop operation by repairing the network.
4. `clock-scrambler`: Randomizes the system clock of all nodes within a window of a given size.
5. `node-start-stopper`: Takes a targeting function which, given a list of nodes, returns a single node or collection of nodes to affect, and two functions `(start! test node)` invoked on nemesis start, and `(stop! test node)` invoked on nemesis stop. Returns a nemesis which responds to :start and :stop by running the start! and stop! fns on each of the given nodes. During `start!` and `stop!`, binds the `jepsen.control` session to the given node, so you can just call `(c/exec  ...)`.

  Re-selects a fresh node (or nodes) for each start--if targeter returns nil,
  skips the start. The return values from the start and stop fns will become
  the :values of the returned :info operations from the nemesis, e.g.:

      `{:value {:n1 [:killed \"java\"]}}`

#### `Nemesis` `Net` protocols
1. `iptables`: partitions the cluster by cutting down the traffic between two nodes using iptables rules.
2. `tc-slow-net`: partitions the cluster by imposing delays between two given nodes using `tc netem delay` and `tc filter` rules.
3. `tc-drop-packets`: partitions the cluster by imposing delays between two given nodes using `tc netem loss` and `tc filter` rules.

### How can I quickly run the test?
1. Create a c3.8xlarge instance from ami-6e77670f AMI in the Oregon TZ.
2. Login into the newly created instance with `ubuntu` user.
3. `cd /home/ubuntu/scylla-jepsen/jepsen/cassandra`
4. Run the test (e.g. `lein test :batch` or `lein test :only cassandra.batch-test/batch-halves-decommission`).

### Where are the test logs?
When the test is running:

1. jepsen prints the test log on stodout.
2. scylla's log in /var/lib/scylla/system.log in each container.

When the test is complete:

jepsen stores all relevant logs in `/home/ubuntu/scylla-jepsen/jepsen/cassandra/store/`.

### If scylla crashed where do I find a `core` file?
`core` files are going to be stored in `/root/cores/` directory in each container. 

### How do I change the scylla executable?
If one wants to change the scylla executable to be tested he/she has to copy it into `/usr/bin/` directory in each container mentioned above.

### How to rebuild scylla on Debian?
There is a ready building environment set in n2 container.

1. Login into n2 container: `ssh n2`, enter "root" as a password.
2. `cd /root/urchin`
3. Checkout the required scyllaDB version/branch/tag and build it: e.g.
   `ninja build/release/scylla`
4. Copy the built executable to `/usr/bin/` after the build is done.