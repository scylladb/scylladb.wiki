On RPM-based systems:

```console
(Basic)
$ sudo debuginfo-install scylla

(Install more: scylla-debuginfo,scylla-binutils-debuginfo,scylla-isl-debuginfo,scylla-gdb-debuginfo,scylla-gcc-base-debuginfo,scylla-boost-debuginfo,scylla-gcc-debuginfo,scylla-antlr3-C++-devel-debuginfo,scylla-ragel-debuginfo)
$ sudo yum install scylla*debuginfo
```

On Debian-based systems:

```console
$ sudo apt install scylla-dbg libc6-dbg
```