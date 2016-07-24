### How to add EBS volume using AWS GUI


This wiki describe how to add EBS to an instance and copy the data between instances

1. Create EBS volume using AWS GUI - make sure to notice the availability zone.
2. Attach the EBS volume to the instance using GUI
3. SSH to the instance
4. Run lsblk to see available mount disks
	`$ lsblk`
	`NAME  MAJ:MIN  RM  SIZE RO TYPE MOUNT POINT`
	`xvda1   202:80             0     10G  0     disk`
	`xvdf       202:1              0      8G  0      disk `
	
Here the EBS is 8GB size

5. Run the command below to verify that there is no existing file system on the volume
`$ sudo file -s /dev/xvdf`
/dev/xvdf: data - meaning that there is no file system on the EBS
6. Run the command below to create new file system 
$ sudo mkfs -t xfs <device_name> 
For example 
`$ sudo mkfs -t xfs /dev/xvdf`
7. Create new folder $ mkdir <your_folder>
`$ mkdir scylla_data`
8. Mount the new directory 
`$ mount /dev/xvdf scylla_folder`
9. Run all the needed operations: copy / delete etc
10. Once done, umount is needed for the mounted folder
For example if the mounted folder is under /home/scylla/scylla_folder
`$ umount /home/scylla/scylla_folder`


Go to AWS GUI

Detach the EBS (right click on the volume)

Wait till the volume become available (it may take some time)

Attach the EBS volume to the instance that you want to work with (it may take some time)

Run lsblk to see available mount disks

`$ lsblk`
	`NAME     MAJ:MIN     RM    SIZE RO TYPE MOUNT POINT`
	`xvda1     202:80      0     10G 0  disk`
	`xvdm       202:1      0      8G 0  disk` 

Create new folder 

`$ mkdir new_scylla_data`

Mount the EBS volume to the new folder that you created

`$ mount /dev/xvdm new_scylla_data`

You can now access the previous data that you created