## How it goes in Cassandra?
One of the important features in Cassandra is clustering. This includes spreading the data among different Nodes and creating _replicas_ of the same data on different Nodes. Read [this](http://docs.datastax.com/en/cassandra/2.1/cassandra/architecture/architectureIntro_c.html) article for more details on a Cassandra design in general and [this](http://docs.datastax.com/en/cassandra/2.1/cassandra/architecture/architectureDataDistributeDistribute_c.html) one for a brief explanation on how data is distributed across the cluster.

The main components that define the Nodes configuration are:
* cassandra.yaml - contains the configuration of the current Node such as:
   * _listen_address_ and _listen_interface_ - address or interface to bind to and tell other Cassandra nodes to connect to.
   * _seed_provider_ - addresses of hosts that are deemed contact points.
* [cassandra-topology.properties](http://docs.datastax.com/en/cassandra/2.1/cassandra/architecture/architectureSnitchPFSnitch_t.html) - defines which Nodes belong to which _Racks_ and _Data Centers_. It contains the information for the whole cluster.
* [cassandra-rackdc.properties](http://docs.datastax.com/en/cassandra/2.1/cassandra/architecture/architectureSnitchGossipPF_c.html) - contains the _Data Center_ and _Rack_ name of the local node. This information will be propagated to other Nodes of the cluster via gossip.