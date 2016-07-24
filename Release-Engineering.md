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

### Build packages
   1. Run scylla-pkg task on jenkins with the branch name (this will launch)
   1. A scylla-submit that will run a build with the branch info
   1. A scylla-rpm that will package fedora for fedora22 
       1. Will upload RPMs to s3://.../rpm/unstable/fedora/<branch>/<build>
       1. Will start a scylla-rpm-test that will sanity test the rpms
          1. If they pass sanity test they will be copied to s3://.../rpm/unstable/fedora/<branch>/latest
   1. A scylla-centos-rpm that will package for centos7
       1. Will upload RPMs to s3://.../rpm/unstable/centos/<branch>/<build>
       1. Will start a scylla-centos-rpm-test that will sanity test the rpms
          1. If they pass sanity test they will be copied to s3://.../rpm/unstable/centos/<branch>/latest
   1. A scylla-ubuntu-deb that will package for ubuntu14.04
       1. Will upload DEBs to s3://.../deb/unstable/ubuntu/<branch>/<build>
       1. Will start a scylla-ubuntu-deb-test that will sanity test the debs
          1. If they pass sanity test they will be copied to s3://.../rpm/unstable/ubuntu/<branch>/latest
   1. A urchin-dtest that will run all dtests on the specific branch/tag

### Create a test AMI 
   * Create a private branch starting from the branch of the release:
   * Update scripts/scylla_install_pkg - referencing to the specific centos build
```
diff --git a/scripts/scylla_install_pkg b/scripts/scylla_install_pkg
index 10149ed..3f7bdf6 100755
--- a/scripts/scylla_install_pkg
+++ b/scripts/scylla_install_pkg
@@ -40,7 +40,8 @@ else
     if [ "$ID" = "fedora" ]; then
         curl https://s3.amazonaws.com/downloads.scylladb.com/rpm/fedora/scylla.repo > /etc/yum.repos.d/scylla.repo
     elif [ "$ID" = "centos" ] || [ "$ID" = "rhel" ]; then
-        curl https://s3.amazonaws.com/downloads.scylladb.com/rpm/centos/scylla.repo > /etc/yum.repos.d/scylla.repo
+        curl https://s3.amazonaws.com/downloads.scylladb.com/rpm/unstable/centos/branch-0.16/56/scylla.repo > /etc/yum.repos.d/scylla.repo
+#        curl https://s3.amazonaws.com/downloads.scylladb.com/rpm/centos/scylla.repo > /etc/yum.repos.d/scylla.repo
        yum install -y epel-release
     else
         echo "Unsupported distribution"
``` 
   * Update scripts/scylla_install_pkg - referencing to the specific centos build
   * push to seastar-dev
   * start a scylla-ami build referncing the specific branch on seastar-dev
   * Once the AMI is built scylla-ami-test will be launched to sanity test it

###  Promote packages to latest 

Three params need to be changed: 
 1. ```<scylladb-X.X> --> scylladb-1.1```
 1. ```<branch> --> branch-1.1```
 1. ```<build> --> 8```

* Promoting Fedora:
```
# backup
aws s3 rm s3://downloads.scylladb.com/rpm/fedora/<scylladb-X.X>/22_backup/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/fedora/<scylladb-X.X>/22/ s3://downloads.scylladb.com/rpm/fedora/<scylladb-X.X>/22_backup/ --recursive

# promote
aws s3 rm s3://downloads.scylladb.com/rpm/fedora/<scylladb-X.X>/22/noarch/repodata/ --recursive
aws s3 rm s3://downloads.scylladb.com/rpm/fedora/<scylladb-X.X>/22/x86_64/repodata/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/unstable/fedora/<branch>/<build>/22/ s3://downloads.scylladb.com/rpm/fedora/<scylladb-X.X>/22/ --recursive
```   

* Promoting Centos:
```
# backup
aws s3 rm s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7_backup/ --recursive
aws s3 rm s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7_backup/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7/ s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7_backup/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7/ s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7_backup/ --recursive

# promote
aws s3 rm s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7/noarch/repodata/ --recursive
aws s3 rm s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7/x86_64/repodata/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/unstable/centos/<branch>/<build>/scylla/7/ s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7/ --recursive
aws s3 rm s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/unstable/centos/<branch>/<build>/3rdparty/7/ s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7/ --recursive

aws s3 rm s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7Server/noarch/repodata/ --recursive
aws s3 rm s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7Server/x86_64/repodata/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7/ s3://downloads.scylladb.com/rpm/centos/<scylladb-X.X>/7Server/ --recursive

aws s3 rm s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7Server/ --recursive
aws s3 cp s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7/ s3://downloads.scylladb.com/rpm/3rdparty/centos/<scylladb-X.X>/7Server/ --recursive
```

* Promoting Ubuntu:
```
# backup
aws s3 rm s3://downloads.scylladb.com/deb/ubuntu/dists/trusty_backup/ --recursive
aws s3 cp s3://downloads.scylladb.com/deb/ubuntu/dists/trusty/ s3://downloads.scylladb.com/deb/ubuntu/dists/trusty_backup/ --recursive
aws s3 rm s3://downloads.scylladb.com/deb/ubuntu/dists/xenial_backup/ --recursive
aws s3 cp s3://downloads.scylladb.com/deb/ubuntu/dists/xenial/ s3://downloads.scylladb.com/deb/ubuntu/dists/xenial_backup/ --recursive


# promote 
aws s3 cp s3://downloads.scylladb.com/deb/unstable/ubuntu/<branch>/<build>/dists/ s3://downloads.scylladb.com/deb/ubuntu/dists/ --recursive
aws s3 cp s3://downloads.scylladb.com/deb/unstable/xenial/<branch>/<build>/dists/ s3://downloads.scylladb.com/deb/ubuntu/dists/ --recursive
```

* Sanity test promoted items:
   1. Launch scylla-rpm-test with fedora repo info
   1. Lanuch scylla-centos-rpm-test with centos repo info
   1. Launch scylla-ubuntu-deb-test with ubuntu repo info
* Launch an AMI build with branch specific info
      1. This will test the AMI after creation

### Build and publish the Docker image

In the ``scylla.git`` repository, run the following commands:

```
export version=<version> # e.g. 0.13.1
cd dist/docker
# Build image:
docker build -t scylladb/scylla:$version .
# Publish image:
docker login
docker push scylladb/scylla:$version
# Promote to latest:
docker tag scylladb/scylla:$version scylladb/scylla:latest
docker push scylladb/scylla:latest
```
### Links to artifacts for scylladb.com/download

```

aws s3 ls s3://downloads.scylladb.com/deb/ubuntu/ --recursive | grep "deb$" | grep <date> | awk '{print "http://s3.amazonaws.com/downloads.scylladb.com/"$NF}'
aws s3 ls s3://downloads.scylladb.com/deb/ubuntu/ --recursive | grep "deb$" | grep thrift | awk '{print "http://s3.amazonaws.com/downloads.scylladb.com/"$NF}'


aws s3 ls s3://downloads.scylladb.com/rpm/fedora/ --recursive | grep <date> | awk '{print "http://s3.amazonaws.com/downloads.scylladb.com/"$NF}'
```

You are done