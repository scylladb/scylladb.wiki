The following are good practices for Scylla production deployment.

- Scylla is [CPU intensive](http://www.scylladb.com/doc/faq/#i-have-an-8-core-server-and-top-shows-scylla-is-using-800-cpu-whats-up-with-that). Do not run additional CPU intensive tasks on the same server/cores as Scylla.

### Setting Scylla server for production
The following items need to be set:
- Disk RAID
- File System - to XFS
- OS configuration
- CPU pinning
- Networking
- Interrupts

Out of all of the above, setting the file system to XFS is the most important and mandatory for production. Scylla will significantly slow down without it. The rest will improve performance, in particular on virtual environment.
For a recommended EC2 setting, check Scylla [setup script](https://github.com/scylladb/scylla/blob/master/dist/ami/files/scylla-setup.sh), the code snippets below are taken from it, or just [use the AMI](http://www.scylladb.com/download/#run-scylla-on-ec2)

## Set RAID and XFS
```
    mdadm --create --verbose --force --run /dev/md0 --level=0 -c256 --raid-devices=$NR $DISKS
    blockdev --setra 65536 /dev/md0
    mkfs.xfs /dev/md0 -f
    echo "DEVICE $DISKS" > /etc/mdadm.conf
    mdadm --detail --scan >> /etc/mdadm.conf
    UUID=`blkid /dev/md0 | awk '{print $2}'`
    echo "$UUID /var/lib/scylla xfs noatime,discard 0 0" >> /etc/fstab
    mount /var/lib/scylla
```
Where 
- *NR* is the number of disks
- *DISKS*  is a string of "/dev/x /dev/y /dev/z"

## OS configuration
- increase the open file limit: ```sudo ulimit -n 1000000```
- enable huge pages
```
NR_HUGEPAGES=128
mount -t hugetlbfs -o pagesize=2097152 none /mnt/huge
mount -t hugetlbfs -o pagesize=2097152 none /dev/hugepages/
for n in /sys/devices/system/node/node?; do
    echo $NR_HUGEPAGES > $n/hugepages/hugepages-2048kB/nr_hugepages;
done
```

## CPU pinning

In general Scylla should not share CPUs with any CPU consuming process. In addition on AWS
we recommend to pin all NIC IRQs to CPU0 (due to the same reason). As a result Scylla should be prevented from running on CPU0 and its hyper-threading siblings. To ensure that give Scylla the following additional parameter:
```
--cpuset `hwloc-calc all ~core:0`
```

Note that using `taskset` with Scylla will not be effective due to https://github.com/scylladb/seastar/issues/56

## Networking

### On AWS:

1) Prevent irqbalance from moving your NICs IRQs.

2) Bind all NIC's HW queues to CPU0:
```
for irq in `cat  /proc/interrupts | grep <networking iface name> | cut -d":" -f1`
do
    echo "Binding IRQ $irq to CPU0"
    echo 1 > /proc/irq/$irq/smp_affinity
done
```
3) Enable RPS and bind RPS queues to CPUs other than CPU0 and its hyper-threading siblings.

4) Enable XPS and distribute all XPS queues among all available CPUs.

[posix_net_conf.sh](https://github.com/scylladb/seastar/blob/master/scripts/posix_net_conf.sh) script does all that.

### On bare metal setups with multi-queue NICs

1) Prevent irqbalance from moving your NICs IRQs.

2) Bind each NIC's IRQ to a separate CPU.

3) Enable XPS exactly the same way as for AWS above. 

4) Set higher values for a listen() socket backlog and for unacknowledged pending connections backlog:
```
echo 4096 > /proc/sys/net/core/somaxconn
echo 4096 > /proc/sys/net/ipv4/tcp_max_syn_backlog
``` 
[posix_net_conf.sh](https://github.com/scylladb/seastar/blob/master/scripts/posix_net_conf.sh) script with `-mq` parameter does all that.

### Interrupts
**TBD**

