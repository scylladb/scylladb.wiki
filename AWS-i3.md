# For Scylla 2.0 and up:

Everything is fixed on the Scylla-side for proper i3 support but the standard kernel shipped by CentOS still crashes on the ENA devices.

* The 2.0 Scylla official AMI already ships with a newer kernel and nothing needs to be done.
* CentOS users who are not using the official AMI will need to replace the kernel as described [here](https://github.com/scylladb/scylla/wiki/AWS-i3#kernel)


# For Scylla < 2.0, including scylla-enterprise:

## Status and summary:

* Scylla software stack is fully supported on i3, but automatic configuration - either through AMI or 
`scylla_setup` fails to provide good results. We do have production users using versions as early as 1.6. The issues revolve around configuration and auxiliary infrastructure (like kernel). 

* Users willing to apply that configuration manually can use the information provided in this page to take their i3 instances to production grade.

* Scylla official 1.7 AMIs are currently not properly configured for i3 instances, and manual configuration steps have to be taken to unleash Scylla's performance on those instances.

* Most of it is already addressed in our master branch, and upcoming versions of Scylla will have AMIs that are able to automatically tune themselves to the instance.


## Network

The Scylla AMIs do not enable ENA, which is the enhanced network infrastructure that i3 rely on. Users starting with a Scylla-provided 1.6/1.7 AMI or using their own will have to enable ENA manually.

[Here's a link](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/enhanced-networking-ena.html) from AWS that contains all information about how to do it. 

As a reminder, by not enabling ENA, the network will very easily become a bottleneck.

## Kernel

If you are using CentOS, the current CentOS Kernel do not support ENA at the kernel level. So even if ENA is enabled for the instance, the kernel won't be able to make use of it. Moreover, some kernel versions with CentOS will fail to initialize more than one NVMe device.

Due to the issues listed above, using CentOS kernel is not recommended with i3. Users using CentOS should update their kernel to the one provided by AWS.

This can be done by adding a file `/etc/yum.d/amzn-main.repo` with the following contents:

```
[amzn-main]
name=amzn-main-Base
mirrorlist=http://repo.us-east-1.amazonaws.com/2017.09/main/mirror.list
mirrorlist_expire=300
metadata_expire=300
priority=10
failovermethod=priority
fastestmirror_enabled=0
gpgcheck=0
enabled=1
retries=5
timeout=10
report_instanceid=yes
includepkgs=kernel*

[amzn-updates]
name=amzn-updates-Base
mirrorlist=http://repo.us-east-1.amazonaws.com/2017.09/updates/mirror.list
mirrorlist_expire=300
metadata_expire=300
priority=10
failovermethod=priority
fastestmirror_enabled=0
gpgcheck=0
enabled=1
retries=5
timeout=10
report_instanceid=yes
includepkgs=kernel*
```

Once this is in place, the kernel can be updated with `sudo yum update kernel`

Ubuntu 16.04 kernels are known good.

## RAID

* For 1.7: Scylla 1.7 AMIs already configure the disk array properly.
* For 1.6: Scylla's AMI configuration scripts will fail to recognize the nvme devices in that machine. One can execute manually:

```
sudo /usr/lib/scylla/scylla_raid_setup --disks /dev/nvme0n1,/dev/nvme0n2.. --raiddev /dev/md0
```

It is a good idea to test if the resulting configuration can survive reboots.

## Interrupts

On AWS, some CPUs are disproportionally more affected by interrupts than others. Due to its thread-per-core design, Scylla suffers a lot from it, and performance will be bad as a result of running Scylla in a CPU that has a high level of interrupts (sysirq) time.

Scylla AMIs will fail to properly configure interrupts for i3 instances, and the end result can be extremely poor performance.

A temporary workaround is to execute:

```
/usr/lib/scylla/posix_net_conf.sh -sq <iface_name>
```

This has to be executed after every time scylla starts, so it is a good idea to relay that to systemd as a post exec target to Scylla. This can be done by adding the following line to the `scylla-server.service` file:

```
ExecStartPost=/usr/lib/scylla/posix_net_conf.sh -sq <iface_name>
```

This file can be found for Centos-based distributions at `/usr/lib/systemd/system/scylla-server.service`, and for ubuntu at `/lib/systemd/system/scylla-server.service`. 

After the change is made, you need to restart the systemd daemon with

```
sudo systemctl daemon-reload
```
## cpuset.conf

The configured interrupt routing is used by the setup procedure to calculate the ideal cpu mask. Because that is wrong, (See "Interrupts") `/etc/scylla.d/cpuset.conf` will be wrong as well.

Make sure the cpu mask in that file excludes CPU 0. For instance, in a i3.16xlarge (32 cores, 64 vCPUs), that file should read:

```
CPUSET="--cpuset 1-63"
```

## io.conf

Currently, scylla_io_setup does not provide optimal results for i3 instances. To take full advantage of the instance disks we recommend setting `/etc/scylla.d/io.conf` manually. The `--num-io-queues` parameter can be ommited, and `--max-io-requests` should be set to 192 per disk. For example, the i3.4xlarge that has 2 disks should read:

```
SEASTAR_IO="--max-io-requests=384"
```

