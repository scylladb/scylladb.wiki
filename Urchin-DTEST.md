### Install

* Install and configure urchin-ccm
* PreInstall requirements https://github.com/cloudius-systems/urchin-dtest#prerequisites
* Checkout https://github.com/cloudius-systems/urchin-dtest

### Prepare urchin dir 

Follow CCM instructions https://github.com/cloudius-systems/urchin/wiki/Using-CCM

### Usage

1. `export CASSANDRA_DIR=<urchin-dir>` or <BR> `export CASSANDRA_DIR=<urchin_dir>/build/release` or <BR> `export CASSANDRA_DIR=<urchin-dir>/build/debug`
2. `nosetests -v simple_no_driver_test.py`
