Please be sure everything is committed, the build script drops uncommitted files.

To build .rpm, run
```
./dist/redhat/build_rpm.sh
```
on top of scylla source directory.


On CentOS, there are 3rd party dependency packages. By default build_rpm.sh downloads pre-built 3rd party rpm from yum repository. If you need to rebuild all 3rd party packages, run
```
./dist/redhat/build_rpm.sh --rebuild-dep
```

The RPM will be store at ./build/rpms on Fedora, ./build/rpmbuild/RPMS on CentOS.

Note: To build .rpm for RHEL7, you'll need to build .rpm on CentOS7. The build script does not compatible with RHEL7.