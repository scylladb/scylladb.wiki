### Install

* Install and configure urchin-ccm
* PreInstall requirements https://github.com/cloudius-systems/urchin-dtest#prerequisites
* Checkout https://github.com/cloudius-systems/urchin-dtest

### Prepare urchin dir 

Follow CCM instructions https://github.com/cloudius-systems/urchin/wiki/Using-CCM

### Usage

1. `export CASSANDRA_DIR=<urchin-dir>` or <BR> `export CASSANDRA_DIR=<urchin_dir>/build/release` or <BR> `export CASSANDRA_DIR=<urchin-dir>/build/debug`
2. `nosetests -v simple_no_driver_test.py`

### Additional good to know

1. To add additional debug info and keep the test dir 
```
KEEP_TEST_DIR=true PRINT_DEBUG=true DEBUG=true nosetests -v -s
```
2. To run a specific test in a test file concatenate class and test
```
nosetests -v <file>.py:<class>.<test>
```


