NOTE: I think the instructions on this page are no longer current.  The first issue notes:  'runs on many, only builds on one'.  I think Fedora is used as the 'one build platform'.
* https://github.com/scylladb/scylla/issues/3946 
* https://github.com/scylladb/scylla/issues/3949
* https://github.com/scylladb/scylla/issues/3456

----------------

First, you'll need git clone following three repositories:
```
git clone https://github.com/scylladb/scylla.git
git clone https://github.com/scylladb/scylla-jmx.git
git clone https://github.com/scylladb/scylla-tools-java.git
```

Need to fetch submodules on scylla repository before starting build:
```
cd scylla
git submodule update --init --recursive
cd -
```

Build .deb packages of Scylla. Requires to specify distribution name:
```
cd scylla
./dist/debian/build_deb.sh --target xenial --dist
```

You can specify following target:

| name | distribution |
----|---- 
| trusty | Ubuntu 14.04 |
| xenial | Ubuntu 16.04 |
| bionic | Ubuntu 18.04 |
| jessie | Debian 8 |
| stretch | Debian 9 |

After Scylla package built, you'll also need to build scylla-jmx and scylla-tools-java:
```
cd scylla-jmx
./dist/debian/build_deb.sh --target xenial
cd -
cd scylla-tools-java
./dist/debian/build_deb.sh --target xenial
```

Copy built *.deb packages to debs/ directory, make the directory to local apt repository:
```
sudo apt-get install dpkg-dev
mkdir debs
cp -v scylla*/build/debs/*.deb debs
cd debs
dpkg-scanpackages . |gzip > Packages.gz
echo "deb file:`pwd` ./" | sudo tee /etc/apt/sources.list.d/local.list
```

Install 3rdparty repository. If you are using Ubuntu, run add-apt-repostory to add Scylla PPA:
```
sudo apt-get install software-properties-common
sudo sudo add-apt-repository ppa:scylladb/ppa
```
If you are using Debian 8, run following commands to add OBS repository:
```
echo "deb [arch=amd64] http://download.opensuse.org/repositories/home:/scylladb:/scylla-3rdparty-jessie/Debian_8.0/ ./" | sudo tee /etc/apt/sources.list.d/3rdparty.list
sudo apt-key add http://download.opensuse.org/repositories/home:/scylladb:/scylla-3rdparty-jessie/Debian_8.0/Release.key
```

If you are using Debian 9, run following commands to add OBS repository:
```
echo "deb [arch=amd64] http://download.opensuse.org/repositories/home:/scylladb:/scylla-3rdparty-stretch/Debian_9.0/ ./" | sudo tee /etc/apt/sources.list.d/3rdparty.list
sudo apt-key add http://download.opensuse.org/repositories/home:/scylladb:/scylla-3rdparty-stretch/Debian_9.0/Release.key
```

Install Scylla:
```
sudo apt-get update
sudo apt-get install scylla
```
You'll get warning since we haven't signed Scylla .deb packages, enter 'Y' to proceed:
```
WARNING: The following packages cannot be authenticated!
  scylla-conf scylla-server scylla-jmx scylla-tools-core scylla-tools
  scylla-kernel-conf scylla
Install these packages without verification? [y/N] y
```

Run scylla_setup to setup Scylla:
```
sudo scylla_setup
```

### When Scylla build fails because of out of memory
Since Scylla is written in modern C++, the compiler uses lot of memory.
Also we use ninja-build as build system, it parallelize build as default (-j <ncpus> is default parameter).
Result of it, we may fail to build Scylla because of out of memory.

In such case, you can reduce number of process on the build by specifying --jobs <n> parameter like this:
```
./dist/debian/build_deb.sh --target xenial --dist --jobs 1
```