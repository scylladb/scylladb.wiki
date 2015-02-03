# Overview
Seastar installation compose DPDK installation and seastar installation.

## DPDK installation
* Compile and modify the kernel module
* Install the DPDK libraries
* Configure the interfaces used by DPDK

## Seastar installation
* Install seastar

# Solutions and tools
## DKMS for DPDK installation
The following steps are taken
* Compile
* sudo /sbin/modprobe uio
* sudo /sbin/insmod $RTE_SDK/$RTE_TARGET/kmod/igb_uio.ko

## Post installation configuration
* setup huge pages
* Bind ethernet device