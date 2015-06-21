### Install

* Install and configure ccm [Urchin CCM]
* PreInstall requirements https://github.com/cloudius-systems/urchin-dtest#prerequisites
* Checkout https://github.com/cloudius-systems/urchin-dtest

### Prepare urchin dir 

Follow CCM instructions

### Usage

1. `export CASSANDRA_DIR=<urchin-dir>`
2. `nosetests -v simple_no_driver_test.py`
