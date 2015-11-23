The following are good practice for Scylla production deployment.
The following items need to be set:
- Disk RAID
- File System - to XFS
- OS configuration
- CPU pinning
- Networking
- Interrupts
Out of all of the above, setting the file system to XFS is mandatory. Scylla will not work as expected without it. The rest will improve performance, in particular on virtual environment.
For a recommended EC2 setting, check Scylla [setup script](https://github.com/scylladb/scylla/blob/master/dist/ami/files/scylla-setup.sh), the code snippet below are taken from it, or just [use the AMI](http://www.scylladb.com/download/#run-scylla-on-ec2)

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
- Open file limit was increased: ```sudo ulimit -n 1000000```
- Set 128 huge pages
```
NR_HUGEPAGES=128
mount -t hugetlbfs -o pagesize=2097152 none /mnt/huge
mount -t hugetlbfs -o pagesize=2097152 none /dev/hugepages/
for n in /sys/devices/system/node/node?; do
    echo $NR_HUGEPAGES > $n/hugepages/hugepages-2048kB/nr_hugepages;
done
```

## CPU pinning
**TBD**

## Networking
**TBD**

### Interrupts
**TBD**

