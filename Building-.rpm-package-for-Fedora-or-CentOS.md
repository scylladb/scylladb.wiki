Please be sure everything is committed, the build script drops uncommitted files.

To build .rpm, run
```
./dist/redhat/build_rpm.sh
```
on top of scylla source directory.


On CentOS, there are 3rd party dependency packages. Prebuilt packages can by used by specifying the `scylla-epel-7-<arch>` mock target:
```
./dist/redhat/build_rpm.sh --target dist/redhat/mock/scylla-epel-7-x86_64.cfg
```

The RPM will be store at ./build/rpms on Fedora, ./build/rpmbuild/RPMS on CentOS.

Note: To build .rpm for RHEL7, you'll need to build .rpm on CentOS7. The build script is not compatible with RHEL7.