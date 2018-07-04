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

Copy the last release's folder (started on 2.3) with all jobs in it.
Configure the version and dash_version parameters on the new folder.
Rename the jobs in the new folder for the new release.
The solution is not fully supported on Jenkins, where there is a need to call another job.
https://stackoverflow.com/questions/11581620/call-a-jenkins-job-by-using-a-variable-for-build-the-name
So, temporarily, till we'll find a better solution, there is a need to edit these builds, and set the name of the jobs to call:

   1. scylla-XX-ami
   1. scylla-XX-ami-test ?? Ask QA. There are dependency issues.
   1. scylla-XX-centos-rpm
   1. scylla-XX-centos-rpm-test ?? Ask QA. There are dependency issues.
   1. scylla-XX-centos7.3-rpm-test ?? Ask QA. There are dependency issues.
   1. scylla-XX-daily
   1. scylla-XX-debian-deb-8
   1. scylla-XX-pkg
   1. scylla-XX-ubuntu-deb
   1. scylla-XX-ubuntu-deb-test
   1. scylla-XX-ubuntu-deb-16.04

Optional solution: as we place the builds on a folder, we may stop putting the version on the job name. This will also save us the rename operation. It is possible to set the version on the description field.

### These are instruction in case folder is not wanted:

 =====================
Jenkins jobs for specific releases have embedded branch information, in addition they have dependency between them. To ease the creation the sequence should start by creating the leaf jobs (those that do not launch any other jobs) and go back. 

For each new jenkins job:
   
   1. Clone the existing job of the previous release
   1. Update reference in the job to the branch (by replacing previous branch references)
   1. Update reference in the job to previous release jobs (by replacing the previous release references) 


The order of creation to avoid dependency issues is

   1. scylla-XX-longevity-test (Hagit: Ask QA what is needed. There are 7 longevity* jobs for 2.2)
   1. scylla-XX-ami-test
   1. scylla-XX-ami
   1. scylla-XX-python-driver-matrix-test
   1. scylla-XX-centos-rpm-test
   1. scylla-XX-centos7.3-rpm-test
   1. scylla-XX-ubuntu-deb-test
   1. scylla-XX-ubuntu-deb-16.04-test
   1. scylla-xx-debian8-deb-test
   1. scylla-XX-build
   1. scylla-XX-centos-rpm
   1. scylla-XX-ubuntu-deb
   1. scylla-XX-ubuntu-deb-16.04
   1. scylla-XX-dtest
   1. scylla-XX-unittests
   1. scylla-XX-debian-deb-8
   1. scylla-XX-pkg
   1. scylla-XX-daily - This build will run all. Run it to check everything.

===============