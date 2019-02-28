### Install

* Install and configure [scylla-ccm](https://github.com/scylladb/scylla-ccm)
* PreInstall other requirements https://github.com/scylladb/scylla-dtest#prerequisites
* Checkout https://github.com/scylladb/scylla-dtest

### Python driver requirement

For a long time, scylla-dtest used cassandra-driver 2.7.1, which broke with a python interpreter update. Now (14-11-2016), we updated dtest to use the latest 3.7.1 cassandra-driver python library. Make sure you update your drivers accordingly.

### Prepare scylla dir 

Follow CCM instructions https://github.com/scylladb/scylla/wiki/Using-CCM

### Usage
1. cd to <scylla-dtest> and `source scylla_dtest_env.sh`.
NOTE: This script assumes that the scylla-ccm, scylla-tools-java and scylla directories are all siblings of the scylla-dtest directory.
2. `nosetests -v simple_no_driver_test.py`

To run towards cassandra / debug / release you can either update the env CASSANDRA_DIR or do the following

1. `export CASSANDRA_DIR=<scylla-dir>` or <BR> `export CASSANDRA_DIR=<scylla_dir>/build/release` or <BR> `export CASSANDRA_DIR=<scylla-dir>/build/debug`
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

3. To (re)use a directory for saving the system-under-test nodes' logs:
```
LOG_SAVED_DIR=<logs_dir> nosetests -v -s <file>:<class>.<test>
```

4. To change Scylla CPU and memory configuration:
```
export SCYLLA_EXT_OPTS="--smp 2 --memory 1G"
```