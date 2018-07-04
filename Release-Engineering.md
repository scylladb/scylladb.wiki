# Preparing for a release

1. For a release, pick explicit git commit IDs for all three repositories: https://github.com/scylladb/scylla, https://github.com/scylladb/scylla-jmx, and https://github.com/scylladb/scylla-tools-java)

2. Build packages for these commit IDs.

3. If all packages are fine, these commit IDs are turned into git release tags.

4. If something has to be fixed in the release, we restart from (1).

# Creating a release

### Create a new branch in scylla-pkg
   1. verify that all the following repos have a branch: scylla,scylla-jmx,scylla-tools-java,scylla-dtest,cassandra-unit-tests,scylla-ccm (if not branch of master - given that the tests passed...)
   1. pull scylla,scylla-jmx,scylla-tools-java,scylla-dtest,cassandra-unit-tests,scylla-ccm repos according to this branch
   1. commit to scylla-pkg all the repos (that are submodules of scylla-pkg)

   ** We are currently missing branches for scylla-artifacts-tests, scylla-cluster-tests - need to add those as well **

   If a branch already exists then you need to checkout the branch in scylla-pkg and then for each submodule (scylla,scylla-jmx,scylla-tools-java,scylla-dtest,cassandra-unit-tests,scylla-ccm) pull the changes as well and then commit the update for the submodules


### Create Jenkins jobs for a release

  Jenkins jobs for specific releases have embedded branch information, in addition they have dependency between them. To ease the creation the sequence should start by creating the leaf jobs (those that do not launch any other jobs) and go back. 

For each new jenkins job:
   
   1. Clone the existing job of the previous release
   1. Update reference in the job to the branch (by replacing previous branch references)
   1. Update reference in the job to previous release jobs (by replacing the previous release references) 


The order of creation to avoid dependency issues is

   1. scylla-XX-longevity (Hagit: for 2.2 there are 6 longevity builds), scylla-XX-ami-test
   1. scylla-XX-ami
   1. scylla-XX-python-driver-matrix (Hagit: for 2.2 there is only scylla-XX-python-driver-matrix-test)
   1. scylla-XX-centos-rpm-test, scylla-XX-centos7.3-rpm-test, scylla-XX-ubuntu-deb-test, scylla-XX-ubuntu-deb-16.04-test, scylla-xx-debian8-deb-test
   1. scylla-XX-build, scylla-XX-centos-rpm, scylla-XX-ubuntu-deb, scylla-XX-ubuntu-deb-16.04, scylla-XX-dtest, scylla-XX-XX-unitests, scylla-xx-debian8-deb
   1. scylla-XX-pkg
