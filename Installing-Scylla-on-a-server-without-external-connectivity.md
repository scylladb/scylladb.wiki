Scylla [install procedure](http://www.scylladb.com/doc/getting-started-rpm/) relies on downloading scylla packages and their dependency from external public repositories.
The following procedure allows you to download all required packages from a server **with** external connectivity, and use it to install Scylla on servers **without** external connectivity, assuming you can copy a file between the first and the second.

On a server **with** external access:

* Follow the [installation instructions](http://www.scylladb.com/download/#fndtn-RPM) to setup Scylla repo
* Download Scylla and dependencies RPMs: ```sudo yum --downloadonly --downloaddir=rpms install scylla```
* Compress all the rpm into one file ```tar -czvf scylla-1.3-rpms.tar.gz rpms```
* Move the result file to the server without external connectivity

On the server **without**  external access:

* Extract ```tar -xvzf  scylla-1.3-rpms.tar.gz```
* Install ```sudo rpm -U rpms/*.rpm```
* Validate ```$ sudo rpm -qa | grep scylla-server```
  You should get something like ```scylla-server-1.3.3-20161028.cc3a417.el7.centos.x86_64```

* Continue with standard installation from the [setup phase](http://www.scylladb.com/doc/getting-started-rpm/#scylla-setup)

Note: setting NTP will not work without external connectivity










