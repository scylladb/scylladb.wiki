### What is jepsen
Jepsen is a testing suite that checks how a distributed system behaves in different networking conditions like networking failures, Node crashes, etc.
From [here](http://lucidworks.com/blog/2014/12/10/call-maybe-solrcloud-jepsen-flaky-networks/):

_Jepsen is a tool which simulates network partitions and tests how distributed data stores behave under them. Put in a simple way, Jepsen will cut off one or more nodes from talking to other nodes in a cluster while continuing to insert, update or lookup data during the partition as well as after the partition heals to find if they lose data, read inconsistent data or become unavailable._

_Why is this important? This is important because networks are unreliable. It’s not just the network; garbage collection pauses in the JVM or heavy activity by your neighbour in a server running on the cloud can also manifest in slowdowns which are virtually indistinguishable from a network partition. Even in the best managed data centers, things go wrong; disks fail, switches malfunction, power supplies get shorted out, RAM modules die and a distributed system that runs on a large scale should strive to work around such issues as much as possible._

_Jepsen works by setting up the data store under test on 5 different hosts (typically Linux Containers on a single host for simplicity). It creates a client, for the data store under test, pointing to each of the 5 nodes to send requests. It also creates special client(s) called a “Nemesis” which instead of talking to a data store, wreak havoc in the cluster by, for example, cutting links between nodes using iptables. Then it proceeds to make requests concurrently against different nodes while alternately partitioning and healing the network. At the end of the test run, it heals the cluster, waits for the cluster to recover and then verifies whether the intermediate and final state of the system is as expected. It’s actually more complicated but this is enough for the purposes of this discussion._

### Cool! So how this actually works?
* The classic jepsen setup (like ours) has 5 Debian containers: _n1, n2, n3, n4 and n5_.
* These are also names of the hosts jepsen is going to use.
* Each Debian instance above has a `root` user with a password `root`

### What do we have right now?
We have a ported Cassandra jepsen clone ( https://github.com/riptano/jepsen.git) that works with ScyllaDB ( https://github.com/vladzcloudius/jepsen.git, branch: scylladb-jepsen-1).

There is also an Amazon AMI with the whole environment set up and ready for running: ami-997161f8 at Oregon TZ.
The AMI is based on a Ubuntu14.04 image.

### How can I quickly run the test?
1. Create a
