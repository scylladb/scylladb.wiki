### Install

* Install requirements https://github.com/cloudius-systems/urchin-ccm#requirements
* Install cassandra python driver http://datastax.github.io/python-driver/installation.html
* Checkout https://github.com/cloudius-systems/urchin-ccm
* Update urchin_env.sh

**Fedora:**

```
sudo easy_install psutil PyAML cassandra-driver
```

### Prepare urchin dir 

* download cloudius cassandra repo and compile it (ant)
* create a conf directory `<urchin-dir>/conf`
* copy cassandra.yaml from ORIGIN into `<urchin-dir>/conf` directory
* create a resources directory `<urchin-dir>/resources`
* create a soft link from cassandra diretory into resources `ln -s <cassandra-dir> <urchin-dir>/resources/cassandra`

### Usage

In the shell executing urchin-ccm commands execute `source urchin_env.sh`

Create cluster

`ccm create <cluster-name> --urchin --vnodes -n <number of nodes> --install-dir=<urchin-dir>`

**Please note the tool requires urchin-jmx (compiled), it assumes it is parallel to the urchin-dir named urchin-jmx**

Start cluster

`ccm start --no-wait`

List clusters

`ccm list`

Stop+Remove

`ccm remove`



