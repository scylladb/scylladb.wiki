#Gossip

The high level Cassandra gossip protocol is explained [here](http://wiki.apache.org/cassandra/ArchitectureGossip):

The Origin builds Gossip on top of Messaging Service which is in turn on top of TCP/IP sockets. In urchin, we also build Gossip on top of Messaging Service. However, urchin's Messaging Service builds on top of RPC infrastructure. As a result, we have a slightly different way of handling Gossip incoming and outgoing messages.

##The basic data structure
Each node in a cluster maintains a map of every nodes it knows about including itself. 

	std::map<inet_address, endpoint_state> endpoint_state_map

All information about a node is stored in endpoint_state:

```C++
class endpoint_state {
     heart_beat_state _heart_beat_state;
     std::map<application_state, versioned_value> _application_state;
}
```

`heart_beat_state` contains a `_generation` field and `_version` field:

```C++
class heart_beat_state {
      int32_t _generation;
      int32_t _version;
}
```

`_generation` changes when the node is restarted. `_version` is updated every second in `gms::gossiper::run()`.

`gms::application_state` is an enum type which defines different types of information we want to gossip around. e.g. STATUS, LOAD, HOST_ID, ...

`gms::versioned_value` is used to represents the value of each `gms::aplication_state`. 


##The Gossip message

Gossip message exchanging looks very similar to  the TCP three-way handshaking. Every round of gossip between two nodes consists of 3 messages.

###1) SYN message

```C++
class gossip_digest_syn {
     sstring _cluster_id;
     sstring _partioner;
     std::vector<gossip_digest> _digests;
}

class gossip_digest {
     inet_address _endpoint;
     int32_t _generation;
     int32_t _max_version;
}
```

When A sends a SYN message to B, A starts a gossip round.

The SYN message basically tells B that A knows the nodes in `_digests`.  

###2) ACK message

```C++
class gossip_digest_ack {
     std::vector<gossip_digest> _digests;
     std::map<inet_address, endpoint_state> _map;
}
```

When B receives SYN message from A, it compares against the local endpoint_state_map and figures out:

* What A knows but B doesn't. This information is stored in `gossip_digest_ack::_digests`

* What B knows but A doesn't. This information is stored in `gossip_digest_ack::_map`

Then, B sends a ACK message back to A.

###3) ACK2 message

```C++
class gossip_digest_ack2 {
     std::map<inet_address, endpoint_state> _map;
}
```

When A receives a ACK message from B. A applies the application_state B tells A and send back what B wants to know by sending a ACK2 message.

Now, node A and node B should have the same information.

## How to use Gossip service

### 1) Add application state to the cluster
First, grab a Gossiper instance. Second, add the `application_state` you want to Gossip around. For example, to add Add the LOAD `application_state`.

```C++
auto& gossiper = gms::get_local_gossiper();
auto state = gms::application_state::LOAD;
auto value = gms::versioned_value::versioned_value_factory::load(load);
gossiper.add_local_application_state(state, value);
```

The added appliation_state will be replicated around within the cluster.

### 2) Subscribe to endpoint_state change

If a class is interested in endpoint_state change, it needs to inherits  `class i_endpoint_state_change_subscriber` which
defines various callbacks to be called when endpoint_state changes. For example:

```C++
class foo : public i_endpoint_state_change_subscriber {
	register() {
		auto& gossiper = gms::get_local_gossiper();
		gossiper.register_(this);
	}
	virtual void on_change(inet_address endpoint, application_state state, versioned_value value) override {
       // Your callback here.
    }
	virtual void on_remove(inet_address endpoint) override {
	}
	virtual void on_dead(inet_address endpoint, gms::endpoint_state state) override {
	}
	virtual void on_restart(inet_address endpoint, endpoint_state state) override {
	}
	...
}
```
## More internal of Gossip

#### How gossip tracks live member 

`gossiper::_live_endpoints` does not include itself. `gossiper::endpoint_state_map` includes itself.

#### How many messages each Gossip round generate
* `gossiper::make_random_gossip_digest` prepares a `std::vector<gossip_digest> digests` from `gossiper::endpoint_state_map`
*  A SYN message is cooked from diegests
* `gossiper::do_gossip_to_live_member` picks one of the node in 'gossiper::_live_endpoints' randomly and sends the SYN message to it
* `gossiper::do_gossip_to_unreachable_member` picks one of the node in 'gossiper::_unreachable_endpoints' randomly and sends the SYN message to it if the following conditions are met: 
 - `unreachable_endpoint_count > 0`
 -  a random number `rand_dbl` between 0 and 1 is generated and `rand_dbl` < `unreachable_endpoint_count / (live_endpoint_count + 1)`
* `gossiper::do_gossip_to_seed` picks one of the node in 'gossiper::_seeds' randomly and sends the SYN message to it if *any* of the following condition is met:
  - `live_endpoint_count == 0`
  -  a random number `rand_dbl` between 0 and 1 is generated and `rand_dbl` < `seeds_count / (live_endpoint_count + unreachable_endpoint_count)`

So, in each gossip round there will be 1-3 SYN messages sending to 1-3 nodes.

### Sharding
There is one gossiper instance per node and it runs on cpu0 only. We can not guarantee there will always be a core to core tcp connection within messaging service, so messaging service needs to listen on all cpus. When a remote node connects to local node with a connection bound to cpu other than cpu0, we need to forward this message to cpu0. Thus, we will call `gossiper::init_messaging_service_handler` on all the cpus to register callbacks in `gossiper::start`, so that we listen on all the cpus. For instance, the SYN verb handler looks like:

```
ms().register_handler(messaging_verb::GOSSIP_DIGEST_SYN, [] (gossip_digest_syn syn_msg) {
    return smp::submit_to(0, [syn_msg = std::move(syn_msg)] () mutable {
        auto& gossiper = gms::get_local_gossiper();
        return gossiper.handle_syn_msg(std::move(syn_msg));
    });
});
```




## Links
* [ArchitectureGossip] (http://wiki.apache.org/cassandra/ArchitectureGossip)
* [Gossip Protocol in Cassandra](http://www.edureka.co/blog/gossip-protocol-in-cassandra/)
* [Cassandra Internals — Understanding Gossip] (https://www.youtube.com/watch?v=FuP1Fvrv6ZQ&list=PLqcm6qE9lgKJkxYZUOIykswDndrOItnn2&index=49)
